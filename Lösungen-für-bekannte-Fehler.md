## Ausführung schlägt fehl

Die Ausführung kann fehlschlagen, wenn es Fehler im Dokument gibt oder das PDF-Dokument in einer anderen Anwendung (wie. z.B. dem Adobe Acrobat Reader) geöffnet ist.

Alle diese Sonderzeichen: `# $ % ^ & _ { } ~ \` sollten immer mit einem `\` escaped werden, also `\# \$ \% \^{} \& \_ \{ \} \~{} \textbackslash{}`. Dies gilt auch für die bib.
Zeichen wie < und > müssen hingegen innerhalb des `\verb|...|`-Befehls getippt werden.
- Falls dies die Fehlerquelle war, sollten unbedingt auch alle Dateien im `latex-cache`-Ordner gelöscht werden! (insb. die `.bbl`-Datei)

### LaTeX-Befehle werden nicht gefunden

Falls nach der Installation von MikTeX unter Windows die Befehle `pdflatex` etc. nicht funktionieren, muss warscheinlich noch der Installationspfad von MikTex zu den Umgebungsvariablen hinzugefügt werden, damit das Betriebssystem auch weiß, wo es die ausführbaren Dateien zu den Befehlen finden kann. Dies sollte bei der Installation von MikTex automatisch passieren, aber falls sich die Befehle auch nach einem Systemneustart nicht ausführen lassen, kann man folgende Schritte befolgen;
 - Den Installationsordner von MikTex finden (üblicherweise in `C:\Programme` oder `C:\Users\nutzername\AppData\Local\Programs`)
 - Den Unterordner, der u.a. `pdflatex.exe` enthält, finden (üblicherweise in `...\miktex\bin\x64\`)
 - Den gesamten Pfad (nur ohne `pdflatex.exe`) in die Path-Variable eintragen, siehe z.B. [dieses](https://ekiwi-blog.de/19215/path-variable-in-windows-konfigurieren-und-bearbeiten/) Tutorial
 - VS Code oder Rechner neustarten

## Mehr als vierfache Untergliederung

Eine tiefere Untergliederung als bis zum vierfachen Unterkapitel ist prinzipiell möglich. Allerdings schreiben die Richtlinien der BA in Kapitel 2.1.5:
> Für die Strukturierung der Arbeit [...] [sollten] nur im Ausnahmefall mehr als drei Dezimalstellen verwendet werden.

Die vierfache Untergliederung bildet also bereits einen Ausnahmefall. Anstatt einer fünffachen Untergliederung empfiehlt es sich, folgende Optionen abzuwägen:

- Ein Kapitel aufspalten
  - also ein bestehendes Unterkapitel als neues Kapitel verwenden, um eine Untergliederungsebene zu sparen.
  - üblicherweise hat eine Bachelorarbeit fünf bis neun Kapitel.
- Die Strukturierung logisch im Text beschreiben, aber nicht durch Überschriften darstellen
  - Eine fünffache Untergliederung kann den Leser schnell verwirren ("Zu welchen Unterkapiteln gehört die Überschrift 2.1.5.3.7?") - ein sinnvoller Text kann hingegen Klarheit schaffen.
  - dies eignet sich besonders für kurze Texte; es wird empfohlen, dass jedes Unterkapitel mindestens sechs Zeilen Text aufweist, um die Untergliederung zu rechtfertigen.

Die Strukturierung und Untergliederung der Arbeit sollte mit dem akademischen Betreuer abgesprochen sein. Wenn dieser eine fünffache Untergliederung tatsächlich für sinnvoll erachtet, können folgende Schritte in der `main.tex` unternommen werden, um dies technisch zu ermöglichen:
- In `\setcounter{secnumdepth}{4}` und `\setcounter{tocdepth}{4}` den Wert 4 auf 5 ändern
- den entsprechenden `\subsubsubsubsection`-Befehl implementieren:
``` latex
% define new counter for 5th level of sectioning
\newcounter{subsubsubsubsection}[subsubsubsection]
\renewcommand{\thesubsubsubsubsection}{\thesubsubsubsection.\arabic{subsubsubsubsection}}
% indent subsubsubsubsections correctly
\newlength{\subsubsubsubsectionwidth}
\setlength{\subsubsubsubsectionwidth}{\linewidth}
\addtolength{\subsubsubsubsectionwidth}{-4.5em}
% create subsubsubsubsection command
\newcommand{\subsubsubsubsection}[1]{%
    \refstepcounter{subsubsubsubsection}%
    \addcontentsline{toc}{subparagraph}{\protect\numberline{\thesubsubsubsubsection}#1}%
    \subparagraph*{\thesubsubsubsubsection\hspace{1em}\parbox[t]{\subsubsubsubsectionwidth}{#1}\nopagebreak}%
    \leavevmode\\ [1em]
}
% set heading fontsize, font family (Times New Roman) and line spacing
\subparagraphfont{\fontsize{12}{14.4}\selectfont\fontfamily{ptm}\selectfont}
```



