<div align="center">
  <img src="docs/brand/exadious.png" width="136" alt="Exadious">
  <h1>Exadious Tanoth Companion</h1>
  <hr width="85%">
  <p>Verwalte deine Tanoth-Sitzung über ein lokales Dashboard.</p>
  <p>
    <img alt="Runtime Node.js" src="https://img.shields.io/badge/Runtime-Node.js-E8212B?style=for-the-badge&amp;labelColor=1B191A">
    <img alt="Browser Chromium" src="https://img.shields.io/badge/Browser-Chromium-242122?style=for-the-badge&amp;labelColor=B81721">
  </p>
  <p><a href="CHANGELOG.md">Änderungen</a></p>
  <p><a href="README.md">English</a> · <strong>Deutsch</strong> · <a href="README.fr.md">Français</a> · <a href="README.ru.md">Русский</a></p>
</div>

## Über das Projekt

Tanoth-Spieler können ihren Charakter prüfen und Aktivitäten zur Automatisierung auswählen. Solange die Sitzung gültig bleibt, kannst du Tagesergebnisse einsehen und Abenteuerprioritäten ohne erneute Anmeldung anpassen.

## Funktionen

<p align="left">
  <img width="367" src="docs/features/de/user.svg" alt="Gespeicherte Sitzung — Nutze deine lokale Chromium-Anmeldung erneut.">&nbsp;&nbsp; <img width="367" src="docs/features/de/screen.svg" alt="Dashboard — Starte und stoppe den Bot im Browser."></p>

<p align="left">
  <img width="367" src="docs/features/de/list.svg" alt="Charakterübersicht — Prüfe Ausrüstung, Inventar, Begleiter und Reittier.">&nbsp;&nbsp; <img width="367" src="docs/features/de/chart.svg" alt="Tagesberichte — Verfolge Aktivitäten und Statistiken."></p>

<p align="left">
  <img width="367" src="docs/features/de/play.svg" alt="Automatisierung — Konfiguriere Abenteuer, PvP und Dungeons.">&nbsp;&nbsp; <img width="367" src="docs/features/de/globe.svg" alt="Vier Sprachen — Wähle Englisch, Deutsch, Französisch oder Spanisch."></p>

> Inoffizielles Community-Projekt ohne Verbindung zu Gameforge oder Tanoth. Prüfe vor der Nutzung die Spielregeln und Nutzungsbedingungen. Nutzung auf eigene Gefahr.

## Installation und erste Anmeldung

Du brauchst Windows 10 oder 11, [Node.js](https://nodejs.org/) ab Version 18 mit npm, Git für den folgenden Download, ein Tanoth-Konto und Internetzugang.

~~~powershell
git clone https://github.com/Exadious/exadious-tanoth-companion.git
cd exadious-tanoth-companion
npm install
npx playwright install chromium
npm run login
~~~

Melde dich in Chromium an und wähle Server und Charakter. Warte, bis das Spiel vollständig geladen ist. Drücke erst dann im Terminal `Enter`. Die Sitzung liegt lokal in `.browser-profile/`. Die Konfiguration enthält keine Anmeldedaten.

~~~powershell
npm start
~~~

Öffne <http://127.0.0.1:3210>. Steuere den Bot im Dashboard und lass das Terminal geöffnet. `Ctrl+C` beendet den Server. `npm run check` prüft die JavaScript-Syntax.

## Konfiguration

Beim ersten Start entsteht `config.json` aus [der Vorlage](config.example.json). Viele Einstellungen lassen sich direkt im Dashboard ändern.

| Eintrag | Beschreibung |
| --- | --- |
| `serverUrl` | Tanoth-Serveradresse |
| `dashboardHost` | Lokale Dashboard-Adresse |
| `dashboardPort` | Port, standardmäßig 3210 |
| `autoStart` | Bot mit dem Server starten |
| `uiLocale` | Sprache von Dashboard und Spiel |

Neben Start und Stopp kannst du `en-EN` (Standard), `de-DE`, `fr-FR` oder `es-ES` wählen.

## Aktivitäten und Berichte

Wähle Gold oder Erfahrung als Abenteuerziel, Schwierigkeit und Reserven für Gold und Blutsteine. Konfiguriere schwächere PvP-Gegner, kostenlose Karten- und Dungeonkämpfe und optional begrenzten Blutsteineinsatz. Arbeit lässt sich bis Mitternacht planen. Nach Neustarts wartet der Bot auf laufende Aufgaben.

Verbessere Attribute oder kaufe Gegenstände für den Beschwörungskreis. Lege Ausrüstungsprioritäten je Charakter und Begleiter sowie Verkaufsfilter für Seltenheit, Wert und geschützte Attribute fest. Für Gildenspenden gilt eine Goldreserve, für Gildenausbauten mit Gold gelten Prioritäten und Tageslimits.

Die aufklappbaren Bereiche zeigen Ressourcen, Rang, Ruhm, Tränke, Gildenmitglieder, Boni, Ausbaustufen, Restzeit und letzte Ergebnisse. Tagesstatistiken überstehen Neustarts. Discord kann Tagesberichte, Ergebnisse, Inventar- und Gildenereignisse, Verbindungswechsel und Fehler melden. Lege Warnschwellen und Ruhezeiten fest.

## Datenschutz und Fehlerbehebung

Veröffentliche keine lokalen Dateien aus dieser Liste.

~~~text
.browser-profile/
config.json
.env*
.player-cache.json
.daily-stats.json
.reports.json
*.log
node_modules/
~~~

Prüfe bei Verbindungsproblemen den laufenden Server und den konfigurierten Port. Fehlt Chromium, wiederhole `npx playwright install chromium`. Bei abgelaufener Sitzung oder fehlenden Spielerdaten stoppe mit `Ctrl+C`, wiederhole `npm run login` und starte erneut mit `npm start`.

## Lizenz

Es wurde keine Lizenz erteilt. Alle Rechte verbleiben beim Rechteinhaber.

## Mitwirkende

Exadious

<div align="center">

EXADIOUS

BUILDING TOOLS. CREATING EXPERIENCES.

Made with passion by Exadious.

</div>
