# Programme installieren / Install Programs

**🇩🇪 [Deutsch](#deutsch) · 🇬🇧 [English](#english)**

---

# Deutsch

## Voraussetzung: WinGet

Die Install-Funktion nutzt **WinGet** (Windows Package Manager), den offiziellen Microsoft Package Manager.

WinGet installieren: [https://aka.ms/getwinget](https://aka.ms/getwinget)  
Oder: Microsoft Store → "App Installer" suchen

WinGet prüfen:
```powershell
winget --version
```

## Programm suchen (Menüpunkt 1)

1. `[1] Programm suchen` wählen
2. Suchbegriff eingeben (mind. 2 Zeichen)
3. Aus Ergebnisliste Nummer wählen
4. Mit `[J]` bestätigen → Installation startet

**Bereits installierte Programme** werden mit `[INSTALLIERT]` markiert — eine erneute Installation aktualisiert sie.

**Navigation bei vielen Ergebnissen:**
- `[N]` → Nächste Seite
- `[V]` → Vorherige Seite  
- `[S]` → Neue Suche
- `[0]` → Zurück

## Liste installieren (Menüpunkt 2)

Für die Batch-Installation mehrerer Programme auf einmal.

### App-Liste erstellen

Erstelle eine Textdatei (z.B. `meine-apps.txt`):

```
# Meine Standard-Programme
# Zeilen mit # werden ignoriert

# Browser
Mozilla.Firefox
Google.Chrome

# Produktivität  
Microsoft.VisualStudioCode
Notepad++.Notepad++

# Medien
VideoLAN.VLC
Spotify.Spotify

# Tools
7zip.7zip
WinRAR.WinRAR
```

### WinGet Package IDs finden

```powershell
# In der Suchfunktion angezeigt
winget search vlc

# Oder direkt:
winget search "visual studio code"
```

### Ablauf

1. `[2] Liste installieren` wählen
2. Pfad zur Textdatei eingeben (oder Datei ins Fenster ziehen)
3. Vorschau: bereits installierte und ausstehende Programme
4. Mit `[J]` bestätigen → alle ausstehenden werden installiert

## Liste erstellen / Exportieren (Menüpunkt 3)

Alle installierten Programme als App-Liste exportieren — ideal für Backups oder neue PCs.

### Ablauf

1. `[3] Liste erstellen` wählen
2. Alle installierten WinGet-Programme werden geladen
3. Mit Nummern Programme markieren (`[X]`)
4. `[A]` = Alle auswählen · `[K]` = Alle abwählen
5. `[S]` = Speichern → Dateiname eingeben
6. Gespeichert als `dateiname.txt` im Programmordner

### Beispiel-Workflow: PC-Migration

```
Alter PC:
1. Androidy Tools starten
2. Programme installieren → Liste erstellen
3. Alle auswählen → Speichern als "pc-migration.txt"
4. Datei auf USB oder Cloud kopieren

Neuer PC:
1. Androidy Tools starten  
2. Programme installieren → Liste installieren
3. "pc-migration.txt" auswählen
4. Alle Programme werden automatisch installiert
```

---

# English

## Prerequisite: WinGet

The install feature uses **WinGet** (Windows Package Manager), Microsoft's official package manager.

Install WinGet: [https://aka.ms/getwinget](https://aka.ms/getwinget)  
Or: Microsoft Store → search "App Installer"

Verify WinGet:
```powershell
winget --version
```

## Search Program (Menu item 1)

1. Select `[1] Search program`
2. Enter search term (min. 2 characters)
3. Choose number from results list
4. Confirm with `[J]` → installation starts

**Already installed programs** are marked with `[INSTALLED]` — reinstalling them will update them.

**Navigation with many results:**
- `[N]` → Next page
- `[V]` → Previous page
- `[S]` → New search
- `[0]` → Back

## Install from List (Menu item 2)

For batch installation of multiple programs at once.

### Create an App List

Create a text file (e.g. `my-apps.txt`):

```
# My Standard Programs
# Lines starting with # are ignored

# Browsers
Mozilla.Firefox
Google.Chrome

# Productivity
Microsoft.VisualStudioCode
Notepad++.Notepad++

# Media
VideoLAN.VLC
Spotify.Spotify

# Tools
7zip.7zip
WinRAR.WinRAR
```

### Find WinGet Package IDs

```powershell
# Shown in the search function
winget search vlc

# Or directly:
winget search "visual studio code"
```

### Process

1. Select `[2] Install from list`
2. Enter path to text file (or drag file into window)
3. Preview: already installed and pending programs
4. Confirm with `[J]` → all pending programs are installed

## Create List / Export (Menu item 3)

Export all installed programs as an app list — ideal for backups or new PCs.

### Process

1. Select `[3] Create list`
2. All installed WinGet programs are loaded
3. Mark programs with numbers (`[X]`)
4. `[A]` = Select all · `[K]` = Deselect all
5. `[S]` = Save → enter filename
6. Saved as `filename.txt` in program folder

### Example Workflow: PC Migration

```
Old PC:
1. Start Androidy Tools
2. Install programs → Create list
3. Select all → Save as "pc-migration.txt"
4. Copy file to USB or cloud

New PC:
1. Start Androidy Tools
2. Install programs → Install from list
3. Select "pc-migration.txt"
4. All programs are installed automatically
```
