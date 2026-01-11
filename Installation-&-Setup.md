# Installation & Setup

Αυτός ο οδηγός θα σας καθοδηγήσει βήμα-βήμα στη ρύθμιση του PaoBcScraper.

## 📋 Απαιτήσεις

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

- ✅ Λογαριασμό GitHub
- ✅ Λογαριασμό Google (για το Google Calendar)
- ✅ Βασική γνώση Git (προαιρετικά για local testing)

## 🔧 Βήμα 1: Fork το Repository

1. Πηγαίνετε στο https://github.com/RhamnusiaGr/PaoBcScraper
2. Κάντε κλικ στο κουμπί **Fork** πάνω δεξιά
3. Επιλέξτε τον λογαριασμό σας ως προορισμό

Τώρα έχετε το δικό σας αντίγραφο του project!

## 🔑 Βήμα 2: Ρύθμιση Google Calendar API

### 2.1 Δημιουργία Google Cloud Project

1. Πηγαίνετε στο [Google Cloud Console](https://console.cloud.google.com/)
2. Κάντε κλικ στο **New Project**
3. Δώστε ένα όνομα (π.χ. "PAO BC Scraper")
4. Κάντε κλικ **Create**

### 2.2 Ενεργοποίηση Google Calendar API

1. Στο Cloud Console, πηγαίνετε στο **APIs & Services** > **Library**
2. Αναζητήστε "Google Calendar API"
3. Κάντε κλικ στο **Google Calendar API**
4. Κάντε κλικ **Enable**

### 2.3 Δημιουργία OAuth Credentials

1. Πηγαίνετε στο **APIs & Services** > **Credentials**
2. Κάντε κλικ **Create Credentials** > **OAuth client ID**
3. Αν σας ζητήσει, ρυθμίστε το **OAuth consent screen**:
   - User Type: **External**
   - App name: "PAO BC Scraper" (ή όπως θέλετε)
   - User support email: Το email σας
   - Developer contact: Το email σας
   - Κάντε **Save and Continue**
   - Στα Scopes, κάντε **Save and Continue** (δεν χρειάζεται να προσθέσετε scopes εδώ)
   - Στα Test users, προσθέστε το email σας
4. Επιστρέψτε στο **Credentials** > **Create Credentials** > **OAuth client ID**
5. Application type: **Desktop app**
6. Name: "PAO BC Scraper Client"
7. Κάντε κλικ **Create**
8. **Κατεβάστε** το JSON αρχείο (κουμπί Download)
9. Μετονομάστε το σε `credentials.json`

### 2.4 Δημιουργία token.json (Local Testing)

**Σημείωση**: Αυτό το βήμα είναι προαιρετικό αν θέλετε να τρέξετε το script locally. Για GitHub Actions, θα το κάνουμε διαφορετικά.

Αν θέλετε να δοκιμάσετε locally:

1. Εγκαταστήστε Python 3.8+
2. Εγκαταστήστε τις απαιτήσεις:
```bash
pip install -r requirements.txt
```

3. Τρέξτε το script μία φορά:
```bash
python scraper.py
```

4. Θα ανοίξει ένα browser window για authentication
5. Συνδεθείτε με το Google account σας
6. Δώστε τα permissions που ζητά
7. Θα δημιουργηθεί το αρχείο `token.json` αυτόματα

## 🔐 Βήμα 3: Ρύθμιση GitHub Secrets

Τώρα πρέπει να προσθέσουμε τα credentials στο GitHub ως secrets.

### 3.1 Μετατροπή credentials σε Base64

**Στα Windows (PowerShell):**
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("credentials.json"))
```

**Στο Linux/Mac:**
```bash
base64 -w 0 credentials.json
```

Αντιγράψτε το output (ένα μεγάλο string).

### 3.2 Μετατροπή token σε Base64

Κάντε το ίδιο για το `token.json`:

**Windows:**
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("token.json"))
```

**Linux/Mac:**
```bash
base64 -w 0 token.json
```

### 3.3 Προσθήκη Secrets στο GitHub

