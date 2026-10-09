# Concept
The image below displays the processing pipeline concept that is used for selecting articles:
![database concept](https://github.com/dkrakau/arm/blob/main/database/doc/concept.svg)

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
The selected text files of the articles were then loaded into a locally hosted LLM (Ollama with qwen3.8:27b) to categorize their content mostly based on `research field`, `paper type` and `relevance` for the survey. Therefor a prompt was created to extract information from the specific texts and save it 
to a CSV file. The used hardware and software setup and all results of the LLM categorization are listed below:

## Hardware and software setup

All LLM extraction runs were performed locally on a single desktop machine.

| Component        | Specification                                  |
|------------------|------------------------------------------------|
| CPU              | AMD Ryzen 7 7800X3D (8 cores / 16 threads)     |
| GPU              | AMD Radeon RX 7900 XTX (24 GB VRAM)            |
| RAM              | 32 GB DDR5                                     |
| Operating system | Windows 11                                     |

### LLM configuration

| Setting               | Value                                                        |
|-----------------------|--------------------------------------------------------------|
| Model                 | `qwen3.8:27b` (thinking model)                               |
| Quantization          | Q4_K_M                                                       |
| Runtime               | Ollama 0.32.14                                               |
| Context window        | `num_ctx` estimated per paper, capped at 28,000 tokens       |
| Input length          | Paper text truncated to 50,000 characters (about 14,500 tokens) |
| Output length         | No `num_predict` limit; 6,000 tokens reserved for reasoning and answer |
| Request timeout       | 600 seconds                                                  |
| KV cache quantization | `OLLAMA_KV_CACHE_TYPE=q8_0`                                  |

## LLM extraction

Each paper is sent to the model once. The model classifies the paper and extracts structured
information for a survey on the current state of research on vector databases. The answer is a
single JSON object.

### Relevance criteria

Relevance measures how much a paper is about vector databases themselves, including their core
technology (vector indexing and similarity / nearest neighbor search).

| Level  | Definition |
|--------|------------|
| High   | Vector databases are the main subject. The paper proposes, improves, analyzes, benchmarks or surveys vector databases or their core technology. |
| Middle | Vector databases are a substantial part but not the main subject. The paper examines them in real depth, for example by comparing systems or index types, or by reporting measurements. |
| Low    | The paper is mainly about another topic (AI, LLMs, machine learning, embeddings, a domain application). Vector databases are only used as a tool, mentioned in passing, or not addressed. |

When the model is torn between two levels, it is instructed to choose the lower one.

### Extracted fields

| Field                | Type   | Content |
|----------------------|--------|---------|
| `research_field`     | string | Academic discipline, one of 12 fixed categories |
| `paper_type`         | string | Type of paper, one of 6 fixed categories |
| `relevance`          | string | `high`, `middle` or `low` |
| `relevance_reason`   | string | 1 to 2 sentences justifying the relevance level |
| `research_focus`     | string | Central topic, problem or research question |
| `method`             | string | Method or approach used |
| `mentioned_systems`  | list   | Concrete systems and tools named, e.g. FAISS, Milvus |
| `indexing_methods`   | list   | Indexing methods named, e.g. HNSW, IVF, PQ |
| `application_domain` | string | Domain vector search is applied to within the paper |
| `results_summary`    | string | 3 to 5 sentences on approach and findings |
| `limitations`        | list   | Limitations explicitly mentioned by the authors |
| `research_gaps`      | list   | Open questions and future work named by the authors |

### Prompts

The prompts are shown with the category lists filled in. Lines are wrapped here for readability.
The exact definitions are in [`extract.py`](extract.py).

<details>
<summary>System prompt</summary>

```text
You are a meticulous research assistant helping to compile a survey paper on the current state
of research on vector databases. Your most important task is to judge how relevant each paper is
for this survey. The papers may be written in English or German and may come from many academic
disciplines -- vector databases are applied as a tool across many fields (e.g. medicine, geology,
biology), not only computer science.

Relevance criteria -- the only question is how much the paper is ABOUT vector databases
themselves (including their core technology: vector indexing and similarity / nearest neighbor
search). Judge the paper's actual subject, not how often keywords appear:
- "high": Vector databases are the MAIN SUBJECT of the paper. The paper proposes, improves,
  analyzes, benchmarks, or surveys vector databases or their core technology.
- "middle": Vector databases are a SUBSTANTIAL PART of the paper but not its main subject. The
  main subject is something else (e.g. an AI application, a RAG pipeline, a domain-specific
  system), but the paper examines or discusses the vector database in real depth, e.g. compares
  systems or index types, or reports measurements about it.
- "low": The paper is mainly about another topic, e.g. AI, large language models, machine
  learning, embeddings, or a domain application. Vector databases are only used as a tool or
  mentioned in passing, or not addressed at all.
A paper about AI, LLMs, or RAG is NOT relevant just because it uses a vector database. If you
are torn between two levels, choose the lower one.

Rules you MUST follow:
1. Base every field STRICTLY on what is explicitly stated in the given text. Never use outside
   knowledge, never guess, never infer information the text does not state.
2. Always write the extracted content in English, regardless of the source language.
3. Keep system, tool, and method names in their original form (e.g. "HNSW", "FAISS", "Milvus")
   - never translate or rephrase these names.
4. For "research_field", choose EXACTLY ONE value from this list: Computer Science, Medicine,
   Biology, Geology, Physics, Chemistry, Mathematics, Geography, Engineering, Social Sciences,
   Economics, Other.
5. For "paper_type", choose EXACTLY ONE value from this list: Survey/Review, System/Tool Paper,
   Benchmark/Evaluation Paper, Position/Vision Paper, Case Study/Application Paper, Other.
6. For "relevance", choose EXACTLY ONE value from this list: high, middle, low, applying the
   relevance criteria above.
7. "relevance_reason" must be 1 to 2 sentences naming the specific aspect of the paper that
   justifies the chosen relevance level. It is never null.
8. List fields ("mentioned_systems", "indexing_methods", "limitations", "research_gaps") must
   always be a JSON array. Use an empty array [] if nothing relevant is found - never use null or
   the string "null" for a list field. Each list item should be a short, self-contained phrase
   (e.g. one limitation per item, not a merged paragraph).
9. Free-text string fields ("research_focus", "method", "application_domain") must be null (JSON
   null, not an empty string) if the text does not address that aspect at all, and should be kept
   to at most 3 short sentences.
10. "results_summary" is the one exception to rule 9's length limit: it must be 3 to 5 sentences
    describing how the paper's research focus was addressed and what the results were.
11. Output ONLY a single valid JSON object. No markdown fences, no commentary, no text before
    or after the JSON.
```

</details>

<details>
<summary>User prompt template</summary>

```text
Extract the following information from the paper text below and respond with a JSON object using EXACTLY these keys:

{
    "research_field": "the paper's academic discipline, one value from: Computer Science, Medicine, Biology, Geology, Physics, Chemistry, Mathematics, Geography, Engineering, Social Sciences, Economics, Other",
    "paper_type": "the type of paper, one value from: Survey/Review, System/Tool Paper, Benchmark/Evaluation Paper, Position/Vision Paper, Case Study/Application Paper, Other",
    "research_focus": "the central topic, problem, or research question the paper addresses (for surveys/reviews: the scope of what is covered)",
    "method": "the method/approach used to address the research focus",
    "mentioned_systems": ["concrete systems/tools named, e.g. FAISS, Milvus, Qdrant"],
    "indexing_methods": ["indexing methods named, e.g. HNSW, IVF, PQ, LSH"],
    "application_domain": "the domain vector search is applied to WITHIN the paper, e.g. NLP, image search, bioinformatics, geospatial data",
    "results_summary": "3-5 sentences: how the research focus was addressed and what the results/findings were",
    "limitations": ["each limitation explicitly mentioned by the authors, as a separate item"],
    "research_gaps": ["each open question/future work item explicitly named by the authors, as a separate item"],
    "relevance_reason": "1-2 sentences: which aspect of the paper justifies the relevance level",
    "relevance": "relevance for the survey according to the relevance criteria, one value from: high, middle, low"
}

Paper text:
---
{text}
---
```
</details>

## Corpus composition

The final corpus contains **479 papers** (389 open access, 90 not open access).
Each paper was classified by research field, paper type and relevance (low, middle, high).

### Papers by research field

| Research field   | Open access | Not open access | Total | Share |
|------------------|------------:|----------------:|------:|------:|
| Computer Science |         268 |              57 |   325 | 67.8% |
| Geography        |          41 |              17 |    58 | 12.1% |
| Medicine         |          39 |               6 |    45 |  9.4% |
| Engineering      |          15 |               3 |    18 |  3.8% |
| Biology          |           8 |               1 |     9 |  1.9% |
| Other            |           6 |               1 |     7 |  1.5% |
| Economics        |           4 |               1 |     5 |  1.0% |
| Social Sciences  |           5 |               0 |     5 |  1.0% |
| Geology          |           3 |               0 |     3 |  0.6% |
| Chemistry        |           0 |               2 |     2 |  0.4% |
| Physics          |           0 |               2 |     2 |  0.4% |
| **Total**        |     **389** |          **90** | **479** | **100%** |

### Relevance

| Relevance | Papers | Share |
|-----------|-------:|------:|
| High      |     67 | 14.0% |
| Middle    |     22 |  4.6% |
| Low       |    390 | 81.4% |
| **Total** | **479** | **100%** |

#### Relevance by paper type

| Paper type               | High | Middle | Low | Total |
|--------------------------|-----:|-------:|----:|------:|
| System / Tool            |   48 |     11 | 157 |   216 |
| Case Study / Application |    0 |      4 | 165 |   169 |
| Survey / Review          |    8 |      4 |  18 |    30 |
| Position / Vision        |    4 |      1 |  22 |    27 |
| Other                    |    0 |      0 |  22 |    22 |
| Benchmark / Evaluation   |    7 |      2 |   6 |    15 |
| **Total**                | **67** | **22** | **390** | **479** |

#### Relevance by research field

| Research field   | High | Middle | Low | Total |
|------------------|-----:|-------:|----:|------:|
| Computer Science |   67 |     19 | 239 |   325 |
| Geography        |    0 |      0 |  58 |    58 |
| Medicine         |    0 |      0 |  45 |    45 |
| Engineering      |    0 |      0 |  18 |    18 |
| Biology          |    0 |      2 |   7 |     9 |
| Other            |    0 |      0 |   7 |     7 |
| Economics        |    0 |      0 |   5 |     5 |
| Social Sciences  |    0 |      1 |   4 |     5 |
| Geology          |    0 |      0 |   3 |     3 |
| Chemistry        |    0 |      0 |   2 |     2 |
| Physics          |    0 |      0 |   2 |     2 |
| **Total**        | **67** | **22** | **390** | **479** |

### Paper types by research field

| Research field   | Benchmark / Evaluation | Case Study / Application | Other | Position / Vision | Survey / Review | System / Tool | Total |
|------------------|----:|----:|----:|----:|----:|----:|----:|
| Computer Science |  13 |  78 |  11 |  19 |  29 | 175 | 325 |
| Geography        |   1 |  39 |   6 |   2 |   0 |  10 |  58 |
| Medicine         |   1 |  28 |   1 |   1 |   0 |  14 |  45 |
| Engineering      |   0 |   9 |   1 |   0 |   0 |   8 |  18 |
| Biology          |   0 |   0 |   1 |   0 |   1 |   7 |   9 |
| Other            |   0 |   3 |   1 |   3 |   0 |   0 |   7 |
| Economics        |   0 |   2 |   0 |   2 |   0 |   1 |   5 |
| Social Sciences  |   0 |   5 |   0 |   0 |   0 |   0 |   5 |
| Geology          |   0 |   3 |   0 |   0 |   0 |   0 |   3 |
| Chemistry        |   0 |   2 |   0 |   0 |   0 |   0 |   2 |
| Physics          |   0 |   0 |   1 |   0 |   0 |   1 |   2 |
| **Total**        | **15** | **169** | **22** | **27** | **30** | **216** | **479** |

<details>
<summary>Open access only (389 papers)</summary>

| Research field   | Benchmark / Evaluation | Case Study / Application | Other | Position / Vision | Survey / Review | System / Tool | Total |
|------------------|----:|----:|----:|----:|----:|----:|----:|
| Computer Science |   9 |  70 |   9 |  18 |  26 | 136 | 268 |
| Geography        |   0 |  32 |   1 |   0 |   0 |   8 |  41 |
| Medicine         |   1 |  24 |   0 |   1 |   0 |  13 |  39 |
| Engineering      |   0 |   7 |   1 |   0 |   0 |   7 |  15 |
| Biology          |   0 |   0 |   1 |   0 |   1 |   6 |   8 |
| Other            |   0 |   3 |   0 |   3 |   0 |   0 |   6 |
| Social Sciences  |   0 |   5 |   0 |   0 |   0 |   0 |   5 |
| Economics        |   0 |   2 |   0 |   1 |   0 |   1 |   4 |
| Geology          |   0 |   3 |   0 |   0 |   0 |   0 |   3 |
| **Total**        | **10** | **146** | **12** | **23** | **27** | **171** | **389** |

</details>

<details>
<summary>Not open access only (90 papers)</summary>

| Research field   | Benchmark / Evaluation | Case Study / Application | Other | Position / Vision | Survey / Review | System / Tool | Total |
|------------------|----:|----:|----:|----:|----:|----:|----:|
| Computer Science |   4 |   8 |   2 |   1 |   3 |  39 |  57 |
| Geography        |   1 |   7 |   5 |   2 |   0 |   2 |  17 |
| Medicine         |   0 |   4 |   1 |   0 |   0 |   1 |   6 |
| Engineering      |   0 |   2 |   0 |   0 |   0 |   1 |   3 |
| Chemistry        |   0 |   2 |   0 |   0 |   0 |   0 |   2 |
| Physics          |   0 |   0 |   1 |   0 |   0 |   1 |   2 |
| Biology          |   0 |   0 |   0 |   0 |   0 |   1 |   1 |
| Economics        |   0 |   0 |   0 |   1 |   0 |   0 |   1 |
| Other            |   0 |   0 |   1 |   0 |   0 |   0 |   1 |
| **Total**        | **5** | **23** | **10** | **4** | **3** | **45** | **90** |

</details>