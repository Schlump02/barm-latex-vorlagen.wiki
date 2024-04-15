Auf dieser Seite sind verschiedene Konfigurationen für die Extension LaTeX-Workshop aufgelistet.

## Grundsätzliches Setup

### Setup für Windows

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
```

Im JSON wird festgelegt, dass bei jeder Ausführung die Befehle pdflatex ➞ biber ➞ pdflatex ➞ pdflatex ➞ copyPDF verwendet werden, welche zuvor definiert wurden. Es wird also die MikTex-Engine zum Erstellen der PDF-Datei ausgeführt.

### Setup für Linux/macOS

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
            "command": "cp",
            "args": [
                "latex-cache/main.pdf",
                "main.pdf"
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
                "count words (simple)",
            ]
        },
    ],
```

Im JSON wird festgelegt, dass bei jeder Ausführung die Befehle pdflatex ➞ biber ➞ pdflatex ➞ pdflatex ➞ copyPDF verwendet werden, welche zuvor definiert wurden. Es wird also die MikTex-Engine zum Erstellen der PDF-Datei ausgeführt.

## simples Wörterzählen

### für Windows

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

### für Linux/macOS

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
            "command": "cp",
            "args": [
                "latex-cache/main.pdf",
                "main.pdf"
            ],
            "env": {}
        },
        {
            "name": "count words (simple)",
            "command": "bash",
            "args": [
                "-c",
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

## Wörterzählen in eine CSV

### für Windows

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
        }
```

### für Linux/macOS

```json
,
        {
            "name": "count words (concise)",
            "command": "bash",
            "args": [
                "-c",
                "curl -k https://api.jona.codes/document-intelligence/concise -F file=@main.pdf >> word-counts.csv"
            ],
            "env": {}
        }
```

## detailiertes Wörterzählen

### für Windows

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
        }
```

### für Linux/macOS

```json
,
        {
            "name": "count words",
            "command": "bash",
            "args": [
                "-c",
                "curl -k https://api.jona.codes/document-intelligence -F file=@main.pdf > word-counts.json"
            ],
            "env": {}
        }
```