1. Πηγαίνετε στο forked repository σας στο GitHub
2. Κάντε κλικ στο **Settings** (tab πάνω δεξιά)
3. Στο αριστερό μενού, κάντε κλικ **Secrets and variables** > **Actions**
4. Κάντε κλικ **New repository secret**
5. Προσθέστε το πρώτο secret:
   - Name: `GOOGLE_CREDENTIALS_BASE64`
   - Secret: Paste το base64 string από το credentials.json
   - Κάντε **Add secret**
6. Προσθέστε το δεύτερο secret:
   - Name: `GOOGLE_TOKEN_BASE64`
   - Secret: Paste το base64 string από το token.json
   - Κάντε **Add secret**

### 3.4 Προσθήκη Calendar ID (Προαιρετικό)

Αν θέλετε να χρησιμοποιήσετε συγκεκριμένο calendar αντί του primary:

1. Ανοίξτε το [Google Calendar](https://calendar.google.com/)
2. Στα αριστερά, βρείτε το calendar που θέλετε
3. Κάντε κλικ στα 3 dots > **Settings and sharing**
4. Scroll down στο **Integrate calendar**
5. Αντιγράψτε το **Calendar ID** (μοιάζει με email)
6. Στο GitHub, προσθέστε ένα ακόμα secret:
   - Name: `CALENDAR_ID`
   - Secret: Paste το Calendar ID

## ⚡ Βήμα 4: Ενεργοποίηση GitHub Actions

1. Στο repository σας, πηγαίνετε στο tab **Actions**
2. Αν δείτε μήνυμα "Workflows aren't being run on this forked repository", κάντε κλικ **I understand my workflows, go ahead and enable them**
3. Κάντε κλικ στο workflow **Daily PAO BC Schedule Sync**
4. Κάντε κλικ **Enable workflow**

## 🎉 Βήμα 5: Πρώτη Εκτέλεση

Μπορείτε να τρέξετε το workflow manually για να δοκιμάσετε:

1. Πηγαίνετε στο **Actions** tab
2. Επιλέξτε το **Daily PAO BC Schedule Sync** workflow
3. Κάντε κλικ **Run workflow** (δεξιά)
4. Επιλέξτε **Branch: main**
5. Κάντε κλικ **Run workflow**

Περιμένετε λίγα λεπτά και ελέγξτε:
- Τα logs στο GitHub (κάντε κλικ στο workflow run)
- Το Google Calendar σας για νέα events!

## ✅ Επιβεβαίωση

Αν όλα πήγαν καλά, θα δείτε:

- ✅ Πράσινο checkmark στο GitHub Actions
- ✅ Νέα events στο Google Calendar με τους αγώνες του ΠΑΟ
- ✅ Περίπου 60-70 events (ανάλογα με το πρόγραμμα της σεζόν)

## 🔄 Αυτόματη Εκτέλεση

Από εδώ και πέρα, το workflow θα τρέχει αυτόματα κάθε μέρα στις **10:00 π.μ.** (ώρα Ελλάδας).

## 🐛 Προβλήματα;

Αν αντιμετωπίσετε προβλήματα, δείτε την σελίδα [Troubleshooting](Troubleshooting).

## 📝 Σημειώσεις

- Το `credentials.json` και `token.json` είναι **ευαίσθητα αρχεία** - μην τα ανεβάσετε ποτέ στο GitHub!
- Το `.gitignore` ήδη τα αγνοεί, αλλά προσέξτε
- Τα GitHub Secrets είναι κρυπτογραφημένα και ασφαλή
- Μπορείτε να ανανεώσετε τα secrets οποτεδήποτε αν χρειαστεί

## 🔗 Επόμενα Βήματα

- [Configuration](Configuration) - Προσαρμόστε τις ρυθμίσεις
- [Calendar Sharing](Calendar-Sharing) - Κοινοποιήστε το calendar σε συσκευές
- [How It Works](How-It-Works) - Μάθετε πώς λειτουργεί το σύστημα
