# Schichtplaner

Handy-Web-App zum Planen von Arbeitszeiten für mehrere Arbeitgeber.

- Arbeitgeber mit eigener Farbe und optionalem Stundenlohn
- Feste Wochenzeiten (z. B. Mo + Mi 8–13 Uhr), die jede Woche automatisch im Kalender stehen – einzelne Tage lassen sich herausnehmen oder ändern
- Einzeltermine mit Notiz (z. B. Kundin, Adresse) und Schnellwahl der zuletzt genutzten Uhrzeiten
- Kalender als Tages-, Wochen- oder Monatsansicht (umschaltbar, wird gemerkt)
- Zurück-Taste geht Schritt für Schritt zurück (Dialoge, Tagesansicht, Seiten)
- Stunden- und Verdienstübersicht pro Tag, Woche oder Monat, Filter alle / erledigt / geplant, Einzelaufstellung der Einträge
- Pausen pro Schicht bzw. fester Wochenzeit (frei wählbar in Minuten, wird von der Arbeitszeit abgezogen)
- Private Termine (z. B. Zahnarzt), die nicht als Arbeitszeit zählen
- Mehrere Tage im Kalender markieren und deren Termine auf einmal löschen (mit Rückgängig)
- Termine auf andere Tage kopieren (z. B. „jede Woche, 3 Wochen lang“)
- Minijob-Grenze mit Fortschrittsbalken (Grenze in der App änderbar)
- Sollstunden pro Arbeitgeber: Soll pro Woche oder Monat, Startdatum; bei Bezahlung nach Stunden nur Soll/Ist-Vergleich, beim Festgehalt und Minijob echtes Stundenkonto mit Plus-/Minusstunden
- Urlaub und Krankheit mit Stunden-Gutschrift (auch über mehrere Tage), Überstundenabbau (frei ohne Gutschrift)
- Stundenkonto: Auszahlung von Überstunden (zählt zum Verdienst/zur Minijob-Grenze) und Korrekturen
- Brutto → Netto: Brutto-Stundenlohn mit Steuerklasse, Kindern, Kirchensteuer, KV-Zusatzbeitrag (Schätzung inkl. Midijob-Übergangsbereich) oder genau nach dem Verhältnis einer Lohnabrechnung; Minijob brutto = netto
- Kundenverwaltung: Name, Arbeitgeber, Adresse (Navigation), Telefon, übliche Dauer, bevorzugte Termine, Notizen; neue Namen beim Eintragen werden automatisch gespeichert
- Private Kategorien mit eigener Farbe (z. B. „Pferde“), zählen nicht als Arbeitszeit
- Kilometer und Fahrzeit automatisch aus den Adressen (OpenStreetMap: Photon/OSRM), Kilometergeld nur zwischen Terminen oder für alle Fahrten
- Fahrzeiten und Kilometer pro Termin (halbautomatisch vorgeschlagen), pro Arbeitgeber einstellbar ob bezahlt; Kilometergeld
- „Frei?“-Prüfung: Passt ein Termin (ja / knapp / Überschneidung, inkl. Fahrzeit und Minijob-Grenze)? Freie Zeitfenster des Tages und der Woche
- Abstände zwischen Terminen mit Warnung bei zu wenig Zeit oder Überschneidung
- Mitnehmliste pro Arbeitgeber/Kategorie als tägliche Checkliste
- Geburtstage (jährlich, optional mit Alter)
- Import von .ics-Kalendern, z. B. Abfuhrkalender (Müll-Symbole im Kalender)
- Gesetzliche Feiertage aller Bundesländer – feste Wochenzeiten an Feiertagen werden gutgeschrieben
- Eintragen in Google Kalender (einzeln oder als Serie) und Export als Kalenderdatei (.ics) mit Erinnerung
- Datensicherung als Datei und Wiederherstellung

Alle Daten bleiben auf dem Gerät (Browser-Speicher). Es gibt kein Konto und keinen Server.

## Auf dem Handy installieren (Android)

1. Die App-Adresse (GitHub Pages) in **Chrome** öffnen.
2. Menü **⋮** → **App installieren** (oder „Zum Startbildschirm hinzufügen“).
3. Danach startet die App über ihr Symbol im Vollbild und funktioniert auch offline.

## Technik

Reines HTML/CSS/JavaScript ohne Build-Schritt:

- `index.html` – Aufbau der Seite
- `style.css` – Gestaltung (hell/dunkel)
- `app.js` – Logik und Datenspeicherung (`localStorage`)
- `sw.js` – Offline-Cache (bei Änderungen die `CACHE`-Version erhöhen)
- `manifest.webmanifest`, `icons/` – Installation als App

Lokal testen: `python3 -m http.server` im Projektordner, dann `http://localhost:8000` öffnen.
