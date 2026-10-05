# Concept
This is the processing pipeline concept.
![database concept](https://github.com/dkrakau/arm/blob/main/database/doc/concept.png)

## Dataset
Zu erst wurde eine Suche auf der Webseite von OpenAlex am durchgeführt. Dabei wurden 3999 Artikel gefunden und deren IDs extrahiert. Anschließend wurde der OpenAlex-Snapshots für 'works' heruntergeladen welcher alle Datensätze bis 01.04.2026 enthielt. In diesem Snapshot wurde dann nach den extrahierten work IDs gesucht und die gefundenen Datensätze in eine PostgresDB gespeichert. Alle Artiekl, die nach dem 01.04. hinzugefügt wuredn, wurden seperate durch Verwendung der OpenAlex-API erfasst und ebenfalls in die Datenbank aufgenommen. Auf diesem Datensatz erfolge dann eine zweite Suche. Dabei wurden nur Artikel in englischer oder deutscher Sprache gesucht und die Suchbegriffe verfeinert. Dadurch wurden für diese Arbeit 572 relevante Artikel identifiziert, die nochmals in die Kategorien 'open access' und 'not open access' aufgeteilt wurden.

Als nächstes wurde versucht die PDF-Dateien von den 414 'oen access' Artikeln herunterzuladen. Durch die Verwendung eines Python-Scripts konnten 163 automatisch heruntergeladen werden. 251 mussten manuell bearbeitet werden. Bei der manuellen Überprüfung wurde festgestellt, dass insgesamt 25 Artikel auf Grund von fehlenden Anforderungen aussortiert werden mussten. Das führte für die Kategorie der 'open access' Artikel zu 389 verwertbaren Artikeln.
### open access
414 total open access papers<br>
163 downloaded automatically. -> 157 total<br>
    5 differs in language<br>
    1 grobid parsing error<br>
251 tried to download manually. -> 232 total<br>
    19 could not be downloaded manually.<br>
<br>
Total entries: 25<br>
message<br>
author request requiered    9<br>
cn                          5<br>
ru                          4<br>
software documentation      4<br>
ja                          1<br>
kr                          1<br>
grobid parse error          1<br>

Die Artikel in der Kategorie 'not open access' mussten alle manuell heruntergeladen werden. Dabei Wie die Artikel in der 'open access' Kategorie einige auf Grund von verschiedenen Problemen nicht heruntergeladen werden. Das führte zu 90 auswertbaren Artikeln.

### not open access
158 total not open access papers<br>
    90 downloaded manually.<br>
    68 could not be downloaded manually.<br>
<br>
Total entries: 68<br>
message<br>
418             27<br>
login           23<br>
404             13<br>
kr               4<br>
presentation     1<br>

Insgesamt mit beiden Kategorien, 'open access' und 'not open access', können so 479 Artikel ausgewertet werden.