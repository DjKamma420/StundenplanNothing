<p align="center">
  <img src="icon-192.png" width="96" height="96" alt="Stundenplan Nothing PWA App Icon">
  <img src="https://raw.githubusercontent.com/DjKamma420/DjKamma420/main/mascot/planner.png" alt="Maskottchen mit Kalender" width="84">
</p>

<h1 align="center">Stundenplan Nothing PWA</h1>

<p align="center">
  Eine lokale, installierbare Stundenplan-PWA für Schüler — mit Hausaufgaben, Klausuren, Noten, Kalender und Offline-Modus.
</p>

<p align="center">
  <strong><a href="https://djkamma420.github.io/StundenplanNothing/">PWA öffnen</a></strong>
  ·
  <a href="PRIVACY.md">Datenschutz</a>
  ·
  <a href="SECURITY.md">Sicherheit</a>
  ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

## Was die PWA macht

Stundenplan Nothing PWA ersetzt keinen Schulserver. Sie ist eine persönliche Übersicht auf deinem eigenen Gerät.

- Tagesansicht mit echten Uhrzeiten und aktueller Stunde
- Wochenansicht für Montag bis Freitag
- A-/B-Wochen
- Hausaufgaben, Klausuren, Notizen und Ereignisse
- Bildanhänge bei allen Eintragsarten: mehrere Fotos, Zwischenablage, vergrößerbare Vorschau; lokal gespeichert und in Sicherungen enthalten
- Ausfall und Vertretung für einzelne Stunden
- Notenübersicht und Zeugnis-Schätzung
- Fehlzeiten und Archiv
- Merkblätter mit Bildern
- Ferien und Feiertage
- Kalender-Export als `.ics`
- Oberfläche auf Deutsch oder Englisch
- mehrere Profile
- Stundenplan gezielt an Mitschüler weitergeben
- Sicherungen als JSON-Datei
- installierbar als PWA und nach dem ersten Laden weitgehend offline nutzbar

## Grundprinzip

**Kein Konto. Keine Datenbank. Kein Tracking. Keine Cloud-Synchronisierung.**

Die persönlichen Daten liegen im `localStorage` des Browsers auf dem jeweiligen Gerät. Die PWA selbst wird über GitHub Pages ausgeliefert. Für das optionale Laden deutscher Ferien wird `openholidaysapi.org` angesprochen.

Das bedeutet auch: Wenn Browser- oder Websitedaten gelöscht werden, können die lokalen Daten verloren gehen. Deshalb regelmäßig eine Sicherung erstellen.

Mehr dazu: [PRIVACY.md](PRIVACY.md)

---

## Schnellstart

### 1. PWA öffnen

**https://djkamma420.github.io/StundenplanNothing/**

### 2. Installieren

| Gerät | Installation |
|---|---|
| Android / Chrome | Menü → **App installieren** |
| iPhone / Safari | Teilen → **Zum Home-Bildschirm** |
| Desktop | Installationssymbol in der Adressleiste, sofern vom Browser angeboten |

Die PWA funktioniert auch direkt im Browser. Installiert ist sie für den täglichen Einsatz sinnvoller.

### 3. Stundenplan einrichten

1. Einstellungen öffnen. Ganz oben steht die Sprache — *Sprache · Language*.
2. Stundenraster festlegen.
3. Falls nötig A-/B-Woche aktivieren.
4. Stunden von Hand eintragen oder einen kopierten Plan importieren.
5. Optional Fachnamen, Lehrkräfte und Bundesland ergänzen.
6. Erste Sicherung erstellen.

Eine Woche reicht; bei A-/B-Wochen werden zwei Wochen gepflegt.

---

## Sprache · Language

Die Oberfläche gibt es auf **Deutsch und Englisch**. Die Wahl steht ganz oben
unter **⚙**, zweisprachig beschriftet, und wirkt sofort.

- **Automatisch** folgt der Sprache des Geräts. Damit beginnt ein neu
  angelegtes Profil.
- **Deutsch** und **English** legen sie fest, unabhängig vom Gerät.

Die Einstellung gehört zum Profil — Geschwister an einem Gerät können die App
also jeweils in ihrer Sprache lesen. Übersetzt sind die Oberfläche und die
komplette Anleitung; eigene Einträge, Fächer und Lehrernamen bleiben
unverändert. Gespeichert wird intern weiterhin Deutsch, damit eine Sicherung
auf jedem Gerät lesbar bleibt.

> **English:** the app is fully available in English. Open **⚙** and pick
> *English* in the first row — everything, including the built-in guide,
> switches over immediately. Your own entries are never translated, and
> backups stay compatible with the German version.

---

## Stundenplan importieren

