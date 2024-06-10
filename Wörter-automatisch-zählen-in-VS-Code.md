Wenn die Vorlagen aus diesem Repo genutzt werden und das Setup mit VS Code so wie in der README beschrieben durchgeführt wurde, kann durch einige kleine Änderungen ein Algorithmus zum Zählen der Wörter im PDF automatisch genutzt werden.

> [!TIP]
> Der gleiche Algorithmus kann auch zum Ausprobieren auf [dieser](https://barm.jona.codes) Webseite genutzt werden. Dort finden sich auch Nutzungs- und Kontakthinweise.

## Setup
### simples Wörterzählen

Anpassung der VS Code-Einstellungen:
1. `Shift + Ctrl + P` (Windows) oder `Shift + Cmd + P` (macOS) für die Befehlseingabe
2. `Open User Settings (JSON)` eingeben und auswählen
3. Den alten JSON-Content in der `settings.json` durch den untenstehenden ersetzen und abspeichern:
   - [für Windows](https://github.com/Schlump02/barm-latex-vorlagen/wiki/LaTeX%E2%80%90Workshop-Konfigurationen-f%C3%BCr-verschiedene-Plattformen#f%C3%BCr-windows)
   - [für macOS/Linux](https://github.com/Schlump02/barm-latex-vorlagen/wiki/LaTeX%E2%80%90Workshop-Konfigurationen-f%C3%BCr-verschiedene-Plattformen#f%C3%BCr-linuxmacos)

Spätestens nach einem Neustart von VS Code sollte bei jeder normalen LaTeX-Kompilierung die Wörterzählung ausgeführt werden. Wichtig zu erwähnen: der Algorithmus wird erst nach Fertigstellung der PDF ausgeführt - ein Fehler in diesem Schritt kann also keine Auswirkungen auf die PDF-Erstellung mehr haben.

> [!WARNING]
> Der Algorithmus erkennt wörtliche Zitate daran, dass sie in Anführungszeichen („“) stehen. Diese Zeichen sollen auch nur für Zitate verwendet werden. Um Wörter aus anderen Gründen hervorzuheben, können laut den BA-Vorgaben entweder kursive Schrift (mit dem Befehl `\textit{kursiv}`) oder  Fettung (mit dem Befehl `\textbf{fett}`) genutzt werden.

### Wörterfortschritt als CSV

Zusätzlich oder stattdessen kann man auch die Wörteranzahl in einer CSV-Datei vortlaufend abspeichern. Dazu:

1. im selben Ordner wie die `main.pdf` eine `word-counts.csv` erstellen und den Inhalt `tmp,text,quotes,footnotes,descriptions` und einen Zeilenumbruch einfügen.
2. Den JSON-Content in der `settings.json` durch den untenstehenden erweitern:
   - [für Windows bzw. für Linux/macOS](https://github.com/Schlump02/barm-latex-vorlagen/wiki/LaTeX%E2%80%90Workshop-Konfigurationen-f%C3%BCr-verschiedene-Plattformen#w%C3%B6rterz%C3%A4hlen-in-eine-csv)
3. nicht vergessen, den Befehl `"count words (concise)",` auch in `"latex-workshop.latex.recipes":` mit ins Rezept zu schreiben.

### Detailinformationen über gezählte Wörter (JSON)

Um zusätzlich auch Details zu Wörterzählung in Form einer `word-counts.json` zu erhalten:

1. Den JSON-Content in der `settings.json` durch den untenstehenden erweitern:
   - [für Windows bzw. für Linux/macOS](https://github.com/Schlump02/barm-latex-vorlagen/wiki/LaTeX%E2%80%90Workshop-Konfigurationen-f%C3%BCr-verschiedene-Plattformen#detailiertes-w%C3%B6rterz%C3%A4hlen)
2. nicht vergessen, den Befehl `"count words",` auch in `"latex-workshop.latex.recipes":` mit ins Rezept zu schreiben.

### Alle Wörter als Textdatei erhalten

Um alle gezählten Wörter in Form einer `words.txt` zu erhalten, die seitens der BA zur Zählung der Wörter genutzt werden kann:

1. Bachelorarbeit fertig schreiben
2. Im Ordner mit der `main.pdf` eine Command Shell öffnen
3. Folgenden Befehl ausführen:
   - für Windows: `cmd /C "curl -k https://api.jona.codes/document-intelligence/rawtext -F file=@main.pdf > words.txt"`
   - für Linus/macOS: `curl -k https://api.jona.codes/document-intelligence/rawtext -F file=@main.pdf > words.txt`

Hinweis: Die Wörter sind evtl. nicht in der richtigen Reihenfolge. Das wäre ein gutes Stück mehr Programmieraufwand und nirgendwo steht, dass sie es sein müssen. Es geht ja nur um die Anzahl. Wer das ganze als Word-Datei haben möchte, kann den Inhalt noch in eine neue Datei kopieren.

Für Fragen, Probleme oder einfach Feedback gerne [kontaktieren](https://jona.codes/imprint/) :)
