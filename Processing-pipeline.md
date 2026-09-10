# Concept
This is the processing pipeline concept.
![database concept](https://github.com/dkrakau/arm/blob/main/database/doc/concept.png)

## Dataset
The hole dataset contains 3999 papers from OpenAlex. After using the SQL filter, 572 papers are left.

### open access
414 total open access papers
163 downloaded automatically. -> 157 total
    5 differs in language
    1 grobid parsing error
251 tried to download manually. -> 232 total
    19 could not be downloaded manually.

Total entries: 25
message
author request requiered    9
cn                          5
ru                          4
software documentation      4
ja                          1
kr                          1
grobid parse error          1

### not open access
158 total not open access papers
    90 downloaded manually.
    68 could not be downloaded manually.

Total entries: 68
message
418             27
login           23
404             13
kr               4
presentation     1
