# Update-Check

**🇩🇪 [Deutsch](#deutsch) · 🇬🇧 [English](#english)**

---

# Deutsch

## Funktionsweise

Der Update-Check vergleicht die installierte Version mit dem neuesten GitHub Release.

**Ablauf:**
1. GitHub Releases API abfragen (Timeout: 5 Sekunden)
2. Versionsnummern vergleichen
3. Bei neuer Version: Benutzer fragen `[J/N]`
4. Bei `J`: ZIP herunterladen → Backup anlegen → Dateien ersetzen → Neu starten
5. Bei `N` oder kein Internet: Nichts passiert, Tool läuft normal weiter

## Manueller Update-Check

Über das Hauptmenü: `[3] Update-Check`

## Automatischer Start-Check (Androidy-Updater.ps1)

Wenn `Androidy-Updater.ps1` im gleichen Ordner liegt, prüft die BAT **vor jedem Start** auf Updates:

```
Beim Start:
  BAT → Androidy-Updater.ps1 → GitHub API
       ├── Kein Internet / Kein Update → Tool startet normal
       └── Update verfügbar → [J/N] Frage
           ├── N → Tool startet normal
           └── J → Backup → Download → Helper-BAT → Exit 99 → Neustart
```

## Backup-Verhalten

Bei einem Update wird automatisch ein Backup angelegt:

```
Androidy-Tools/                    ← Dein Installationsordner
Androidy-Tools_backup_20260304_143022/   ← Automatisches Backup
```

Das Backup bleibt dauerhaft erhalten und muss manuell gelöscht werden.

## Offline-Betrieb

Kein Internet? Kein Problem. Der Update-Check hat einen 5-Sekunden-Timeout und schlägt **stumm** fehl — das Tool startet normal, ohne Fehlermeldung oder Verzögerung.

---

# English

## How it works

The update check compares the installed version with the latest GitHub release.

**Process:**
1. Query GitHub Releases API (timeout: 5 seconds)
2. Compare version numbers
3. On new version: ask user `[J/N]`
4. On `J`: download ZIP → create backup → replace files → restart
5. On `N` or no internet: nothing happens, tool runs normally

## Manual Update Check

Via main menu: `[3] Update-Check`

## Automatic Start Check (Androidy-Updater.ps1)

If `Androidy-Updater.ps1` is in the same folder, the BAT checks for updates **before every start**:

```
On start:
  BAT → Androidy-Updater.ps1 → GitHub API
       ├── No internet / No update → Tool starts normally
       └── Update available → [J/N] question
           ├── N → Tool starts normally
           └── J → Backup → Download → Helper BAT → Exit 99 → Restart
```

## Backup Behavior

An automatic backup is created on update:

```
Androidy-Tools/                          ← Your installation folder
Androidy-Tools_backup_20260304_143022/   ← Automatic backup
```

The backup persists permanently and must be deleted manually.

## Offline Operation

No internet? No problem. The update check has a 5-second timeout and fails **silently** — the tool starts normally without any error message or delay.
