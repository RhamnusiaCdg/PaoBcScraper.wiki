# Troubleshooting

Αυτός ο οδηγός καλύπτει τα πιο συνηθισμένα προβλήματα και τις λύσεις τους.

## 🔴 GitHub Actions Failures

### ❌ "Error: Process completed with exit code 1"

**Πρόβλημα**: Το workflow απέτυχε.

**Λύση**:
1. Πηγαίνετε στο **Actions** tab
2. Κάντε κλικ στο failed workflow run
3. Κάντε κλικ στο **Run scraper** step
4. Διαβάστε τα error messages

Συνηθισμένα errors:

#### "No module named 'requests'"

```
ModuleNotFoundError: No module named 'requests'
```

**Λύση**: Ελέγξτε ότι το `requirements.txt` περιέχει όλες τις βιβλιοθήκες:

```
beautifulsoup4==4.12.2
requests==2.31.0
google-auth==2.23.0
google-auth-oauthlib==1.1.0
google-auth-httplib2==0.1.1
google-api-python-client==2.100.0
pytz==2023.3
python-dotenv==1.0.0
```

#### "Invalid base64 string"

```
Error: Invalid base64-encoded string
```

**Λύση**: Τα GitHub Secrets δεν είναι σωστά encoded.

1. Δημιουργήστε ξανά τα base64 strings:

**Windows PowerShell**:
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("credentials.json"))
[Convert]::ToBase64String([IO.File]::ReadAllBytes("token.json"))
```

**Linux/Mac**:
```bash
base64 -w 0 credentials.json
base64 -w 0 token.json
```

2. Ενημερώστε τα secrets στο GitHub (Settings > Secrets and variables > Actions)

### ❌ "Error refreshing credentials"

```
google.auth.exceptions.RefreshError: ('invalid_grant: Token has been expired or revoked.')
```

**Λύση**: Το token έχει λήξει.

1. Τρέξτε το script locally μία φορά:
```bash
python scraper.py
```

2. Θα ανοίξει browser για re-authentication
3. Συνδεθείτε ξανά
4. Δημιουργήστε νέο base64 string για το `token.json`
5. Ενημερώστε το `GOOGLE_TOKEN_BASE64` secret στο GitHub

## 📅 Calendar Issues

### ❌ Δεν εμφανίζονται events

**Πιθανές Αιτίες**:

#### 1. Λάθος Calendar ID

**Έλεγχος**:
```python
# Τρέξτε αυτό locally για να δείτε ποια calendars έχετε
from google_auth import authenticate
service = authenticate()
calendars = service.calendarList().list().execute()
for cal in calendars['items']:
    print(f"{cal['summary']}: {cal['id']}")
```

**Λύση**: Βεβαιωθείτε ότι το `CALENDAR_ID` secret δείχνει στο σωστό calendar.

#### 2. Calendar δεν είναι ορατό

**Λύση**: 
1. Ανοίξτε το Google Calendar
2. Ελέγξτε ότι το calendar είναι checked (visible)
3. Refresh τη σελίδα

#### 3. Τα events προστέθηκαν αλλά σε διαφορετικό calendar

**Λύση**: Ελέγξτε όλα τα calendars σας, ειδικά το "primary".

### ❌ Διπλότυπα Events

**Πρόβλημα**: Βλέπετε τον ίδιο αγώνα 2+ φορές.

**Αιτία**: Το duplicate detection δεν λειτουργεί σωστά.

**Λύση**:

1. **Προσωρινή**: Διαγράψτε τα διπλότυπα manually
2. **Μόνιμη**: Ελέγξτε τον κώδικα duplicate detection

```python
# Στο scraper.py, βεβαιωθείτε ότι έχετε:
def is_duplicate(existing_events, new_event_summary, new_start_time):
    for event in existing_events:
        event_start = event['start'].get('dateTime', event['start'].get('date'))
        event_start_dt = datetime.fromisoformat(event_start.replace('Z', '+00:00'))
        
        # Ίδια ημερομηνία;
        if event_start_dt.date() == new_start_time.date():
            # Ίδιες ομάδες;
            # Εξάγουμε τις ομάδες από το summary
            teams_in_new = new_event_summary.split(' - ')
            if len(teams_in_new) == 2:
                team1, team2 = teams_in_new[0], teams_in_new[1]
                if team1 in event.get('summary', '') and team2 in event.get('summary', ''):
                    return True
    return False
