# How It Works

Αυτή η σελίδα εξηγεί την τεχνική αρχιτεκτονική και λειτουργία του PaoBcScraper.

## 🏗️ Αρχιτεκτονική Συστήματος

```
┌─────────────────────────────────────────────────────────┐
│                    GitHub Actions                       │
│  (Τρέχει καθημερινά στις 10:00 AM Europe/Athens)        │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│                  Python Scraper                         │
│                  (scraper.py)                           │
│                                                         │
│  ┌──────────────┐     ┌──────────────┐                  │
│  │ Web Scraping │───▶│ Date Parsing │                  │
│  │ (Beautiful   │     │ (Greek dates)│                  │
│  │  Soup)       │     └──────┬───────┘                  │
│  └──────┬───────┘            │                          │
│         │                    │                          │
│         │                    ▼                          │
│         │          ┌──────────────┐                     │
│         │          │  Duplicate   │                     │
│         │          │  Detection   │                     │
│         │          └──────┬───────┘                     │
│         │                 │                             │
│         └─────────────────┘                             │
│                     │                                   │
└─────────────────────┼───────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Google Calendar API                        │
│                                                         │
│  ┌──────────────┐    ┌──────────────┐                   │
│  │ Add Events   │    │Update Events │                   │
│  └──────────────┘    └──────────────┘                   │
│  ┌──────────────┐                                       │
│  │Delete Events │                                       │
│  └──────────────┘                                       │
└──────────────────────┼──────────────────────────────────┘
                       │
                       ▼
                ┌─────────────┐
                │   Your      │
                │  Calendar   │
                └─────────────┘
```

## 📥 Φάση 1: Web Scraping

### 1.1 Σύνδεση στο Website

Το script συνδέεται στο https://www.paobc.gr/schedule/ και διαβάζει τη σελίδα με το πρόγραμμα αγώνων.

```python
url = "https://www.paobc.gr/schedule/"
response = requests.get(url)
soup = BeautifulSoup(response.content, 'html.parser')
```

### 1.2 Pagination (Πολλαπλές Σελίδες)

Το σύστημα δεν διαβάζει μόνο τη πρώτη σελίδα, αλλά ελέγχει και για pagination:

```
https://www.paobc.gr/schedule/       (σελίδα 1)
https://www.paobc.gr/schedule/page/2/ (σελίδα 2)
https://www.paobc.gr/schedule/page/3/ (σελίδα 3)
...
```

Συνεχίζει να διαβάζει σελίδες μέχρι να μην βρει άλλους αγώνες.

### 1.3 Εξαγωγή Δεδομένων

Για κάθε αγώνα, το script εξάγει:

- **Ημερομηνία**: π.χ. "Τρίτη 14 Ιανουαρίου 2025"
- **Ώρα**: π.χ. "20:15"
- **Ομάδες**: π.χ. "Παναθηναϊκός AKTOR - Ζαλγκίρις Κάουνας"
- **Τοποθεσία**: π.χ. "ΟΑΚΑ"
- **Διοργάνωση**: π.χ. "Euroleague"

## 🔤 Φάση 2: Date Parsing (Ελληνικές Ημερομηνίες)

Το μεγαλύτερο challenge είναι η μετατροπή ελληνικών ημερομηνιών σε Python datetime objects.

### 2.1 Μετατροπή Μηνών

Το script χρησιμοποιεί ένα dictionary για τους ελληνικούς μήνες:

```python
greek_months = {
    'Ιανουαρίου': 1, 'Φεβρουαρίου': 2, 'Μαρτίου': 3,
    'Απριλίου': 4, 'Μαΐου': 5, 'Ιουνίου': 6,
    'Ιουλίου': 7, 'Αυγούστου': 8, 'Σεπτεμβρίου': 9,
    'Οκτωβρίου': 10, 'Νοεμβρίου': 11, 'Δεκεμβρίου': 12
}
```

### 2.2 Timezone Handling

Όλες οι ημερομηνίες μετατρέπονται στο σωστό timezone (Europe/Athens):

```python
import pytz
tz = pytz.timezone('Europe/Athens')
start_time = tz.localize(datetime(...))
```

Αυτό είναι σημαντικό για:
- Σωστή εμφάνιση ώρας στο calendar
- Αποφυγή προβλημάτων με daylight saving time

### 2.3 Event Duration

Κάθε αγώνας ορίζεται να διαρκεί **2 ώρες**:

```python
end_time = start_time + timedelta(hours=2)
```

**Γιατί 2 ώρες;**
- Αποφεύγουμε τα events να "ξεχειλίζουν" στην επόμενη μέρα
- Αγώνες που αρχίζουν μετά τις 22:00 δεν εμφανίζονται ως "Day 1/2, Day 2/2"
- Το Google Calendar τα εμφανίζει καθαρά σε μία μέρα

## 🔍 Φάση 3: Duplicate Detection

Το σύστημα ελέγχει αν ένας αγώνας υπάρχει ήδη στο calendar.

### 3.1 Λογική Ελέγχου

Ένας αγώνας θεωρείται duplicate αν:

1. **Η ημερομηνία είναι η ίδια** (day, month, year)
2. **Τα ονόματα των ομάδων υπάρχουν στο event summary**

```python
def is_duplicate(existing_events, new_event_summary, new_start_time):
    for event in existing_events:
        # Έλεγχος ημερομηνίας
        if same_date(event.start, new_start_time):
            # Έλεγχος ομάδων
            if team1 in event.summary and team2 in event.summary:
                return True
    return False
```

