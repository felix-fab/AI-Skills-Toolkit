---
name: markdown-notizen
description: Regeln für Markdown-Notizen in diesem Vault. Verwenden beim Erstellen, bearbeiten oder umformatieren von Notizen - kein H1-Titel mit Dateinamen, keine nummerierten Überschriften, keine Icons, interne Links als Wikilinks, Callouts für Hinweise, Commands in shell-session Blöcken.
metadata:
  opencode/autoinvoke: true
---

# Markdown-Notizen

Regeln für alle Markdown-Notizen in diesem Vault.

## Sprache

- **Jede Notiz muss auf Englisch geschrieben sein.**
- Nur **Eigennamen** (z. B. Personennamen, Ortsnamen, Produkt- oder Modulnamen) dürfen auf Deutsch bleiben.
- Enthält eine Notiz mehrere Abschnitte, bei denen nicht eindeutig ist, ob sie Deutsch oder Englisch sein sollen, den Nutzer fragen, ob der Abschnitt auf Deutsch oder Englisch verfasst werden soll.

## Überschriften

- **Kein H1-Titel mit dem Dateinamen.** Die Notiz beginnt direkt mit dem Inhalt oder mit `##`.
- Keine Überschrift, die nur den Dateinamen wiederholt (`Server Setup.md` beginnt **nicht** mit `# Server Setup`).
- **Keine Nummerierung** von Überschriften: kein `## 1. Setup`, kein `### 2.3 Konfiguration`.
- Überschriften beschreiben den Inhalt, nicht ihre Position.

## Icons

- **Keine Icons oder Emojis** in Überschriften, Listen, Tabellen oder Tabellenüberschriften.
- Kein `## 🛠️ Tools`, keine `✅` / `⚠️` / `➡️` in Aufzählungen.

## Interne Links

- Immer Wikilinks: `[[Notiz]]`, `[[Notiz|Anzeigetext]]`, `[[Notiz#Überschrift]]`.
- Link auf eine Überschrift derselben Notiz: `[[#Überschrift]]`.
- Keine Markdown-Links auf interne Dateien (`[Text](Notiz.md)`) – die sind externen URLs vorbehalten.
- **Kein Abschnitt „Verwandte Notizen"** (oder ähnlich benannte Abschnitte wie „Siehe auch") am Ende der Notiz. Interne Links zu verwandten Notizen werden stattdessen direkt im Fließtext gesetzt.

## Callouts

Hinweise werden als Obsidian-Callouts geschrieben, nie als einfaches Zitat `>`.

Verfügbare Typen:

- `[!warning]` – Risiko, Fehlerquelle, Warnung
- `[!tip]` – Tipp oder Best Practice
- `[!info]` – Zusatzinformation
- `[!note]` – neutrale Anmerkung
- `[!example]` – Beispiel
- `[!danger]` – Gefahr, destruktive Aktion
- `[!quote]` – Zitat

```markdown
> [!warning]
> Mit Proxychains `-sT` verwenden, weil nur der TCP-Connect-Scan funktioniert.
```

## Commands

- Jeder Befehl in einem Fenced Block mit der Sprache `shell-session`.
- Kein `bash`, kein `sh`, kein `powershell` für Shell-Befehle.
- Ein Befehl pro Block, mehrzeilige Befehlsfolgen in einem Block.

Beispiel (Fence mit `shell-session` öffnen, Befehl, Fence schließen):

```shell-session
sudo nmap -sS 10.10.0.1
```

- Inline-Befehle, Flags und Pfade in Backticks: `-sS`, `--script=banner`, `/etc/nut/nut.conf`.

## Inhaltsverzeichnis & Tool-Referenzen

- **Bei jeder Änderung** einer Notiz die Inhaltsverzeichnisse (Table of Contents) auf die Änderungen überprüfen.
- **Tool-Referenzen automatisch nachtragen:** Prüfen, ob in den Texten Tools verwendet werden, auf die man referenzieren kann und die eine eigene Notiz besitzen (z. B. `nmap`, `proxychains`). Wenn ja, diese Tools automatisch verlinken (als Wikilink `[[Notiz]]` oder `[[Notiz|Anzeigetext]]`) und in einem passenden Inhaltsverzeichnis/Übersichtsabschnitt nachtragen.
- Dabei die bestehende Struktur des Vaults berücksichtigen (welche Notizen zu Tools existieren, wo Inhaltsverzeichnisse geführt werden).
- **Bei Unsicherheiten fragen:** Wenn nicht eindeutig ist, ob ein Tool referenziert werden soll oder wo es nachgetragen werden muss, den Nutzer fragen, statt eigenmächtig zu entscheiden.

## Kurzprüfung vor dem Speichern

- Beginnt die Notiz ohne H1-Dateinamentitel?
- Ist die gesamte Notiz auf Englisch geschrieben (außer Eigennamen)?
- Sind alle Überschriften unnumeriert?
- Keine Icons oder Emojis?
- Alle internen Links in `[[...]]`?
- Kein Abschnitt „Verwandte Notizen" am Ende?
- Alle Hinweise als `[!typ]`-Callout?
- Alle Commands in `shell-session`?
- Wurden Inhaltsverzeichnisse auf die Änderungen überprüft und aktualisiert?
- Werden Tools mit eigener Notiz referenziert und im Inhaltsverzeichnis nachgetragen (bei Unsicherheit gefragt)?