```

### ❌ Events εμφανίζονται σε 2 μέρες ("Day 1/2")

**Πρόβλημα**: Αγώνες που αρχίζουν αργά το βράδυ εμφανίζονται σε 2 ημέρες.

**Αιτία**: Το event duration είναι πολύ μεγάλο.

**Λύση**: Μειώστε τη διάρκεια στις 2 ώρες (δείτε [Configuration](Configuration)).

```python
# Στο scraper.py
end_time = start_time + timedelta(hours=2)  # ΟΧΙ hours=4
```

### ❌ Λάθος Timezone

**Πρόβλημα**: Τα events εμφανίζονται σε λάθος ώρα.

**Λύση**: Ελέγξτε το timezone configuration:

```python
# Στο scraper.py
import pytz
tz = pytz.timezone('Europe/Athens')  # Σωστό timezone;

# Βεβαιωθείτε ότι χρησιμοποιείται
start_time = tz.localize(datetime.combine(event_date, event_time))
```

## 🔐 Authentication Issues

### ❌ "Credentials not found"

```
FileNotFoundError: credentials.json not found
```

**Αιτία**: Το GitHub Actions δεν μπορεί να βρει το credentials.json.

**Λύση**: Ελέγξτε το workflow file:

```yaml
- name: Decode credentials
  run: |
    echo "${{ secrets.GOOGLE_CREDENTIALS_BASE64 }}" | base64 -d > credentials.json
    echo "${{ secrets.GOOGLE_TOKEN_BASE64 }}" | base64 -d > token.json
```

### ❌ "Access blocked: This app's request is invalid"

**Πρόβλημα**: Η OAuth consent screen δεν είναι σωστά ρυθμισμένη.

**Λύση**:
1. Πηγαίνετε στο [Google Cloud Console](https://console.cloud.google.com/)
2. APIs & Services > OAuth consent screen
3. Προσθέστε το email σας στα **Test users**
4. Κάντε **Save**
5. Δοκιμάστε ξανά

### ❌ "insufficient permissions"

```
HttpError 403: Insufficient Permission
```

**Λύση**: Διαγράψτε το `token.json` και authenticate ξανά:

```bash
rm token.json
python scraper.py
```

Θα ζητήσει permissions ξανά. Βεβαιωθείτε ότι δίνετε όλα τα permissions.

## 🌐 Scraping Issues

### ❌ "No games found"

**Πρόβλημα**: Το script δεν βρίσκει αγώνες.

**Αιτία 1**: Το site άλλαξε structure.

**Λύση**: Ελέγξτε το HTML structure:

```python
# Diagnostic script
import requests
from bs4 import BeautifulSoup

url = "https://www.paobc.gr/schedule/"
response = requests.get(url)
soup = BeautifulSoup(response.content, 'html.parser')

# Εκτυπώστε το HTML για έλεγχο
print(soup.prettify())
```

**Αιτία 2**: Το site είναι down.

**Λύση**: Περιμένετε λίγο και δοκιμάστε ξανά.

### ❌ "Error parsing date"

```
ValueError: time data '...' does not match format
```

**Αιτία**: Νέο format ημερομηνίας στο site.

**Λύση**: Ενημερώστε το date parsing:

```python
# Στο scraper.py, προσθέστε νέα formats
date_formats = [
    "%A %d %B %Y",  # Τρίτη 14 Ιανουαρίου 2025
    "%d/%m/%Y",     # 14/01/2025
    # Προσθέστε νέα formats εδώ
]
```

## 📱 Mobile/iOS Issues

### ❌ Calendar link δεν λειτουργεί στο iPhone

**Πρόβλημα**: Το calendar link δεν ανοίγει στο iOS Calendar app.

**Λύση**: Χρησιμοποιήστε `webcal://` αντί για `https://`:

