---
name: markdown-notizen
description: Formatierungs- und Stilregeln für Markdown-Notizen im Obsidian-Vault. Immer verwenden, wenn eine Notiz erstellt, bearbeitet, erweitert, übersetzt oder umformatiert wird. Deckt ab - Sprache (Englisch), Überschriften (Kapitel beginnen mit einem einzelnen #, Dokumentname nie als Überschrift wiederholen, keine Nummerierung), keine Trennstriche, keine Emojis, Wikilinks, Callouts, shell-session-Codeblöcke, Inhaltsverzeichnisse mit Anzeigenamen und Tool-Verlinkung.
---

# Markdown-Notizen

Gilt für jede Markdown-Notiz im Vault. Wende die Regeln bei jeder Änderung an, auch bei kleinen Edits an bestehenden Notizen. Bestehende Verstöße in den Abschnitten, die du ohnehin änderst, korrigierst du mit.

## Regeln

### Sprache

- Schreibe die gesamte Notiz auf **Englisch**.
- Nur Eigennamen (Personen, Orte, Produkte, Modulnamen) bleiben in ihrer Originalsprache.
- Ist unklar, ob ein Abschnitt Deutsch oder Englisch sein soll, frage den Nutzer, statt zu raten.

### Überschriften

- Beginne die ersten Kapitel immer mit einem einzelnen `#` (Ebene 1). Unterkapitel folgen mit `##`, `###` usw. und überspringen keine Ebene.
- Wiederhole den Dokumentnamen nie als Überschrift: Der Titel des ersten `#`-Kapitels darf nicht dem Dateinamen entsprechen (`Server Setup.md` beginnt nicht mit `# Server Setup`). Beginne stattdessen mit einem inhaltlichen Kapitel, z. B. `# Installation`.
- Nummeriere nicht: kein `## 1. Setup`, kein `### 2.3 Konfiguration`. Überschriften beschreiben Inhalt, nicht Position.
- Setze nach einer Überschrift keine Leerzeile. Text oder Callout folgt direkt.

### Trennstriche

- Baue keine horizontalen Linien (`---`, `***`, `___`) ein. Abschnitte trennen nur Überschriften.
- Ausnahme: Das Frontmatter am Dateianfang behält seine `---`.

### Icons

- Keine Emojis oder Icons in Überschriften, Listen, Tabellen und Tabellenköpfen (kein `## 🛠️ Tools`, kein `✅`, `⚠️`, `➡️`).

### Interne Links

- Verwende ausschließlich Wikilinks: `[[Notiz]]`, `[[Notiz|Anzeigetext]]`, `[[Notiz#Überschrift|Anzeigetext]]`, innerhalb derselben Notiz `[[#Überschrift]]`.
- Keine Markdown-Links auf interne Dateien (`[Text](Notiz.md)`). Diese Syntax ist externen URLs vorbehalten.
- Lege keinen Abschnitt „Related", „Verwandte Notizen" oder „Siehe auch" am Notizende an. Verlinke verwandte Notizen stattdessen direkt im Fließtext.

### Callouts

Schreibe Hinweise als Obsidian-Callout, nie als einfaches Zitat (`>`).

| Typ | Verwendung |
| --- | --- |
| `[!warning]` | Risiko, Fehlerquelle |
| `[!danger]` | destruktive Aktion |
| `[!tip]` | Tipp, Best Practice |
| `[!info]` | Zusatzinformation |
| `[!note]` | neutrale Anmerkung |
| `[!example]` | Beispiel |
| `[!quote]` | Zitat |

```markdown
> [!warning]
> Use `-sT` with proxychains, because only the TCP connect scan works.
```

### Commands

- Setze jeden Shell-Befehl in einen Fenced Block mit der Sprache `shell-session`. Nie `bash`, `sh` oder `powershell`.
- Ein Befehl pro Block. Eine zusammengehörige mehrzeilige Befehlsfolge gehört in einen gemeinsamen Block.
- Inline-Befehle, Flags und Pfade stehen in Backticks: `-sS`, `--script=banner`, `/etc/nut/nut.conf`.

```shell-session
sudo nmap -sS 10.10.0.1
```

### Inhaltsverzeichnisse

- Gib jedem Link auf eine Überschrift einen **Anzeigenamen nach der Pipe**: `[[Lateral Movement Windows#Windows Authentication|Windows Authentication]]`. Obsidians automatische Anzeige „Notiz > Überschrift" wird nicht verwendet.
- Der Anzeigename ist der Überschriftentitel. Tippfehler darfst du dort korrigieren, der Anker bleibt unverändert.
- Verlinke jede Überschrift pro Inhaltsverzeichnis nur **einmal**.
- Pro Link nur **ein** `#`: nie `[[Notiz#A#B]]`.
- Links ohne Überschrift (`[[Port Scanning]]`) brauchen keinen Alias.

## Vorgehen bei jeder Änderung

1. Wende die Regeln oben auf neuen und geänderten Text an.
2. Prüfe alle Inhaltsverzeichnisse der Notiz: Passen Einträge, Anker und Anzeigenamen noch zu den Überschriften?
3. Suche im Text nach Tools mit eigener Notiz (z. B. `nmap`, `proxychains`). Verlinke sie als Wikilink und trage sie in ein passendes Inhaltsverzeichnis oder einen Übersichtsabschnitt nach. Orientiere dich an der bestehenden Struktur des Vaults.
4. Frage den Nutzer, wenn unklar ist, ob oder wo ein Tool referenziert werden soll. Entscheide das nicht eigenmächtig.
5. Gehe vor dem Speichern die Kurzprüfung durch.

## Kurzprüfung

- Beginnen die ersten Kapitel mit einem einzelnen `#`, und ist der Dokumentname nicht als Überschrift wiederholt?
- Keine nummerierten Überschriften, keine Leerzeile nach Überschriften?
- Ganze Notiz auf Englisch (außer Eigennamen)?
- Keine Trennstriche im Text, keine Emojis?
- Alle internen Links als Wikilinks, kein Abschnitt „Related" am Ende?
- Alle Hinweise als `[!typ]`-Callout?
- Alle Befehle in `shell-session`-Blöcken?
- Inhaltsverzeichnisse aktualisiert, Überschriftenlinks mit Anzeigenamen, jede Überschrift nur einmal verlinkt?
- Tools mit eigener Notiz verlinkt und nachgetragen (bei Unsicherheit gefragt)?
