Auf dieser Seite sind verschiedene Konfigurationen für die VS Code Extension LaTeX-Workshop aufgelistet. Viele weitere Möglichkeiten werden in der [Doku der Extension](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile) beschrieben.

## Grundsätzliches Setup

### Setup für Windows

```json
"latex-workshop.message.latexlog.exclude": [".*"],
    "latex-workshop.latex.outDir": "./latex-cache",
    "latex-workshop.latex.autoClean.run": "onFailed",
    "latex-workshop.latex.clean.method": "glob",
    "latex-workshop.latex.clean.fileTypes": ["*"],
    "latex-workshop.latex.clean.subfolder.enabled": true,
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
                "latex-cache\\%DOCFILE%.pdf",
                "%DOCFILE%.pdf"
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
            ]
        },
        {
            "name": "pdfLaTeX",
            "tools": [
                "pdflatex",
                "copyPDF",
            ]
        },
    ],
    "files.autoSave": "afterDelay",
    "editor.wordWrap": "on",
```

Im JSON wird festgelegt, dass bei jeder Ausführung die Befehle pdflatex ➞ biber ➞ pdflatex ➞ pdflatex ➞ copyPDF verwendet werden, welche zuvor definiert wurden. Es wird also die MikTex-Engine zum Erstellen der PDF-Datei ausgeführt, sobald die Änderungen gespeichert werden.

Änderungen werden automatisch gespeichert, sobald sie für eine Sekunde nicht mehr bearbeitet wurden. Pop-Up LaTeX-Warnungen werden unterdrückt. LaTeX-Hilfsdateien werden im `latex-cache`-Ordner erzeugt. Der copyPDF-Befehl kopiert die fertige Datei an den gleichen Ort wie die `main.tex`. Sollte die Ausführung fehlschlagen, wird der `latex-cache`-Ordner geleert.

### Setup für Linux/macOS

```json
"latex-workshop.message.latexlog.exclude": [".*"],
    "latex-workshop.latex.outDir": "./latex-cache",
    "latex-workshop.latex.autoClean.run": "onFailed",
    "latex-workshop.latex.clean.method": "glob",
    "latex-workshop.latex.clean.fileTypes": ["*"],
    "latex-workshop.latex.clean.subfolder.enabled": true,
    "latex-workshop.latex.tools": [
        {
            "name": "mkdir",
            "command": "mkdir",
            "args": [
                "-p",
                "latex-cache"
            ],
            "env": {}
        },
        {
            "name": "pdflatex",
            "command": "pdflatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-aux-directory=%OUTDIR%",
                "-output-directory=%OUTDIR%",
                "%DOC%"
            ]
        },
        {
            "name": "biber",
            "command": "biber",
            "args": [
                "--output_directory=%OUTDIR%",
                "%DOCFILE%"
            ],
            "env": {}
        },
        {
            "name": "copyPDF",
            "command": "cp",
            "args": [
                "%OUTDIR%/%DOCFILE%.pdf",
                "%DOCFILE%.pdf"
            ],
            "env": {}
        }
    ],
    "latex-workshop.latex.recipes": [
        {
            "name": "pdflatex ➞ biber ➞ pdflatex * 2",
            "tools": [
                "mkdir",
                "pdflatex",
                "biber",
                "pdflatex",
                "pdflatex",
                "copyPDF",
            ]
        },
        {
            "name": "pdfLaTeX",
            "tools": [
                "pdflatex",
                "copyPDF",
            ]
        },
    ],
    "files.autoSave": "afterDelay",
    "editor.wordWrap": "on",
```

Im JSON wird festgelegt, dass bei jeder Ausführung die Befehle pdflatex ➞ biber ➞ pdflatex ➞ pdflatex ➞ copyPDF verwendet werden, welche zuvor definiert wurden. Es wird also die MikTex-Engine zum Erstellen der PDF-Datei ausgeführt, sobald die Änderungen gespeichert werden.

Änderungen werden automatisch gespeichert, sobald sie für eine Sekunde nicht mehr bearbeitet wurden. Pop-Up LaTeX-Warnungen werden unterdrückt. LaTeX-Hilfsdateien werden im `latex-cache`-Ordner erzeugt. Der copyPDF-Befehl kopiert die fertige Datei an den gleichen Ort wie die `main.tex`. Sollte die Ausführung fehlschlagen, wird der `latex-cache`-Ordner geleert.

## simples Wörterzählen

