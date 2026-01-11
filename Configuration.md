# Configuration

Αυτός ο οδηγός εξηγεί πώς να προσαρμόσετε τις ρυθμίσεις του PaoBcScraper.

## ⚙️ Environment Variables

Το script χρησιμοποιεί τις παρακάτω μεταβλητές:

### `CALENDAR_ID` (Προαιρετικό)

**Τι κάνει**: Καθορίζει ποιο Google Calendar θα χρησιμοποιηθεί.

**Default**: Αν δεν οριστεί, χρησιμοποιείται το `primary` calendar (το κύριο σας calendar).

**Πότε να το χρησιμοποιήσετε**:
- Θέλετε να κρατάτε τους αγώνες του ΠΑΟ σε ξεχωριστό calendar
- Θέλετε να κοινοποιείτε μόνο το calendar των αγώνων (όχι το προσωπικό σας)

**Πώς να το ορίσετε**:

1. Δημιουργήστε ένα νέο calendar στο Google Calendar:
   - Ανοίξτε το [Google Calendar](https://calendar.google.com/)
   - Κάντε κλικ στο **+** δίπλα στο "Other calendars"
   - Επιλέξτε **Create new calendar**
   - Όνομα: π.χ. "PAO BC Games"
   - Κάντε **Create calendar**

2. Βρείτε το Calendar ID:
   - Κάντε κλικ στα 3 dots δίπλα στο νέο calendar
   - Επιλέξτε **Settings and sharing**
   - Scroll down στο **Integrate calendar**
   - Αντιγράψτε το **Calendar ID** (μοιάζει με: `abc123@group.calendar.google.com`)

3. Προσθέστε το στα GitHub Secrets:
   - Πηγαίνετε στο repository σας > **Settings** > **Secrets and variables** > **Actions**
   - Κάντε κλικ **New repository secret**
   - Name: `CALENDAR_ID`
   - Secret: Paste το Calendar ID
   - Κάντε **Add secret**

4. Ενημερώστε το `scraper.py` (αν χρειάζεται):
```python
# Στο scraper.py, το script ήδη ελέγχει για CALENDAR_ID
calendar_id = os.getenv('CALENDAR_ID', 'primary')
```

## 🕐 Αλλαγή Ωραρίου GitHub Actions

**Default**: Το workflow τρέχει στις **10:00 π.μ.** (ώρα Ελλάδας) κάθε μέρα.

### Πώς να αλλάξετε την ώρα:

1. Ανοίξτε το αρχείο `.github/workflows/scrape.yml`
2. Βρείτε τη γραμμή με το `cron`:

```yaml
on:
  schedule:
    - cron: '0 7 * * *'  # 07:00 UTC = 10:00 Greece
```

3. Αλλάξτε την ώρα:

**Σημαντικό**: Το cron χρησιμοποιεί **UTC time**, όχι ώρα Ελλάδας!

Για να υπολογίσετε:
- **Χειμώνας** (Νοέμβριος - Μάρτιος): UTC + 2 = Greece Time
  - Για 10:00 Greece → 08:00 UTC → `cron: '0 8 * * *'`
  - Για 14:00 Greece → 12:00 UTC → `cron: '0 12 * * *'`
  
- **Καλοκαίρι** (Απρίλιος - Οκτώβριος): UTC + 3 = Greece Time
  - Για 10:00 Greece → 07:00 UTC → `cron: '0 7 * * *'`
  - Για 14:00 Greece → 11:00 UTC → `cron: '0 11 * * *'`

**Παραδείγματα**:

```yaml
# Κάθε μέρα στις 08:00 π.μ. (Greece time - χειμώνας)
- cron: '0 6 * * *'

# Κάθε μέρα στις 14:00 (Greece time - χειμώνας)
- cron: '0 12 * * *'

# Κάθε μέρα στις 20:00 (Greece time - χειμώνας)
- cron: '0 18 * * *'

# Δύο φορές την ημέρα: 10:00 και 18:00 (Greece time - χειμώνας)
- cron: '0 8 * * *'
- cron: '0 16 * * *'
```

### Cron Syntax Explained

```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 6) (Sunday to Saturday)
│ │ │ │ │
│ │ │ │ │
* * * * *
```

**Παραδείγματα**:
- `0 8 * * *` = Κάθε μέρα στις 08:00 UTC
- `0 */6 * * *` = Κάθε 6 ώρες
- `0 8 * * 1` = Κάθε Δευτέρα στις 08:00 UTC
- `0 8 1 * *` = Την 1η κάθε μήνα στις 08:00 UTC

### Προσοχή με Daylight Saving Time

Το GitHub Actions **δεν προσαρμόζεται αυτόματα** στην αλλαγή θερινής ώρας!

**Λύση**: Ορίστε 2 ξεχωριστά cron jobs αν θέλετε την ίδια ώρα όλο το χρόνο:

```yaml
on:
  schedule:
    # Χειμώνας: 10:00 Greece = 08:00 UTC
    - cron: '0 8 * 11-3 *'  # Νοέμβριος έως Μάρτιος
    # Καλοκαίρι: 10:00 Greece = 07:00 UTC
    - cron: '0 7 * 4-10 *'  # Απρίλιος έως Οκτώβριος
```

## 🌍 Timezone Configuration

**Default**: `Europe/Athens`

Αν θέλετε να αλλάξετε το timezone (π.χ. αν μετακομίσατε):

1. Ανοίξτε το `scraper.py`
2. Βρείτε τη γραμμή:

```python
tz = pytz.timezone('Europe/Athens')
```

3. Αλλάξτε σε άλλο timezone:

```python
# Για Κύπρο
tz = pytz.timezone('Asia/Nicosia')

# Για Λονδίνο
tz = pytz.timezone('Europe/London')

# Για Νέα Υόρκη
tz = pytz.timezone('America/New_York')
```

Πλήρης λίστα timezones: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones

## ⏱️ Event Duration

**Default**: 2 ώρες

Αν θέλετε να αλλάξετε τη διάρκεια των events:

1. Ανοίξτε το `scraper.py`
2. Βρείτε τη γραμμή:

```python
end_time = start_time + timedelta(hours=2)
```

3. Αλλάξτε τον αριθμό:

```python
# Για 3 ώρες
end_time = start_time + timedelta(hours=3)

# Για 1.5 ώρες
end_time = start_time + timedelta(hours=1, minutes=30)

# Για 90 λεπτά
end_time = start_time + timedelta(minutes=90)
```

**⚠️ Προσοχή**: Μεγάλη διάρκεια μπορεί να προκαλέσει:
- Events που "ξεχειλίζουν" στην επόμενη μέρα
- Εμφάνιση "Day 1/2, Day 2/2" στο calendar
- Confusion με την ημερομηνία

**Σύσταση**: Κρατήστε τις 2 ώρες για βέλτιστα αποτελέσματα.

## 📄 Event Format

Μπορείτε να προσαρμόσετε πώς εμφανίζονται τα events στο calendar.

### Event Summary (Τίτλος)

**Default**: `"Παναθηναϊκός AKTOR - Ζαλγκίρις Κάουνας"`

Αλλάξτε στο `scraper.py`:

```python
# Πρόσθεση emoji
event_summary = f"🏀 {teams}"

# Πρόσθεση διοργάνωσης
event_summary = f"[{competition}] {teams}"

# Πρόσθεση ώρας
event_summary = f"{time_str} - {teams}"
```

### Event Description (Περιγραφή)

**Default**: Το όνομα της διοργάνωσης (π.χ. "Euroleague")

Αλλάξτε για να προσθέσετε περισσότερες πληροφορίες:

```python
description = f"""
Διοργάνωση: {competition}
Ομάδες: {teams}
Τοποθεσία: {location}
Ώρα: {time_str}

Πηγή: https://www.paobc.gr/schedule/
"""
```

### Event Location (Τοποθεσία)

**Default**: Το γήπεδο που βρίσκεται στο site (π.χ. "ΟΑΚΑ")

Μπορείτε να προσθέσετε full address:

```python
# Mapping γηπέδων σε διευθύνσεις
venues = {
    "ΟΑΚΑ": "Λεωφόρος Σπύρου Λούη, Μαρούσι 151 23",
    "Ειρηνικός": "Λ. Αλεξάνδρας, Αθήνα",
    # ...
}

location = venues.get(venue, venue)
```

## 🎨 Calendar Colors

Μπορείτε να ορίσετε χρώματα ανά διοργάνωση:

```python
# Στο event body
color_map = {
    'Euroleague': '1',  # Lavender
    'Basket League': '2',  # Sage
    'Greek Cup': '3',  # Grape
}

event = {
    'summary': event_summary,
    'colorId': color_map.get(competition, '0'),  # Default color
    # ...
}
```

Διαθέσιμα χρώματα:
- `1`: Lavender
- `2`: Sage
- `3`: Grape
- `4`: Flamingo
- `5`: Banana
- `6`: Tangerine
- `7`: Peacock
- `8`: Graphite
- `9`: Blueberry
- `10`: Basil
- `11`: Tomato

## 🔔 Event Reminders

Προσθέστε υπενθυμίσεις στα events:

```python
event = {
    'summary': event_summary,
    'reminders': {
        'useDefault': False,
        'overrides': [
            {'method': 'popup', 'minutes': 30},  # 30 λεπτά πριν
            {'method': 'email', 'minutes': 120},  # 2 ώρες πριν
        ],
    },
    # ...
}
```

## 📊 Logging Level

Προσαρμόστε το επίπεδο logging:

```python
import logging

# Περισσότερες πληροφορίες
logging.basicConfig(level=logging.DEBUG)

# Λιγότερες πληροφορίες (μόνο errors)
logging.basicConfig(level=logging.ERROR)

# Μέτριο επίπεδο (default)
logging.basicConfig(level=logging.INFO)
```

## 🚫 Filtering Events

Αν θέλετε να φιλτράρετε συγκεκριμένους αγώνες:

```python
# Μόνο Euroleague
if competition != "Euroleague":
    continue

# Μόνο εντός έδρας
if "Παναθηναϊκός" not in teams.split('-')[0]:
    continue

# Εξαίρεση φιλικών
if "Φιλικός" in competition:
    continue
```

## 💾 Local Testing Configuration

Για local development, δημιουργήστε ένα `.env` αρχείο:

```bash
# .env
CALENDAR_ID=your_calendar_id@group.calendar.google.com
# Προσθέστε άλλες μεταβλητές εδώ
```

Στο `scraper.py`:

```python
from dotenv import load_dotenv
load_dotenv()

calendar_id = os.getenv('CALENDAR_ID', 'primary')
```

## 🔗 Σχετικές Σελίδες

- [Installation & Setup](Installation-&-Setup) - Αρχική εγκατάσταση
- [How It Works](How-It-Works) - Τεχνικές λεπτομέρειες
- [Troubleshooting](Troubleshooting) - Λύσεις σε προβλήματα
