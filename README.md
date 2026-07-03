# 🏋️ Gym Tracker

Gym Tracker für Jannik – Trainingspläne erstellen, Workouts tracken, Fortschritt sehen.
Läuft komplett im Browser, ohne Anmeldung. **Alle Daten bleiben lokal auf dem Gerät** (localStorage) – jeder, der die Seite öffnet, hat seine eigenen Daten.

## Features

- **Pläne erstellen** – beliebig viele Pläne mit Übungen, Sätzen und Wiederholungs-Zielen (oder den fertigen 3er-Split laden: Push / Pull / Beine)
- **Workout-Modus** – Sätze abhaken, Gewicht & Wiederholungen eintragen, Werte vom letzten Mal werden automatisch vorausgefüllt
- **Pausen-Timer** – startet automatisch nach jedem abgehakten Satz (Dauer einstellbar)
- **Verlauf** – alle Workouts mit Dauer, Sätzen und Trainingsvolumen
- **Fortschritt** – Diagramm pro Übung: bester Satz über die Zeit
- **Backup** – Daten als JSON exportieren/importieren
- **PWA** – funktioniert offline und lässt sich am Handy „zum Startbildschirm hinzufügen“ wie eine App

## Online stellen (einmalig, ~1 Minute)

1. Diesen Branch nach `main` mergen
2. Auf GitHub: **Settings → Pages → Source: „GitHub Actions“** auswählen
3. Fertig – die App wird automatisch deployed unter:

   **https://timfinkler.github.io/gym-tracker/**

Diese URL einfach an Jannik schicken. Am besten öffnet er sie am Handy und wählt im Browser-Menü **„Zum Startbildschirm hinzufügen“** – dann hat er sie wie eine App.

> Jede Änderung an `main` wird danach automatisch neu deployed.

## Technik

Bewusst ohne Framework und ohne Build-Schritt: eine `index.html` (Vanilla JS), ein Service Worker für Offline-Betrieb, ein Web-App-Manifest. Zum lokalen Testen reicht `python3 -m http.server` im Repo-Ordner.
