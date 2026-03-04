# System reinigen / System Cleaning

**🇩🇪 [Deutsch](#deutsch) · 🇬🇧 [English](#english)**

---

# Deutsch

## Übersicht

Das Clean-Modul hat drei Betriebsmodi:

| Modus | Beschreibung | Browser-Logins |
|-------|-------------|----------------|
| System-Wartung | Standard-Reinigung | ✅ Bleiben erhalten |
| Datenschutz-Modus | Maximale Spurenbeseitigung | ❌ Werden gelöscht |
| Windows Update Reparatur | WU-Problembehandlung | ✅ Nicht betroffen |

## System-Wartung (Menüpunkt 1)

Für die regelmäßige Reinigung — alle Browser-Logins bleiben erhalten.

### Was wird bereinigt?

**Browser-Caches:**

| Browser | Bereinigter Pfad |
|---------|-----------------|
| Chrome | `%LOCALAPPDATA%\Google\Chrome\User Data\*\Cache\*` |
| Chrome | `%LOCALAPPDATA%\Google\Chrome\User Data\*\Code Cache\*` |
| Firefox | `%LOCALAPPDATA%\Mozilla\Firefox\Profiles\*\cache2\entries\*` |
| Firefox | `%LOCALAPPDATA%\Mozilla\Firefox\Profiles\*\thumbnails\*` |
| Edge | `%LOCALAPPDATA%\Microsoft\Edge\User Data\*\Cache\*` |
| Edge | `%LOCALAPPDATA%\Microsoft\Edge\User Data\*\Code Cache\*` |
| Brave | `%LOCALAPPDATA%\BraveSoftware\Brave-Browser\User Data\*\Cache\*` |
| Opera | `%APPDATA%\Opera Software\Opera Stable\Cache\*` |
| Vivaldi | `%LOCALAPPDATA%\Vivaldi\User Data\*\Cache\*` |

**System:**

| Ziel | Pfad | Typische Einsparung |
|------|------|-------------------|
| User Temp | `%TEMP%\*` | 100 MB – 5 GB |
| System Temp | `C:\Windows\Temp\*` | 50 MB – 2 GB |
| Prefetch | `C:\Windows\Prefetch\*` | 10 – 200 MB |
| Papierkorb | Alle Laufwerke | Variabel |

### Ablauf

1. `[1] System reinigen` → `[1] System-Wartung`
2. "Cookies mitlöschen? [J/N]" — mit `N` antworten für Login-Erhalt
3. "Schattenkopien löschen? [J/N]" — mit `N` für sicheren Betrieb
4. "Datenträgerbereinigung: [A/S/N]"
   - `A` = Mit Dialog (wähle selbst aus)
   - `S` = Schnellmodus (automatisch)
   - `N` = Überspringen

## Datenschutz-Modus (Menüpunkt 2)

Für maximale Spurenbeseitigung — z.B. vor Weitergabe des PCs.

> ⚠️ **ACHTUNG:** Löscht alle Browser-Logins! Nach der Ausführung müssen alle Webseiten neu eingeloggt werden.

### Zusätzlich zu System-Wartung:

| Ziel | Was wird gelöscht | Auswirkung |
|------|------------------|------------|
| Browser-Cookies | Session-Tokens aller Browser | Alle Browser-Logins aufgehoben |
| Browser-Verlauf | Besuchte URLs mit Zeitstempeln | Verlauf komplett gelöscht |
| Recent Files | `%APPDATA%\Microsoft\Windows\Recent\*` | Zuletzt geöffnete Dateien |
| Jump Lists | AutomaticDestinations, CustomDestinations | Taskleisten-Sprungmenüs |
| RunMRU | HKCU Registry | Ausführen-Dialog-Verlauf |
| TypedPaths | HKCU Registry | Explorer-Adressleiste |
| Office Recent | `%APPDATA%\Microsoft\Office\Recent\*` | Zuletzt verwendete Office-Dokumente |
| DNS-Cache | `ipconfig /flushdns` | Aufgelöste Domain-Namen |
| Zwischenablage | `[Clipboard]::Clear()` | Zuletzt kopierte Daten |
| Event-Logs | Application, System, Security, Setup | Windows-Ereignisanzeige |
| Schattenkopien (opt.) | `vssadmin delete shadows /all` | ⚠️ Wiederherstellungspunkte |

## Windows Update Reparatur (Menüpunkt 3)

Bei hängenden oder fehlschlagenden Windows Updates.

### Was passiert:

```
1. Dienste stoppen:    wuauserv, cryptSvc, bits, msiserver
2. Ordner umbenennen:  SoftwareDistribution → SoftwareDistribution_old_DATUM
                       catroot2 → catroot2_old_DATUM
3. Dienste starten:    wuauserv, cryptSvc, bits, msiserver
```

Nach Abschluss: **PC neu starten** → Windows Update erneut versuchen.

## Dry-Run Modus

Mit `[D]` im Clean-Untermenü aktivieren/deaktivieren.

Im Dry-Run Modus werden **keine Dateien gelöscht** — stattdessen wird angezeigt, was gelöscht werden würde:

```
  [DRY] Wuerde loeschen: Chrome Cache
  [DRY] Wuerde loeschen: User Temp
  [DRY] Wuerde Papierkorb leeren
  [DRY] Wuerde cleanmgr starten
```

Empfehlung: **Immer zuerst Dry-Run auf unbekannten Systemen!**

---

# English

## Overview

The clean module has three operating modes:

| Mode | Description | Browser logins |
|------|-------------|----------------|
| System Maintenance | Standard cleaning | ✅ Preserved |
| Privacy Mode | Maximum trace removal | ❌ Will be deleted |
| Windows Update Repair | WU troubleshooting | ✅ Not affected |

## System Maintenance (Menu item 1)

For regular cleaning — all browser logins are preserved.

### What gets cleaned?

**Browser Caches:**

| Browser | Cleaned path |
|---------|-------------|
| Chrome | `%LOCALAPPDATA%\Google\Chrome\User Data\*\Cache\*` |
| Chrome | `%LOCALAPPDATA%\Google\Chrome\User Data\*\Code Cache\*` |
| Firefox | `%LOCALAPPDATA%\Mozilla\Firefox\Profiles\*\cache2\entries\*` |
| Firefox | `%LOCALAPPDATA%\Mozilla\Firefox\Profiles\*\thumbnails\*` |
| Edge | `%LOCALAPPDATA%\Microsoft\Edge\User Data\*\Cache\*` |
| Edge | `%LOCALAPPDATA%\Microsoft\Edge\User Data\*\Code Cache\*` |
| Brave | `%LOCALAPPDATA%\BraveSoftware\Brave-Browser\User Data\*\Cache\*` |
| Opera | `%APPDATA%\Opera Software\Opera Stable\Cache\*` |
| Vivaldi | `%LOCALAPPDATA%\Vivaldi\User Data\*\Cache\*` |

**System:**

| Target | Path | Typical savings |
|--------|------|----------------|
| User Temp | `%TEMP%\*` | 100 MB – 5 GB |
| System Temp | `C:\Windows\Temp\*` | 50 MB – 2 GB |
| Prefetch | `C:\Windows\Prefetch\*` | 10 – 200 MB |
| Recycle Bin | All drives | Variable |

## Privacy Mode (Menu item 2)

For maximum trace removal — e.g. before handing over the PC.

> ⚠️ **WARNING:** Deletes all browser logins! After execution, all websites need to be logged in again.

### In addition to System Maintenance:

| Target | What gets deleted | Impact |
|--------|------------------|--------|
| Browser cookies | Session tokens from all browsers | All browser logins cleared |
| Browser history | Visited URLs with timestamps | History completely deleted |
| Recent Files | `%APPDATA%\Microsoft\Windows\Recent\*` | Recently opened files |
| Jump Lists | AutomaticDestinations, CustomDestinations | Taskbar jump menus |
| RunMRU | HKCU Registry | Run dialog history |
| TypedPaths | HKCU Registry | Explorer address bar |
| Office Recent | `%APPDATA%\Microsoft\Office\Recent\*` | Recently used Office docs |
| DNS Cache | `ipconfig /flushdns` | Resolved domain names |
| Clipboard | `[Clipboard]::Clear()` | Last copied data |
| Event Logs | Application, System, Security, Setup | Windows Event Viewer |
| Shadow Copies (opt.) | `vssadmin delete shadows /all` | ⚠️ Restore points |

## Windows Update Repair (Menu item 3)

For stuck or failing Windows Updates.

### What happens:

```
1. Stop services:   wuauserv, cryptSvc, bits, msiserver
2. Rename folders:  SoftwareDistribution → SoftwareDistribution_old_DATE
                    catroot2 → catroot2_old_DATE
3. Start services:  wuauserv, cryptSvc, bits, msiserver
```

After completion: **Restart PC** → try Windows Update again.

## Dry-Run Mode

Toggle with `[D]` in the clean submenu.

In Dry-Run mode **no files are deleted** — instead it shows what would be deleted:

```
  [DRY] Would delete: Chrome Cache
  [DRY] Would delete: User Temp
  [DRY] Would empty recycle bin
  [DRY] Would launch cleanmgr
```

Recommendation: **Always run Dry-Run first on unknown systems!**
