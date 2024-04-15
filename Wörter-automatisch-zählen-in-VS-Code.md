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
   - [für macOS/linux](https://github.com/Schlump02/barm-latex-vorlagen/wiki/LaTeX%E2%80%90Workshop-Konfigurationen-f%C3%BCr-verschiedene-Plattformen#f%C3%BCr-linuxmacos)

Spätestens nach einem Neustart von VS Code sollte bei jeder normalen LaTeX-Kompilierung die Wörterzählung ausgeführt werden. Wichtig zu erwähnen: der Algorithmus wird erst nach Fertigstellung der PDF ausgeführt - ein Fehler in diesem Schritt kann also keine Auswirkungen auf die PDF-Erstellung mehr haben.

> [!WARNING]
> Der Algorithmus erkennt wörtliche Zitate daran, dass sie in Anführungszeichen („“) stehen. Diese Zeichen sollen auch nur für Zitate verwendet werden. Um Wörter aus anderen Gründen hervorzuheben, können laut den BA-Vorgaben entweder kursive Schrift (mit dem Befehl `\textit{kursiv}`) oder  Fettung (mit dem Befehl `\textbf{fett}`) genutzt werden.

### Wörterfortschritt als CSV

Zusätzlich oder stattdessen kann man auch die Wörteranzahl in einer CSV-Datei vortlaufend abspeichern. Dazu:

1. im selben Ordner wie die `main.pdf` eine `word-counts.csv` erstellen und den Inhalt `tmp,text,quotes,footnotes` und einen Zeilenumbruch einfügen.
2. Den JSON-Content in der `settings.json` durch den untenstehenden erweitern:
   - [für Windows](https://github.com/Schlump02/barm-latex-vorlagen/wiki/LaTeX%E2%80%90Workshop-Konfigurationen-f%C3%BCr-verschiedene-Plattformen#f%C3%BCr-windows-1)
   - [für macOS/linux](https://github.com/Schlump02/barm-latex-vorlagen/wiki/LaTeX%E2%80%90Workshop-Konfigurationen-f%C3%BCr-verschiedene-Plattformen#f%C3%BCr-linuxmacos-1)
3. nicht vergessen, den Befehl `"count words (concise)",` auch in `"latex-workshop.latex.recipes":` mit ins Rezept zu schreiben.

### Detailinformationen über gezählte Wörter

Um zusätzlich auch Details zu Wörterzählung in Form einer `word-counts.json` zu erhalten:

1. Den JSON-Content in der `settings.json` durch den untenstehenden erweitern:
   - [für Windows](https://github.com/Schlump02/barm-latex-vorlagen/wiki/LaTeX%E2%80%90Workshop-Konfigurationen-f%C3%BCr-verschiedene-Plattformen#f%C3%BCr-windows-2)
   - [für macOS/linux](https://github.com/Schlump02/barm-latex-vorlagen/wiki/LaTeX%E2%80%90Workshop-Konfigurationen-f%C3%BCr-verschiedene-Plattformen#f%C3%BCr-linuxmacos-2)
2. nicht vergessen, den Befehl `"count words",` auch in `"latex-workshop.latex.recipes":` mit ins Rezept zu schreiben.

Für Fragen, Probleme oder einfach Feedback gerne [kontaktieren](https://jona.codes/imprint/) :)