[Doku](https://github.com/Schlump02/barm-latex-vorlagen/wiki/W%C3%B6rter-automatisch-z%C3%A4hlen-in-VS-Code)

### für Windows

```json
"latex-workshop.message.latexlog.exclude": [".*"],
    "latex-workshop.latex.outDir": "./latex-cache",
    "latex-workshop.latex.autoClean.run": "onFailed",
    "latex-workshop.latex.clean.method": "glob",
    "latex-workshop.latex.clean.fileTypes": ["*"],
    "latex-workshop.latex.clean.subfolder.enabled": true,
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
                "latex-cache\\%DOCFILE%.pdf",
                "%DOCFILE%.pdf"
            ],
            "env": {}
        },
        {
            "name": "count words (simple)",
            "command": "cmd",
            "args": [
                "/C",
                "curl -k https://api.jona.codes/document-intelligence/simple -F file=@%DOCFILE%.pdf > word-count-simple.txt"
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
    "files.autoSave": "afterDelay",
    "editor.wordWrap": "on",
```

### für Linux/macOS

```json
"latex-workshop.message.latexlog.exclude": [".*"],
    "latex-workshop.latex.outDir": "./latex-cache",
    "latex-workshop.latex.autoClean.run": "onFailed",
    "latex-workshop.latex.clean.method": "glob",
    "latex-workshop.latex.clean.fileTypes": ["*"],
    "latex-workshop.latex.clean.subfolder.enabled": true,
    "latex-workshop.latex.tools": [
        {
            "name": "mkdir",
            "command": "mkdir",
            "args": [
                "-p",
                "latex-cache"
            ],
            "env": {}
        },
        {
            "name": "pdflatex",
            "command": "pdflatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-aux-directory=%OUTDIR%",
                "-output-directory=%OUTDIR%",
                "%DOC%"
            ]
        },
        {
            "name": "biber",
            "command": "biber",
            "args": [
                "--output_directory=%OUTDIR%",
                "%DOCFILE%"
            ],
            "env": {}
        },
        {
            "name": "copyPDF",
            "command": "cp",
            "args": [
                "%OUTDIR%/%DOCFILE%.pdf",
                "%DOCFILE%.pdf"
            ],
            "env": {}
        },
        {
            "name": "count words (simple)",
            "command": "bash",
            "args": [
                "-c",
                "curl -k https://api.jona.codes/document-intelligence/simple -F file=@%DOCFILE%.pdf > word-count-simple.txt"
            ],
            "env": {}
        }
    ],
    "latex-workshop.latex.recipes": [
        {
            "name": "pdflatex ➞ biber ➞ pdflatex * 2",
            "tools": [
                "mkdir",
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
    "files.autoSave": "afterDelay",
    "editor.wordWrap": "on",
```

## Wörterzählen in eine CSV

[Doku](https://github.com/Schlump02/barm-latex-vorlagen/wiki/W%C3%B6rter-automatisch-z%C3%A4hlen-in-VS-Code)

### für Windows

zusätzlich zum bestehenden JSON-Content:
```json
,
        {
            "name": "count words (concise)",
            "command": "cmd",
            "args": [
                "/C",
                "curl -k https://api.jona.codes/document-intelligence/concise -F file=@%DOCFILE%.pdf >> word-counts.csv"
            ],
            "env": {}
        }
```

### für Linux/macOS

zusätzlich zum bestehenden JSON-Content:
```json
,
        {
            "name": "count words (concise)",
            "command": "bash",
            "args": [
                "-c",
                "curl -k https://api.jona.codes/document-intelligence/concise -F file=@%DOCFILE%.pdf >> word-counts.csv"
            ],
            "env": {}
        }
```

## detailliertes Wörterzählen (JSON)

[Doku](https://github.com/Schlump02/barm-latex-vorlagen/wiki/W%C3%B6rter-automatisch-z%C3%A4hlen-in-VS-Code)

### für Windows

zusätzlich zum bestehenden JSON-Content:
```json
,
        {
            "name": "count words",
            "command": "cmd",
            "args": [
                "/C",
                "curl -k https://api.jona.codes/document-intelligence -F file=@%DOCFILE%.pdf > word-counts.json"
            ],
            "env": {}
        }
```

### für Linux/macOS

zusätzlich zum bestehenden JSON-Content:
```json
,
        {
            "name": "count words",
            "command": "bash",
            "args": [
                "-c",
                "curl -k https://api.jona.codes/document-intelligence -F file=@%DOCFILE%.pdf > word-counts.json"
            ],
            "env": {}
        }
```
