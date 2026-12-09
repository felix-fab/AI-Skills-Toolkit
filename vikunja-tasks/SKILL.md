---
name: vikunja-tasks
description: Regeln für Vikunja-Tasks über den Vikunja-MCP-Server. Immer verwenden, wenn der Nutzer eine Aufgabe, ein To-do oder einen Termin in Vikunja anlegen, ändern, suchen, verschieben, planen oder löschen will.
---

# Vikunja-Tasks

Lege Tasks an, die sofort wiedererkennbar (Titel), zeitlich klar (Fälligkeit) und ohne Rückfrage abarbeitbar (Beschreibung) sind. Nutze dafür die Tools des Vikunja-MCP-Servers (z. B. `tasks_create`, `tasks_update`, `tasks_list`, `projects_list`, `labels_list`, `users_search`). Parameternamen und Pflichtfelder können abweichen: Richte dich nach den Tool-Schemas der laufenden Session, nicht nach diesem Text.

## Anlegen

Gehe in dieser Reihenfolge vor und frage höchstens **einmal gebündelt** nach, was du nicht ableiten kannst.

1. **Projekt ermitteln.** Rufe `projects_list` mit `fields: ["id", "title"]` auf.
   - Eindeutig aus dem Kontext erkennbar: wähle es und nenne es kurz.
   - Mehrere plausibel oder unklar: frage nach und biete die vorhandenen Projekte zur Auswahl an. Wähle nie stillschweigend eines davon.
2. **Titel formulieren.** Format: `[Studium Modul oder Projekt] <Kurzbeschreibung>`.
   - Die Klammer nennt das betroffene Modul oder Projekt (z. B. `[Mathe]`, `[Home Server]`, `[Netzwerk]`).
   - Danach folgt eine kurze, handlungsorientierte Beschreibung (Verb + Objekt).
   - Passt das Muster nicht, verwende einen aussagekräftigen Titel und sage kurz, warum.
3. **Fälligkeit setzen.** Setze immer ein `due_date` (ISO-8601).
   - Ableitbar aus dem Kontext: übernimm es. Sonst frage danach.
   - Ohne Uhrzeit: verwende 23:59 und erwähne das in der Bestätigung.
4. **Reminder 4 Tage vorher setzen.** Verwende das Feld `reminders` mit `relative_to: "due_date"` und `relative_period: -345600` (4 Tage in Sekunden, negativ = vor dem Bezugspunkt). Der relative Reminder wandert bei einer verschobenen Fälligkeit mit.
   - Erlaubt das Schema nur einen absoluten Zeitstempel: setze Fälligkeit minus 4 Tage.
   - Unterstützt der Task keine Reminder: weise darauf hin und vermerke die Erinnerung als ersten Punkt der Beschreibung.
5. **Beschreibung füllen.** Setze `format: "markdown"` und gliedere sinnvoll in Ziel, Schritte, Kontext (betroffenes System, Abhängigkeiten) und Definition of Done.
   - Verwende nur Fakten aus dem Gespräch. Erfinde keine Details.
   - Fehlt Kontext: frage gezielt nach oder lasse den Abschnitt weg.
6. **Anlegen und bestätigen.** Rufe `tasks_create` mit `project` (numerische ID), `title`, `description`, `due_date` und `reminders` auf. Bestätige knapp: Titel, Projekt, Fälligkeit, Erinnerung („4 Tage vorher").

## Bestehende Tasks

- **Suchen:** `tasks_list` mit `format: "markdown"` und bei Bedarf einem Filter (Syntax über `filter_syntax`).
- **Ändern:** `tasks_update` (nur angegebene Felder werden geändert). Ändert sich die Fälligkeit, prüfe, ob der Reminder noch stimmt. Ein relativer Reminder passt sich selbst an, ein absoluter nicht.
- **Löschen:** `tasks_delete`. Der Task landet im Papierkorb. Lösche nur auf ausdrücklichen Wunsch des Nutzers.

## Kurzprüfung vor `tasks_create`

- Titel im Format `[Studium Modul oder Projekt] <Kurzbeschreibung>`?
- `due_date` gesetzt?
- Reminder 4 Tage vor Fälligkeit konfiguriert?
- Beschreibung mit Kontext und Schritten gefüllt, ohne erfundene Details?
- Projekt eindeutig gewählt oder bestätigt?