Beim Import aus einem Schulportal erwartet die PWA pro Stunde ungefähr dieses Format:

```text
1
CH, B005 (MUEL)
2
CH, B005 (MUEL)
3
MA, B006 (SCHM)
```

Dabei steht zuerst das Fach, danach Raum und optional die Lehrkraft.

Der Import ist absichtlich überprüfbar: Die erkannten Daten werden vor dem Speichern in einer Tabelle angezeigt.

---

## Einen Plan an Mitschüler weitergeben

Unter **Einstellungen → Sicherung und Speicher → Nur den Plan teilen** wird eine eigene JSON-Datei erzeugt.

Diese Plan-Datei enthält nur die für den Stundenplan benötigten Informationen, insbesondere:

- Stundenraster
- Fächer
- Räume
- Lehrkräfte
- Fach- und Lehrkraftnamen

Persönliche Einträge wie Noten, Fehlzeiten, Hausaufgaben oder Bildanhänge werden dabei nicht mitgegeben.

Kann der Browser Dateien direkt teilen, öffnet die PWA das Teilen-Menü. Andernfalls wird die Plan-Datei heruntergeladen. Der Empfänger liest sie über **Datei einlesen** ein; bestehende persönliche Einträge bleiben dabei erhalten.

---

## Sicherungen

Da die Daten nicht auf einem Server liegen, ist die Sicherung Teil des Nutzungskonzepts.

Unter **Einstellungen → Sicherung und Speicher** stehen je nach Gerät unter anderem zur Verfügung:

- aktuelles Profil sichern
- alle Profile sichern
- Sicherungsdatei wieder einlesen
- Sicherungs-Erinnerung
- auf unterstützten Desktop-Browsern ein fester Sicherungsordner

Eine vollständige Sicherung kann persönliche Daten enthalten. Sie sollte entsprechend behandelt werden.

---

## Kalender

Die PWA kann zwei Arten von Kalenderdaten exportieren:

- persönliche Termine, Hausaufgaben und Klausuren
- den wiederkehrenden Unterrichtsplan

Der Unterrichts-Export berücksichtigt A-/B-Wochen sowie bekannte Ferien und freie Tage.

Die `.ics`-Dateien können beispielsweise in Apple Kalender, Google Kalender oder Outlook importiert werden.

---

## Unterstützte Umgebung

Stundenplan Nothing PWA ist als moderne Web-App gebaut und auf aktuelle Browser ausgelegt.

Typische Zielgeräte:

- Android mit Chrome
- iPhone/iPad mit Safari
- Windows, macOS und Linux mit modernen Browsern

Einige Browserfunktionen sind systembedingt nicht überall identisch. Dazu gehören insbesondere Datei-Share, Dateisystemzugriff, Installation und Benachrichtigungen. Für nicht verfügbare Funktionen verwendet die PWA nach Möglichkeit einen Fallback.

---

## Technischer Aufbau

Das Projekt ist bewusst klein gehalten:

```text
index.html              Oberfläche und Styles
app.js                  Anwendungslogik
sw.js                   Service Worker und App-Version
manifest.webmanifest    PWA-Metadaten
icon-192.png
icon-512.png

.github/workflows/      Prüfung und GitHub-Pages-Deployment
werkzeug/               Prüf- und Deployment-Werkzeuge
```

Es gibt im Browserbetrieb:

- kein Framework
- keinen App-Server
- keine Datenbank
- keine Runtime-Paketabhängigkeiten

Die PWA wird statisch ausgeliefert. Persönliche Daten werden im Browser gespeichert.

## Entwicklung

Änderungen an `index.html` oder `app.js` benötigen eine neue Versionsnummer in `sw.js`, damit installierte PWAs zuverlässig aktualisiert werden.

Der deutsche Satz ist zugleich sein eigener Übersetzungsschlüssel. Wer einen
Text ändert oder hinzufügt, trägt die englische Fassung in `EN` in `app.js`
nach; `werkzeug/pruefen.mjs` besteht darauf.

Die GitHub Actions prüfen Änderungen vor der Veröffentlichung. Deployment nach GitHub Pages erfolgt automatisiert über den `main`-Branch.

Weitere Hinweise:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [DEPLOYMENT.md](DEPLOYMENT.md)
- [SECURITY.md](SECURITY.md)
- [CHANGELOG.md](CHANGELOG.md)

---

## Datenschutz

Die PWA sammelt keine Nutzungsstatistiken und betreibt kein eigenes Backend für persönliche Stundenplandaten.

Wichtige Details, einschließlich lokaler Speicherung, Ferien-API und Bildanhängen, stehen in [PRIVACY.md](PRIVACY.md).

## Lizenz

Veröffentlicht unter der [MIT License](LICENSE).