1. Βρείτε το calendar link:
   - Google Calendar > Settings > Integrate calendar
   - Public URL to this calendar

2. Αντικαταστήστε `https://` με `webcal://`:
```
webcal://calendar.google.com/calendar/ical/...
```

3. Ανοίξτε αυτό το link στο iPhone Safari
4. Θα ανοίξει το Calendar app αυτόματα

Δείτε περισσότερα στην σελίδα [Calendar Sharing](Calendar-Sharing).

## 🔍 Debugging Tips

### Enable Debug Logging

Προσθέστε debug logging στο `scraper.py`:

```python
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

# Στον κώδικα
logging.debug(f"Found event: {event_summary}")
logging.debug(f"Start time: {start_time}")
```

### Check GitHub Actions Logs

1. Repository > **Actions** tab
2. Κάντε κλικ στο workflow run
3. Κάντε expand κάθε step για να δείτε details
4. Αναζητήστε για error messages (κόκκινο χρώμα)

### Test Locally First

Πριν κάνετε push στο GitHub, τρέξτε locally:

```bash
# Εγκατάσταση dependencies
pip install -r requirements.txt

# Τρέξτε το script
python scraper.py

# Ελέγξτε τα logs
```

### Validate JSON Files

Ελέγξτε ότι τα JSON files είναι valid:

```bash
# Για credentials.json
python -m json.tool credentials.json

# Για token.json
python -m json.tool token.json
```

Αν δείτε error, τα files είναι corrupted.

## 🆘 Getting Help

### Πριν ανοίξετε Issue

Συλλέξτε τις παρακάτω πληροφορίες:

1. **Error message**: Copy-paste το ακριβές error
2. **Workflow logs**: Από το GitHub Actions
3. **Python version**: `python --version`
4. **OS**: Windows/Mac/Linux
5. **Βήματα αναπαραγωγής**: Τι κάνατε πριν το error;

### Create an Issue

1. Πηγαίνετε στο https://github.com/RhamnusiaGr/PaoBcScraper/issues
2. Κάντε κλικ **New Issue**
3. Συμπεριλάβετε όλες τις πληροφορίες παραπάνω
4. Μην δημοσιεύσετε credentials ή tokens!

## 🔗 Χρήσιμα Links

- [Google Calendar API Documentation](https://developers.google.com/calendar)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Python datetime Documentation](https://docs.python.org/3/library/datetime.html)
- [BeautifulSoup Documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)

## 🎯 Quick Fixes Checklist

Αν κάτι δεν δουλεύει, δοκιμάστε με αυτή τη σειρά:

- [ ] Ελέγξτε τα GitHub Actions logs
- [ ] Επιβεβαιώστε ότι τα secrets είναι σωστά
- [ ] Δοκιμάστε το script locally
- [ ] Ελέγξτε ότι το Google Calendar API είναι enabled
- [ ] Βεβαιωθείτε ότι το token.json είναι valid (δημιουργήστε νέο αν χρειάζεται)
- [ ] Ελέγξτε ότι το site (paobc.gr) είναι προσβάσιμο
- [ ] Κάντε manual trigger ενός workflow run
- [ ] Διαβάστε προσεκτικά τα error messages

Αν τίποτα από αυτά δεν λειτουργεί, ανοίξτε ένα Issue!

## 🔗 Σχετικές Σελίδες

- [Installation & Setup](Installation-&-Setup) - Αρχική εγκατάσταση
- [Configuration](Configuration) - Προσαρμογή ρυθμίσεων
- [How It Works](How-It-Works) - Τεχνικές λεπτομέρειες