### 3.2 Γιατί όχι Exact Title Matching;

Δεν χρησιμοποιούμε exact matching γιατί:
- Το site μπορεί να αλλάξει ελαφρώς τη μορφή
- Κάποια events μπορεί να έχουν extra info
- Θέλουμε ευελιξία στην ανίχνευση

## 🔄 Φάση 4: Calendar Synchronization

Αυτή είναι η πιο σύνθετη φάση. Το σύστημα κάνει **3 πράγματα**:

### 4.1 Add New Events

Για κάθε νέο event που δεν υπάρχει στο calendar:

```python
event = {
    'summary': 'Παναθηναϊκός AKTOR - Ζαλγκίρις Κάουνας',
    'location': 'ΟΑΚΑ',
    'description': 'Euroleague',
    'start': {'dateTime': '2025-01-14T20:15:00', 'timeZone': 'Europe/Athens'},
    'end': {'dateTime': '2025-01-14T22:15:00', 'timeZone': 'Europe/Athens'},
}
service.events().insert(calendarId='primary', body=event).execute()
```

### 4.2 Update Existing Events

Αν ένα event υπάρχει αλλά άλλαξε (π.χ. διαφορετική ώρα):

```python
# Βρίσκουμε το event ID
event_id = existing_event['id']

# Ενημερώνουμε τα πεδία
updated_event = {...}  # Τα νέα δεδομένα

service.events().update(
    calendarId='primary',
    eventId=event_id,
    body=updated_event
).execute()
```

### 4.3 Delete Removed Events

Αν ένα event υπάρχει στο calendar αλλά όχι πια στο site (ακυρώθηκε):

```python
service.events().delete(
    calendarId='primary',
    eventId=event_id
).execute()
```

## ⏰ GitHub Actions Workflow

Το workflow τρέχει αυτόματα κάθε μέρα.

### Workflow File (.github/workflows/scrape.yml)

```yaml
name: Daily PAO BC Schedule Sync

on:
  schedule:
    - cron: '0 7 * * *'  # 07:00 UTC = 10:00 Greece (winter)
    # Προσαρμόζεται αυτόματα για θερινή ώρα
  workflow_dispatch:  # Manual trigger

jobs:
  scrape:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: pip install -r requirements.txt
      
      - name: Decode credentials
        run: |
          echo "${{ secrets.GOOGLE_CREDENTIALS_BASE64 }}" | base64 -d > credentials.json
          echo "${{ secrets.GOOGLE_TOKEN_BASE64 }}" | base64 -d > token.json
      
      - name: Run scraper
        run: python scraper.py
```

### Τι Κάνει το Workflow:

1. **Checkout**: Κατεβάζει τον κώδικα
2. **Setup Python**: Εγκαθιστά Python 3.11
3. **Install dependencies**: Εγκαθιστά τις βιβλιοθήκες
4. **Decode credentials**: Αποκωδικοποιεί τα secrets
5. **Run scraper**: Τρέχει το script

## 🔐 Security

### Base64 Encoding

Τα credentials αποθηκεύονται ως base64 strings:

```python
# Encoding (local)
import base64
with open('credentials.json', 'rb') as f:
    encoded = base64.b64encode(f.read()).decode('utf-8')

# Decoding (GitHub Actions)
echo "${{ secrets.GOOGLE_CREDENTIALS_BASE64 }}" | base64 -d > credentials.json
```

### GitHub Secrets

- Κρυπτογραφημένα με AES-256
- Δεν εμφανίζονται στα logs
- Δεν είναι προσβάσιμα από forks (security feature)

## 📊 Performance

### Τυπικά Metrics

- **Σελίδες που διαβάζονται**: 3-4 pages
- **Αγώνες που βρίσκονται**: ~62 events
- **Χρόνος εκτέλεσης**: 10-30 δευτερόλεπτα
- **API Calls**: 
  - 1 list call (για existing events)
  - ~5-10 insert calls (για νέα events)
  - ~0-5 update calls (για changes)

### API Quotas

Google Calendar API limits:
- **1,000,000 queries per day** (πολύ περισσότερα από όσα χρειαζόμαστε)
- **10 queries per second** (δεν φτάνουμε ποτέ εκεί)

## 🎯 Key Learnings

### 1. Event Duration Matters

Μη χρησιμοποιείτε πολύ μεγάλη διάρκεια (π.χ. 4 ώρες) γιατί:
- Αγώνες που τελειώνουν μετά τα μεσάνυχτα εμφανίζονται σε 2 μέρες
- Δημιουργείται confusion στο calendar

### 2. Greek Date Parsing

Πρέπει να χειριστείτε:
- Διαφορετικούς τρόπους γραφής μηνών
- Spaces και special characters
- Case sensitivity

### 3. Duplicate Detection Strategy

Team name matching > Exact title matching:
- Πιο robust
- Λειτουργεί ακόμα και με μικρές αλλαγές στο format
- Συνδυάζεται με date check για accuracy

## 🔗 Σχετικές Σελίδες

- [Configuration](Configuration) - Προσαρμόστε τις ρυθμίσεις
- [Troubleshooting](Troubleshooting) - Λύσεις σε προβλήματα
- [Installation & Setup](Installation-&-Setup) - Αρχική εγκατάσταση
