## Position der Seitenzahlen abwechseln lassen

In Büchern und gebundenen Dokumenten befinden sich die Seitenzahlen üblicherweise jeweils an den Außenkanten der Seiten. Dies kann auch leicht in LaTeX umgesetzt werden.

> [!CAUTION]
> Laut den BA-Richtlinien dürfen Dokumente nur einseitig bedruckt abgegeben werden. Dies gilt auch für die Bachelor Thesis, die u.a. als gebundenes Buch einzureichen ist. Hier muss also jede "linke" Seite frei bleiben. Die Seitenzahlen müssen (dementsprechend) immer auf der Seite unten rechts positioniert sein.

Falls man eine eigene, private Kopie der Bachelor Thesis im beidseitigen Druck erstellen möchte, können die untenstehenden Schritte genutzt werden, um die Seitenzahlen sinnvoll zu positionieren. Dazu werden folgende Änderungen in der `main.tex` benötigt:

Bei der `Documentclass` muss die Option "twoside" hinzugefügt werden.

```LaTeX
\documentclass[a4paper, 12pt, twoside]{scrartcl}
```
Im `defaultPageStyle` muss im Bereich "fancyfoot" je nach Bedarf entweder "LE,RO" (Left Even, Right Odd) oder "LO,RE" (Left Odd, Right Even) eingefügt werden. 

```LaTeX
\fancyfoot[LO,RE]{\thepage}
```

Wenn das Deckblatt als erste Seite rechts im gebundenen Buch liegt, kann es sein, dass die Seitenzahlen dann doch innen liegen und nicht außen. Getestet werden kann dies z.B. mit dem Adobe Reader oder dem [pdf24 Reader](https://www.pdf24.org/de/) in der 2-Seiten-Ansicht mit Deckblatt einzeln oben.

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
\addtolength{\subsubsubsubsectionwidth}{-4.8em}
% create subsubsubsubsection command
\newcommand{\subsubsubsubsection}[1]{%
    \refstepcounter{subsubsubsubsection}%
    \addcontentsline{toc}{subparagraph}{\protect\numberline{\thesubsubsubsubsection}#1}%
    \subparagraph*{\thesubsubsubsubsection\hspace{0.5em}\parbox[t]{\subsubsubsubsectionwidth}{#1\\ }\nopagebreak}%
}
% set heading fontsize, font family (Times New Roman) and line spacing
\subparagraphfont{\fontsize{12}{14.4}\selectfont\fontfamily{ptm}\selectfont}
```
