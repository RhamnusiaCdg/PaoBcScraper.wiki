# Calendar Sharing

Αφού ρυθμίσετε το PaoBcScraper, μπορείτε να κοινοποιήσετε το calendar σας σε διάφορες συσκευές και πλατφόρμες.

## 📱 Κοινοποίηση σε iPhone/iPad

### Μέθοδος 1: Webcal Link (Προτεινόμενο)

Αυτή είναι η καλύτερη μέθοδος για iOS συσκευές.

#### Βήμα 1: Βρείτε το Calendar Link

1. Ανοίξτε το [Google Calendar](https://calendar.google.com/) στον υπολογιστή σας
2. Βρείτε το calendar στα αριστερά (π.χ. "PAO BC Games")
3. Κάντε κλικ στα **3 dots** (⋮) δίπλα στο calendar
4. Επιλέξτε **Settings and sharing**
5. Scroll down στην ενότητα **Access permissions**
6. ✅ Check το **Make available to public**
7. Scroll down στην ενότητα **Integrate calendar**
8. Αντιγράψτε το **Public URL to this calendar**

Θα μοιάζει με:
```
https://calendar.google.com/calendar/ical/abc123%40group.calendar.google.com/public/basic.ics
```

#### Βήμα 2: Μετατροπή σε Webcal

Αντικαταστήστε το `https://` με `webcal://`:

**Πριν**:
```
https://calendar.google.com/calendar/ical/abc123%40group.calendar.google.com/public/basic.ics
```

**Μετά**:
```
webcal://calendar.google.com/calendar/ical/abc123%40group.calendar.google.com/public/basic.ics
```

#### Βήμα 3: Προσθήκη στο iPhone

**Επιλογή A: Μέσω Safari**

1. Στείλτε το webcal link στον εαυτό σας (email, messages, notes)
2. Ανοίξτε το link στο **Safari** (όχι Chrome!)
3. Θα εμφανιστεί popup: "Subscribe to Calendar?"
4. Κάντε **Subscribe**
5. Ολοκληρώθηκε! ✅

**Επιλογή B: Μέσω Settings**

1. Ανοίξτε **Settings** > **Calendar** > **Accounts**
2. Tap **Add Account** > **Other**
3. Tap **Add Subscribed Calendar**
4. Paste το webcal link
5. Tap **Next**
6. Προσαρμόστε τις ρυθμίσεις (όνομα, χρώμα)
7. Tap **Save**

#### Πλεονεκτήματα Webcal

✅ Αυτόματη συγχρονισμός
✅ Μικρότερη καθυστέρηση ενημερώσεων (συνήθως 15-30 λεπτά)
✅ Εμφανίζεται ως native iOS calendar
✅ Offline access (cache)

### Μέθοδος 2: Google Calendar App

Πιο απλή μέθοδος αλλά απαιτεί εγκατάσταση app.

1. Κατεβάστε το **Google Calendar app** από το App Store
2. Συνδεθείτε με το Google account σας
3. Το calendar θα εμφανιστεί αυτόματα
4. Tap το **☰** menu > **Settings** > **Events**
5. Enable **Show events from Gmail** (προαιρετικό)

#### Πλεονεκτήματα Google Calendar App

✅ Άμεσος συγχρονισμός
✅ Καλύτερη ενσωμάτωση με Google services
✅ Περισσότερες επιλογές customization

## 🤖 Κοινοποίηση σε Android

### Μέθοδος 1: Αυτόματη (Default)

Αν χρησιμοποιείτε το ίδιο Google account:

1. Τα events εμφανίζονται αυτόματα στο Google Calendar app
2. Δεν χρειάζεται καμία ενέργεια!

### Μέθοδος 2: Manual Sync (Άλλο Account)

Αν θέλετε να δείτε το calendar σε διαφορετικό Google account:

1. Ανοίξτε το [Google Calendar](https://calendar.google.com/)
2. Βρείτε το calendar > **Settings and sharing**
3. Scroll στο **Share with specific people or groups**
4. Κάντε **Add people** > Προσθέστε το άλλο email σας
5. Επιλέξτε **See all event details**
6. **Send**

Στο Android device:
1. Ανοίξτε Google Calendar app
2. Tap **☰** > **Settings**
3. Επιλέξτε το account σας
4. Το κοινόχρηστο calendar θα εμφανιστεί αυτόματα

### Μέθοδος 3: ICS File Import

1. Κατεβάστε το `.ics` file από το Google Calendar
2. Μεταφέρετε το στο Android
3. Ανοίξτε το με το Calendar app
4. Tap **Import**

**Σημείωση**: Αυτή η μέθοδος είναι μιας φοράς, δεν συγχρονίζεται αυτόματα.

## 💻 Κοινοποίηση σε Desktop

### Windows

**Outlook**:

1. Ανοίξτε Outlook
2. File > **Account Settings** > **Internet Calendars**
3. Κάντε **New**
4. Paste το calendar URL (ics format)
5. **Add**

**Windows Calendar**:

1. Ανοίξτε Calendar app
2. Settings > **Manage Accounts**
3. **Add account** > **iCloud**
4. Εισάγετε τα Google credentials

### Mac

**Apple Calendar**:

1. Ανοίξτε Calendar app
2. File > **New Calendar Subscription**
3. Paste το webcal link
4. **Subscribe**
5. Προσαρμόστε refresh frequency (προτείνεται: every 15 minutes)

**Outlook για Mac**:

Ίδια διαδικασία με Windows Outlook.

## 🌐 Web Access (Οποιαδήποτε Συσκευή)

Η πιο εύκολη μέθοδος για γρήγορη πρόσβαση:

1. Ανοίξτε browser
2. Πηγαίνετε στο https://calendar.google.com/
3. Συνδεθείτε με το Google account σας
4. Το calendar εμφανίζεται αυτόματα

**Tip**: Προσθέστε το Google Calendar ως bookmark για γρήγορη πρόσβαση.

## 👨‍👩‍👧‍👦 Κοινοποίηση με Άλλους

Αν θέλετε να μοιραστείτε το calendar με φίλους/οικογένεια:

### Μέθοδος 1: Public Calendar

**Βήμα 1: Κάντε το Calendar Public**

1. Google Calendar > Calendar Settings
2. **Access permissions**
3. ✅ Check **Make available to public**
4. (Προαιρετικό) Check **See all event details**

**Βήμα 2: Μοιραστείτε το Link**

Μοιραστείτε το webcal link με τους φίλους σας:
```
webcal://calendar.google.com/calendar/ical/YOUR_CALENDAR_ID/public/basic.ics
```

Μπορούν να το προσθέσουν στο δικό τους calendar app.

### Μέθοδος 2: Shared Calendar (Private)

Πιο ασφαλής μέθοδος αν δεν θέλετε να είναι public:

1. Google Calendar > Calendar Settings
2. **Share with specific people or groups**
3. Κάντε **Add people**
4. Εισάγετε τα email addresses
5. Επιλέξτε permission level:
   - **See all event details** (προτείνεται)
   - **Make changes to events**
   - **Make changes and manage sharing**
6. **Send**

Οι παραλήπτες θα λάβουν email invite.

## ⚙️ Advanced: Embedding στο Website

Αν έχετε website και θέλετε να εμφανίσετε το calendar:

1. Google Calendar > Calendar Settings
2. **Integrate calendar**
3. Αντιγράψτε το **Embed code**

```html
<iframe src="https://calendar.google.com/calendar/embed?src=YOUR_CALENDAR_ID" 
        style="border: 0" 
        width="800" 
        height="600" 
        frameborder="0" 
        scrolling="no">
</iframe>
```

Προσαρμόστε το width/height όπως θέλετε.

## 📊 Sync Frequency

Διαφορετικές μέθοδοι έχουν διαφορετικό sync interval:

| Μέθοδος | Sync Frequency | Delay |
|---------|----------------|-------|
| Google Calendar App | Real-time | ~1-5 min |
| Webcal (iOS) | Every 15-30 min | 15-30 min |
| Outlook | Every 1 hour | 1+ hour |
| Apple Calendar | Configurable | 15 min - 1 week |

**Tip**: Για ταχύτερη ενημέρωση, χρησιμοποιήστε το Google Calendar app.

## 🔒 Privacy Considerations

### Public vs Private

**Public Calendar**:
- ✅ Εύκολο share με οποιονδήποτε
- ✅ Webcal links work out of the box
- ❌ Οποιοσδήποτε με το link μπορεί να το δει
- ❌ Δεν προτείνεται για προσωπικά calendars

**Private Calendar**:
- ✅ Μόνο συγκεκριμένα άτομα έχουν access
- ✅ Καλύτερος έλεγχος permissions
- ❌ Πιο περίπλοκο setup
- ❌ Webcal links δεν λειτουργούν (χρειάζεται Google account)

### Προτάσεις

Για το PAO BC calendar:
- **Public** είναι safe (δημόσια πληροφορία)
- Δεν περιέχει προσωπικά δεδομένα
- Εύκολο να κοινοποιηθεί με άλλους fans

Για προσωπικά calendars:
- Κρατήστε τα **Private**
- Μοιραστείτε μόνο με specific people

## 🔧 Troubleshooting

### Calendar δεν συγχρονίζεται στο iPhone

**Λύση 1**: Force Refresh
1. Settings > Calendar > Accounts
2. Tap το Subscribed Calendar
3. Tap **Refetch**

**Λύση 2**: Resubscribe
1. Διαγράψτε το subscribed calendar
2. Προσθέστε το ξανά με το webcal link

### Events δεν εμφανίζονται

**Έλεγχος**:
- ✅ Το calendar είναι checked (visible)
- ✅ Το device έχει internet connection
- ✅ Το calendar URL είναι σωστό
- ✅ Περιμένετε 15-30 λεπτά για sync

### "Cannot Subscribe to Calendar" error (iOS)

**Αιτία**: Το calendar δεν είναι public.

**Λύση**:
1. Google Calendar > Make available to public
2. Δοκιμάστε ξανά

## 📲 Calendar Apps Comparison

| App | Platform | Sync Speed | Offline | Cost |
|-----|----------|------------|---------|------|
| Google Calendar | iOS/Android/Web | ⭐⭐⭐⭐⭐ | ✅ | Free |
| Apple Calendar | iOS/Mac | ⭐⭐⭐⭐ | ✅ | Free |
| Outlook | All | ⭐⭐⭐ | ✅ | Free/Paid |
| Fantastical | iOS/Mac | ⭐⭐⭐⭐⭐ | ✅ | Paid |
| Microsoft To Do | All | ⭐⭐⭐ | ✅ | Free |

**Σύσταση**: Google Calendar για καλύτερα αποτελέσματα.

## 🎨 Customization

### Αλλαγή Χρώματος (iOS)

1. Calendar app > Calendars
2. Tap το **(i)** δίπλα στο subscribed calendar
3. Επιλέξτε νέο χρώμα

### Αλλαγή Χρώματος (Google Calendar)

1. Google Calendar > Calendar Settings
2. **Event settings**
3. Επιλέξτε default color

### Notifications

**iOS**:
1. Settings > Calendar > Default Alert Times
2. Ορίστε όπως προτιμάτε

**Google Calendar**:
1. Calendar Settings > Event settings
2. Add notification (π.χ. 30 minutes before)

## 🔗 Σχετικές Σελίδες

- [Installation & Setup](Installation-&-Setup) - Αρχική εγκατάσταση
- [Configuration](Configuration) - Προσαρμογή ρυθμίσεων
- [Troubleshooting](Troubleshooting) - Λύσεις σε προβλήματα
