## Ausführung schlägt fehl

- Die Ausführung kann fehlschlagen, wenn es Fehler im Dokument gibt oder das PDF-Dokument in einer anderen Anwendung (wie. z.B. dem Adobe Acrobat Reader) geöffnet ist.
- Alle diese Sonderzeichen: `# $ % ^ & _ { } ~ \` sollten immer mit einem `\` escaped werden, also `\# \$ \% \^{} \& \_ \{ \} \~{} \textbackslash`. Dies gilt auch für die bib. Falls dies die Fehlerquelle war, sollten unbedingt auch alle Dateien im `latex-cache`-Ordner gelöscht werden! (insb. die `.bbl`-Datei)
- `File main.bcf not found! `: der Befehl `biber` schlägt fehl, weil das Dokument nicht `\usepackage[backend=biber, style=apa6]{biblatex}` enthält.

## Probleme mit MiKTeX

- `fatal issue: bis jetzt haben sie noch nicht nach Major Updates gesucht`: das Programm MiKTeX Console öffnen und unter dem Menü "Updates" nach Updates suchen und ggf. installieren. Darauf achten, dass die Verbindung zum MiKTeX-Paketserver im Internet nicht über eine VPN / einen Proxy läuft.
- `MiKTeX Console is already running`: zum Ordner `C:/Users/NutzerName` navigieren und die Datei `miktex-console.lock` löschen.

### LaTeX-Konsolenbefehle werden nicht gefunden

Falls nach der Installation von MiKTeX unter Windows die Befehle `pdflatex` etc. nicht funktionieren, muss wahrscheinlich noch der Installationspfad von MiKTex zu den Umgebungsvariablen hinzugefügt werden, damit das Betriebssystem auch weiß, wo es die ausführbaren Dateien zu den Befehlen finden kann. Dies sollte bei der Installation von MiKTex automatisch passieren, aber falls sich die Befehle auch nach einem Systemneustart nicht ausführen lassen, kann man folgende Schritte befolgen;
 - Den Installationsordner von MiKTex finden (üblicherweise in `C:\Programme` oder `C:\Users\nutzername\AppData\Local\Programs`)
 - Den Unterordner, der u.a. `pdflatex.exe` enthält, finden (üblicherweise in `...\miKtex\bin\x64\`)
 - Den gesamten Pfad (nur ohne `pdflatex.exe`) in die Path-Variable eintragen, siehe z.B. [dieses](https://ekiwi-blog.de/19215/path-variable-in-windows-konfigurieren-und-bearbeiten/) Tutorial
 - VS Code oder Rechner neustarten





