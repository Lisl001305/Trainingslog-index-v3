# Trainingstagebuch (Web-App)

Installierbare Web-App (PWA) für Trainingsplanung, Logging und Fortschritt. Reines HTML/JS ohne Build und ohne Abhängigkeiten. Alle Daten bleiben im Browser (`localStorage`, Schlüssel `tt3`).

Die Pläne werden mit dem separaten **Trainingsplan-Generator** (`trainingsplan-generator.html`) erstellt. Er gehört nicht zur Web-App, wird nicht veröffentlicht und lokal im Browser geöffnet.

## Dateien

| Datei | Zweck |
| --- | --- |
| `index.html` | Tracker (Start der App) |
| `manifest.webmanifest`, `icons/` | App-Name, Icons, Farben für die Installation |
| `sw.js` | Service Worker: Offline-Nutzung, lädt bei Verbindung immer die neueste Version |
| `.nojekyll` | GitHub Pages liefert die Dateien unverändert aus |

## Auf GitHub Pages veröffentlichen

1. Neues Repository anlegen und alle Dateien dieses Ordners (inkl. `icons/` und `.nojekyll`) in den Hauptordner hochladen.
2. **Settings → Pages → Build and deployment**: Source *Deploy from a branch*, Branch `main`, Ordner `/ (root)`.
3. Nach kurzer Zeit ist die App unter `https://<benutzername>.github.io/<repository>/` erreichbar (HTTPS ist automatisch aktiv).

## Als App installieren

- **Android (Chrome):** Menü → *App installieren* bzw. *Zum Startbildschirm hinzufügen*.
- **iPhone/iPad (Safari):** Teilen → *Zum Home-Bildschirm*.
- **PC (Chrome/Edge):** Installations-Symbol in der Adressleiste.

Die App fragt „dauerhaften Speicher“ an, damit der Browser die Trainingsdaten nicht von sich aus löscht. Trotzdem regelmäßig **Fortschritt → Backup exportieren** nutzen.

## Updates

Neue Dateien ins Repository hochladen. Beim nächsten Start mit Internetverbindung lädt die App die neue Version (App einmal schließen und neu öffnen).

## Ablauf

1. Lokal im Generator einen Plan erstellen und `trainingsplan.json` exportieren.
2. Im Tracker unter **Fortschritt → Trainingsplan importieren** die Datei wählen. Die History kann behalten werden.
3. Unter **Training** Startdatum und Trainingstage pro Woche planen und Einheiten loggen.

## Datenschutz

Daten liegen nur lokal im Browser und sind geräte- und browsergebunden. Ein Upload auf GitHub überträgt keine Trainingsdaten.
