### einfach Tabellen erstellen

Tabellen können mit [tablesgenerator.com](https://www.tablesgenerator.com/latex_tables) einfach erstellt und formatiert werden. Folgende Schritte werden benötigt, um den BA-Vorgaben zu entsprechen:
- den `\listedtable`-Befehl nutzen, wie in der `demoSection.tex`gezeigt
  - Der von der Webseite generierte Tabelleninhalt kann einfach eingefügt werden; also alles von `\begin{tabular}` bis `\end{tabular}`
  - den Rest <u>nicht</u> einfügen, sonst kann es zu Fehlern kommen
  - Empfehlung: statt `tabular` `tabularx` nutzen, um dynamische Spaltenlängen und Silbentrennung zu erhalten, wie in der `demoSection.tex`gezeigt

falls der `\listedtable`-Befehl nicht genutzt werden soll:
- die Option ***Caption below*** im Drop-Down-Menü unterhalb des Textfeldes auswählen
- den `\caption`-Befehl nach der Erstellung durch `\captionwithfootnotemark` ersetzen
- den `\centering`-Befehl nach `\begin{table}[H]` ersetzen
- Schließlich unterhalb des `\end{table}`-Befehls die Quelle angeben:
   - `\footnotetext{Quelle: eigene Erstellung}` oder
   - `\footnotetext{\cite[10]{DemoQuelle}}` etc.

## Erweiterungen

Für das Schreiben einer Arbeit mithilfe dieser Vorlage in VS Code werden im Folgenden einige nützliche Erweiterungen vorgestellt.

### Rechtschreibkorrektur mit LanguageTool

Die Extension *[LTeX](https://marketplace.visualstudio.com/items?itemName=valentjn.vscode-ltex) – LanguageTool grammar/spell checking* kann für eine Rechtschreibprüfung genutzt werden und ist speziell auf LaTeX-Textdateien ausgelegt.

Zur Verwendung mit dieser Vorlage empfiehlt sich folgende Änderung in den VS Code-Einstellungen:
1. `Shift + Ctrl + P` (Windows) oder `Shift + Cmd + P` (macOS) für die Befehlseingabe
2. `Open User Settings (JSON)` eingeben und auswählen
3. Den untenstehenden JSON-Content in die `settings.json` einfügen und abspeichern (JSON-Formatierung beachten; also den Text direkt innerhalb der äußersten `{}` einfügen)

```json
"ltex.enabled": ["latex", "markdown"],
    "ltex.language": "de-DE",
    "ltex.additionalRules.enablePickyRules": true,
    "ltex.additionalRules.motherTongue": "de-DE",
    "ltex.latex.commands": {
        "\\indirectcite{}": "ignore",
        "\\indirectcite[]{}": "ignore",
        "\\directcite{}": "ignore",
        "\\directcite[]{}": "ignore",
        "\\captionwithfootnotemark{}": "ignore",
        "\\subsubsubsection{}": "ignore",
        "\\anhangsec{}": "ignore",
        "\\nocite{}": "ignore",
        "\\image{}{}{}{}{}": "ignore",
        "\\image[]{}{}{}{}{}": "ignore",
        "\\customimage{}{}{}{}": "ignore",
        "\\customimage[]{}{}{}{}": "ignore",
        "\\abb{}": "dummy",
        "\\tab{}": "dummy",
        "\\anh{}": "dummy",
        "\\ac[]{}": "ignore",
        "\\pageTitle{}": "ignore",
        "\\listedtable{}": "ignore",
    },
```

Die Doku zur Extension findet sich [hier](https://valentjn.github.io/ltex/settings.html).

### Anmerkungen mit Todo Tree

Die Extension *[Todo Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)* durchsucht alle Textdateien nach Wörtern wie *TODO* und ermöglicht es, diese Stellen später schnell wiederzufinen.

Zur Verwendung mit dieser Vorlage empfiehlt sich folgende Änderung in den VS Code-Einstellungen:

```json
"todo-tree.general.tags": [
        "BUG",
        "HACK",
        "FIXME",
        "TODO",
        "To-do",
        "IDEA",
        "RESEARCH",
        "XXX",
        "[ ]",
        "[x]"
    ],
    "todo-tree.highlights.defaultHighlight": {
        "background": "#444444"
    },
    "todo-tree.regex.regex": "(//|#|%|<!--|;|/\\*|^|^[ \\t]*(-|\\d+.))\\s*($TAGS)",
```

In `todo-tree.general.tags` lassen sich weitere Wörter definieren, nach denen gesucht werden soll. Beispielhaft wurden neben den Standard-Tags auch `IDEA` zum Merken von Ideen und `RESEARCH` zum Signalisieren, dass an dieser Stelle noch eine Quelle benötigt wird, eingefügt.

Die Doku/README zur Extension findet sich [hier](https://github.com/Gruntfuggly/todo-tree).

Bei weiteren Ideen für nützliche Extensions gerne melden :)
