# Installation

**🇩🇪 [Deutsch](#deutsch) · 🇬🇧 [English](#english)**

---

# Deutsch

## Systemanforderungen

| Anforderung | Minimum | Empfohlen |
|-------------|---------|-----------|
| Betriebssystem | Windows 10 (21H2) | Windows 11 (23H2+) |
| PowerShell | 5.1 (vorinstalliert) | 5.1 |
| Rechte | Standard (Install) | Administrator (Clean) |
| WinGet | Optional | v1.6+ für Install-Funktion |
| Speicher | 5 MB | 10 MB |
| Internet | Optional | Für Update-Check & WinGet |

## Option A — Release herunterladen (empfohlen)

1. Öffne die [Releases-Seite](../../releases/latest)
2. Lade `Androidy-Tools-v0.1.zip` herunter
3. **Rechtsklick auf die ZIP** → "Eigenschaften" → "Zulassen" (wichtig bei Downloads!)
4. ZIP entpacken in einen Ordner deiner Wahl
5. Rechtsklick auf `Androidy-Tools.bat` → **Als Administrator ausführen**

> ⚠️ **Windows-Sicherheitswarnung:** Windows zeigt beim ersten Start eine Warnung ("Unbekannter Herausgeber"). Das liegt daran, dass das Skript nicht code-signiert ist. Klicke auf "Weitere Informationen" → "Trotzdem ausführen".

## Option B — Git Clone

```powershell
git clone https://github.com/smarthomelily/Androidy-Tools.git
cd Androidy-Tools
.\Androidy-Tools.bat
```

## Option C — Direkte PowerShell-Ausführung

```powershell
# Als Administrator in PowerShell ausführen:
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\Androidy-Tools-v0.1.ps1
```

## Desktop-Verknüpfung erstellen

1. Rechtsklick auf `Androidy-Tools.bat`
2. "Senden an" → "Desktop (Verknüpfung erstellen)"
3. Rechtsklick auf die neue Verknüpfung → "Eigenschaften"
4. "Erweitert..." → ✅ "Als Administrator ausführen"
5. Optional: Icon ändern → `Androidy-Tools.ico` auswählen

## WinGet installieren (für Install-Funktion)

Falls WinGet nicht vorhanden:

1. Microsoft Store öffnen
2. Nach "App Installer" suchen
3. Installieren / Aktualisieren

Oder direkt: https://aka.ms/getwinget

## Deinstallation

Androidy Tools hinterlässt keine Registry-Einträge oder Systemdateien.  
Einfach den Ordner löschen — fertig.

---

# English

## System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| Operating System | Windows 10 (21H2) | Windows 11 (23H2+) |
| PowerShell | 5.1 (pre-installed) | 5.1 |
| Privileges | Standard (Install) | Administrator (Clean) |
| WinGet | Optional | v1.6+ for install feature |
| Storage | 5 MB | 10 MB |
| Internet | Optional | For update check & WinGet |

## Option A — Download Release (recommended)

1. Open the [Releases page](../../releases/latest)
2. Download `Androidy-Tools-v0.1.zip`
3. **Right-click the ZIP** → "Properties" → "Unblock" (important for downloads!)
4. Extract ZIP to a folder of your choice
5. Right-click `Androidy-Tools.bat` → **Run as Administrator**

> ⚠️ **Windows Security Warning:** Windows shows a warning on first launch ("Unknown publisher"). This is because the script is not code-signed. Click "More info" → "Run anyway".

## Option B — Git Clone

```powershell
git clone https://github.com/smarthomelily/Androidy-Tools.git
cd Androidy-Tools
.\Androidy-Tools.bat
```

## Option C — Direct PowerShell

```powershell
# Run as Administrator in PowerShell:
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\Androidy-Tools-v0.1.ps1
```

## Create Desktop Shortcut

1. Right-click `Androidy-Tools.bat`
2. "Send to" → "Desktop (create shortcut)"
3. Right-click new shortcut → "Properties"
4. "Advanced..." → ✅ "Run as administrator"
5. Optional: Change icon → select `Androidy-Tools.ico`

## Install WinGet (for install feature)

If WinGet is not available:

1. Open Microsoft Store
2. Search for "App Installer"
3. Install / Update

Or directly: https://aka.ms/getwinget

## Uninstall

Androidy Tools leaves no registry entries or system files.  
Simply delete the folder — done.
