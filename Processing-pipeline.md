# Concept
The image below displays the processing pipeline concept that is used for selecting articles:
![database concept](https://github.com/dkrakau/arm/blob/main/database/doc/concept.png)

# Dataset
First, a search was conducted on the OpenAlex website, yielding 3,999 articles whose IDs were then extracted. Subsequently, the OpenAlex snapshot for `works` - containing all records up to April 1, 2026 - was downloaded. The extracted work IDs were used to locate the corresponding records within this snapshot, and the retrieved data was stored in a PostgreSQL database. Any articles added after April 1 were captured separately using the OpenAlex API and also added to the database. This includes all articles until July 30. A second search was then performed on this dataset. The search was restricted to English and German articles, and the search terms were refined. This process identified 572 relevant articles for the study, which were further categorized into `open access` and `not open access`.

## Open access

Next, an attempt was made to download the PDF files for the 414 `open access` articles. A Python script enabled the automatic download of 163 files, while 251 required manual processing. Manual review revealed that 25 articles had to be excluded due to a failure to meet the necessary criteria. This resulted in a final total of 389 usable articles in the `open access` category.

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

## Not open access

All articles in the `not open access` category had to be downloaded manually. As with the articles in the `open access` category, some could not be downloaded due to various issues. This resulted in 90 articles suitable for analysis.

Of 158 non-open-access papers, **90 (57%)** were retrieved.

| Download method | Attempted | Included | Excluded |
|-----------------|----------:|---------:|---------:|
| Manual          |       158 |       90 |       68 |

### Excluded papers

| Reason                          | Count |
|---------------------------------|------:|
| HTTP 418 (request blocked)      |    27 |
| Login required                  |    23 |
| HTTP 404 (not found)            |    13 |
| Non-English: Korean (kr)        |     4 |
| Presentation, not a paper       |     1 |
| **Total**                       | **68** |

# Text extraction
After downloading the 479 PDF files, including both open-access and non-open-access, the articles were categorized based on their content. To do this, all articles were loaded into a locally hosted model named GROBID. This model enables the identification of the text structure within the PDF files (e.g., introduction, main body, references, etc.) and allows this information to be saved as an XML file. By parsing the XML files, it is then possible to select only the text sections required for categorization and save them as TXT files.

# LLM categorization
The selected text files of the articles were then loaded into a locally hosted LLM (Ollama with qwen3.8:27b) to categorize their content. Therefor a prompt was created to extract information from the specific texts and save it to a CSV file. The results of the LLM categorization are listed below: