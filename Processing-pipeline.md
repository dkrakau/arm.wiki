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
The selected text files of the articles were then loaded into a locally hosted LLM (Ollama with qwen3.8:27b) to categorize their content mostly based on `research field` and `paper type`. Therefor a prompt was created to extract information from the specific texts and save it to a CSV file. The results of the LLM categorization are listed below:

## Corpus composition

The final corpus contains **479 papers** (389 open access, 90 not open access).

### Papers by research field

| Research field   | Open access | Not open access | Total | Share |
|------------------|------------:|----------------:|------:|------:|
| Computer Science |         282 |              57 |   339 | 70.8% |
| Geography        |          34 |              17 |    51 | 10.6% |
| Medicine         |          35 |               7 |    42 |  8.8% |
| Engineering      |          12 |               3 |    15 |  3.1% |
| Geology          |           7 |               0 |     7 |  1.5% |
| Biology          |           7 |               0 |     7 |  1.5% |
| Other            |           5 |               1 |     6 |  1.3% |
| Social Sciences  |           5 |               0 |     5 |  1.0% |
| Physics          |           1 |               2 |     3 |  0.6% |
| Chemistry        |           0 |               2 |     2 |  0.4% |
| Economics        |           1 |               0 |     1 |  0.2% |
| Mathematics      |           0 |               1 |     1 |  0.2% |
| **Total**        |     **389** |          **90** | **479** | **100%** |

### Paper types by research field

| Research field   | Benchmark / Evaluation | Case Study / Application | Other | Position / Vision | Survey / Review | System / Tool | Total |
|------------------|----:|----:|----:|----:|----:|----:|----:|
| Computer Science |  15 |  57 |   9 |  17 |  36 | 205 | 339 |
| Geography        |   1 |  36 |   4 |   2 |   0 |   8 |  51 |
| Medicine         |   1 |  16 |   0 |   2 |   0 |  23 |  42 |
| Engineering      |   0 |   6 |   0 |   0 |   0 |   9 |  15 |
| Geology          |   0 |   6 |   0 |   0 |   0 |   1 |   7 |
| Biology          |   0 |   1 |   0 |   0 |   0 |   6 |   7 |
| Other            |   0 |   3 |   1 |   1 |   0 |   1 |   6 |
| Social Sciences  |   0 |   4 |   0 |   0 |   0 |   1 |   5 |
| Physics          |   0 |   0 |   1 |   0 |   0 |   2 |   3 |
| Chemistry        |   0 |   0 |   0 |   0 |   0 |   2 |   2 |
| Economics        |   0 |   0 |   0 |   0 |   0 |   1 |   1 |
| Mathematics      |   0 |   0 |   0 |   0 |   0 |   1 |   1 |
| **Total**        | **17** | **129** | **15** | **22** | **36** | **260** | **479** |

<details>
<summary>Open access only (389 papers)</summary>

| Research field   | Benchmark / Evaluation | Case Study / Application | Other | Position / Vision | Survey / Review | System / Tool | Total |
|------------------|----:|----:|----:|----:|----:|----:|----:|
| Computer Science |  11 |  50 |   8 |  15 |  33 | 165 | 282 |
| Medicine         |   1 |  13 |   0 |   1 |   0 |  20 |  35 |
| Geography        |   0 |  28 |   1 |   0 |   0 |   5 |  34 |
| Engineering      |   0 |   5 |   0 |   0 |   0 |   7 |  12 |
| Geology          |   0 |   6 |   0 |   0 |   0 |   1 |   7 |
| Biology          |   0 |   1 |   0 |   0 |   0 |   6 |   7 |
| Other            |   0 |   3 |   0 |   1 |   0 |   1 |   5 |
| Social Sciences  |   0 |   4 |   0 |   0 |   0 |   1 |   5 |
| Physics          |   0 |   0 |   0 |   0 |   0 |   1 |   1 |
| Economics        |   0 |   0 |   0 |   0 |   0 |   1 |   1 |
| **Total**        | **12** | **110** | **9** | **17** | **33** | **208** | **389** |

</details>

<details>
<summary>Not open access only (90 papers)</summary>

| Research field   | Benchmark / Evaluation | Case Study / Application | Other | Position / Vision | Survey / Review | System / Tool | Total |
|------------------|----:|----:|----:|----:|----:|----:|----:|
| Computer Science |   4 |   7 |   1 |   2 |   3 |  40 |  57 |
| Geography        |   1 |   8 |   3 |   2 |   0 |   3 |  17 |
| Medicine         |   0 |   3 |   0 |   1 |   0 |   3 |   7 |
| Engineering      |   0 |   1 |   0 |   0 |   0 |   2 |   3 |
| Chemistry        |   0 |   0 |   0 |   0 |   0 |   2 |   2 |
| Physics          |   0 |   0 |   1 |   0 |   0 |   1 |   2 |
| Other            |   0 |   0 |   1 |   0 |   0 |   0 |   1 |
| Mathematics      |   0 |   0 |   0 |   0 |   0 |   1 |   1 |
| **Total**        | **5** | **19** | **6** | **5** | **3** | **52** | **90** |

</details>