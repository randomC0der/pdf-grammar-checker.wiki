Der Output des Programmes wird standardmäßig auf die Konsole geschrieben. Wenn man die Ausgabe speichern möchte, muss man diese in eine Datei weiterleiten.

Für Bash und Cmd und sieht es so aus:

```bash
cd target
java -jar pdf-grammar-checker-1.0-jar-with-dependencies.jar Hausarbeit.pdf > outfile.txt
```

`outfile.txt` ist standardmäßig unter Windows 10 mit Windows-1252 codiert.
Falls gewünscht, kann das Encoding mithilfe von `iconv` geändert werden.
Dies ist vor allem dann nützlich, falls Kodierungsfehler aufteten sollten.
Bei mir gab es welche mit Powershell 5.1 (standardmäßig mit Windows 10 mitgeliefert) - Daher der dringende Rat: bloß nicht verwenden, sondern lieber bash oder cmd!
Neuere Versionen wurden nicht getestet.

```bash
java -jar pdf-grammar-checker-1.0-SNAPSHOT-jar-with-dependencies.jar Hausarbeit.pdf | iconv -f cp1252 -t utf-8 > outfile.txt
```

Sollte `iconv` nicht zur Verfügung stehen, kann das Encoding auch über Python geändert werden. Hierbei muss die Ausgabe vom grammar checker zwischengespeichert werden.

```bash
python -c "open('utf8file.txt', 'w', encoding='utf8').write(open('cp1252file.txt', encoding='cp1252').read())"
```