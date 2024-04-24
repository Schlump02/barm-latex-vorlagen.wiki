### Ausführung schlägt fehl

Die Ausführung kann fehlschlagen, wenn es Fehler im Dokument gibt oder das PDF-Dokument in einer anderen Anwendung (wie. z.B. dem Adobe Acrobat Reader) geöffnet ist.

Alle dise Sonderzeichen: `# $ % ^ & _ { } ~ \` sollten immer mit einem `\` escaped werden, also `\# \$ \% \^{} \& \_ \{ \} \~{} \textbackslash{}`. Dies gilt auch für die bib.
- Falls dies die Fehlerquelle war, sollte man unbedingt auch alle Dateien im `latex-cache`-Ordner löschen!

Bei der Verwendung von macOS oder Linux müssen im JSON-Content alle `\\` durch ein `/` und `copy` durch `cp` ersetzt werden.

#### LaTeX-Befehle werden nicht gefunden

Falls nach der Installation von MikTeX unter Windows die Befehle `pdflatex` etc. nicht funktionieren, muss warscheinlich noch der Installationspfad von MikTex zu den Umgebungsvariablen hinzugefügt werden, damit das Betriebssystem auch weiß, wo es die ausführbaren Dateien zu den Befehlen finden kann. Dies sollte bei der Installation von MikTex automatisch passieren, aber falls sich die Befehle auch nach einem Systemneustart nicht ausführen lassen, kann man folgende Schritte befolgen;
 - Den Installationsordner von MikTex finden (üblicherweise in `C:\Programme` oder `C:\Users\nutzername\AppData\Local\Programs`)
 - Den Unterordner, der u.a. `pdflatex.exe` enthält, finden (üblicherweise in `...\miktex\bin\x64\`)
 - Den gesamten Pfad (nur ohne `pdflatex.exe`) in die Path-Variable eintragen, siehe z.B. [dieses](https://ekiwi-blog.de/19215/path-variable-in-windows-konfigurieren-und-bearbeiten/) Tutorial
 - VS Code oder Rechner neustarten