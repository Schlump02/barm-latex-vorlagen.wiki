Wenn die Vorlagen aus diesem Repo genutzt werden und das Setup mit VS Code so wie in der README beschrieben durchgeführt wurde, kann durch einige kleine Änderungen ein Algorithmus zum Zählen der Wörter im PDF automatisch genutzt werden.

> [!TIP]
> Der gleiche Algorithmus kann auch zum Ausprobieren auf [dieser](https://barm.jona.codes) Webseite genutzt werden. Dort finden sich auch Nutzungs- und Kontakthinweise.

## Setup
### simples Wörterzählen

Anpassung der VS Code-Einstellungen:
1. `Shift + Ctrl + P` (Windows) oder `Shift + Cmd + P` (macOS) für die Befehlseingabe
2. `Open User Settings (JSON)` eingeben und auswählen
3. Den alten JSON-Content in der `settings.json` durch den untenstehenden ersetzen und abspeichern:

```json
    "latex-workshop.message.latexlog.exclude": [".*"],
    "latex-workshop.latex.tools": [
        {
            "name": "pdflatex",
            "command": "pdflatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-aux-directory=latex-cache",
                "-output-directory=latex-cache",
                "-file-line-error",
                "%DOC%"
            ],
            "env": {}
        },
        {
            "name": "biber",
            "command": "biber",
            "args": [
                "--output_directory=latex-cache",
                "%DOCFILE%"
            ],
            "env": {}
        },
        {
            "name": "copyPDF",
            "command": "copy",
            "args": [
                "latex-cache\\main.pdf",
                "main.pdf"
            ],
            "env": {}
        },
        {
            "name": "count words (simple)",
            "command": "cmd",
            "args": [
                "/C",
                "curl -k https://api.jona.codes/document-intelligence/simple -F file=@main.pdf > word-count-simple.txt"
            ],
            "env": {}
        }
    ],
    "latex-workshop.latex.recipes": [
        {
            "name": "pdflatex ➞ biber ➞ pdflatex * 2",
            "tools": [
                "pdflatex",
                "biber",
                "pdflatex",
                "pdflatex",
                "copyPDF",
                "count words (simple)",
            ]
        },
        {
            "name": "pdfLaTeX",
            "tools": [
                "pdflatex",
                "copyPDF",
                "count words (simple)",
            ]
        },
    ],
```

Bei der Verwendung von macOS oder Linux müssen im JSON-Content alle \\ durch ein / und copy durch cp ersetzt werden.

Spätestens nach einem Neustart von VS Code sollte bei jeder normalen LaTeX-Kompilierung die Wörterzählung ausgeführt werden. Wichtig zu erwähnen: der Algorithmus wird erst nach Fertigstellung der PDF ausgeführt - ein Fehler in diesem Schritt kann also keine Auswirkungen auf die PDF-Erstellung mehr haben.

> [!WARNING]
> Der Algorithmus erkennt wörtliche Zitate daran, dass sie in Anführungszeichen („“) stehen. Diese Zeichen sollen auch nur für Zitate verwendet werden. Um Wörter aus anderen Gründen hervorzuheben, können laut den BA-Vorgaben entweder kursive Schrift (mit dem Befehl `\textit{kursiv}`) oder  Fettung (mit dem Befehl `\textbf{fett}`) genutzt werden.

### Wörterfortschritt als CSV

Zusätzlich oder stattdessen kann man auch die Wörteranzahl in einer CSV-Datei vortlaufend abspeichern. Dazu:

1. im selben Ordner wie die `main.pdf` eine `word-counts.csv` erstellen und den Inhalt `tmp,text,quotes,footnotes` einfügen.
2. Den JSON-Content in der `settings.json` durch den untenstehenden erweitern:

```json
,
        {
            "name": "count words (concise)",
            "command": "cmd",
            "args": [
                "/C",
                "curl -k https://api.jona.codes/document-intelligence/concise -F file=@main.pdf >> word-counts.csv"
            ],
            "env": {}
        },
```
3. nicht vergessen, den Befehl `"count words (concise)",` auch in `"latex-workshop.latex.recipes":` mit ins Rezept zu schreiben.

Bei der Verwendung von macOS oder Linux müssen im JSON-Content alle \\ durch ein / und copy durch cp ersetzt werden.

### Detailinformationen über gezählte Wörter

Um zusätzlich auch Details zu Wörterzählung in Form einer `word-counts.json` zu erhalten:

1. Den JSON-Content in der `settings.json` durch den untenstehenden erweitern:

```json
,
        {
            "name": "count words",
            "command": "cmd",
            "args": [
                "/C",
                "curl -k https://api.jona.codes/document-intelligence -F file=@main.pdf > word-counts.json"
            ],
            "env": {}
        },
```
2. nicht vergessen, den Befehl `"count words",` auch in `"latex-workshop.latex.recipes":` mit ins Rezept zu schreiben.

Bei der Verwendung von macOS oder Linux müssen im JSON-Content alle \\ durch ein / und copy durch cp ersetzt werden.

Für Fragen, Probleme oder einfach Feedback gerne [kontaktieren](https://jona.codes/imprint/) :)
