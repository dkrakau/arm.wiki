# Concept
This is the processing pipeline concept.
![database concept](https://github.com/dkrakau/arm/blob/main/database/doc/concept.png)

## Dataset
First, a search was conducted on the OpenAlex website, yielding 3,999 articles whose IDs were then extracted. Subsequently, the OpenAlex snapshot for "works"—containing all records up to April 1, 2026—was downloaded. The extracted work IDs were used to locate the corresponding records within this snapshot, and the retrieved data was stored in a PostgreSQL database. Any articles added after April 1 were captured separately using the OpenAlex API and also added to the database. A second search was then performed on this dataset; this time, the search was restricted to English and German articles, and the search terms were refined. This process identified 572 relevant articles for the study, which were further categorized into "open access" and "not open access."

Next, an attempt was made to download the PDF files for the 414 "open access" articles. A Python script enabled the automatic download of 163 files, while 251 required manual processing. Manual review revealed that 25 articles had to be excluded due to a failure to meet the necessary criteria. This resulted in a final total of 389 usable articles in the "open access" category.

## Open access

Of 414 open access papers, **389 (94%)** were retrieved and parsed successfully.

| Download method | Attempted | Included | Excluded |
|-----------------|----------:|---------:|---------:|
| Automatic       |       163 |      157 |        6 |
| Manual          |       251 |      232 |       19 |
| **Total**       |   **414** |  **389** |   **25** |

### Excluded papers

| Reason                             | Count |
|------------------------------------|------:|
| Author request required            |     9 |
| Non-English: Chinese (cn)          |     5 |
| Non-English: Russian (ru)          |     4 |
| Software documentation, not a paper |     4 |
| Non-English: Japanese (ja)         |     1 |
| Non-English: Korean (kr)           |     1 |
| GROBID parsing error               |     1 |
| **Total**                          | **25** |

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