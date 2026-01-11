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

