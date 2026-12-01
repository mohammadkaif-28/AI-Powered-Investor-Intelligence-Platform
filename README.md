# AI-Powered Investor Intelligence Platform

![Investor intelligence dashboard showing financial metrics, company insights and the AI analyst chat](docs/images/dashboard.png)

Ask questions about a company's annual report and compare financial metrics across companies. The app retrieves report passages for financial Q&A and saves extracted figures to PostgreSQL for the dashboard. The included examples use the FY2024 reports from Apple, Microsoft and Tesla.

**Try a question:** “Why did Apple's Mac net sales increase in FY2024?” The [worked example](#example-answer-and-source) pairs an answer with the exact report passage. The current chat API returns answer text. A source filename is stored with each indexed passage, but the API does not yet expose citations to the reader.

## Architecture

```mermaid
flowchart TD
    A["Annual report PDF"] --> B["Markdown"]
    B --> C["Semantic chunks and embeddings"]
    C --> D["Azure AI Search index"]
    D --> E["Keyword retrieval for a question"]
    D --> F["Financial statement retrieval on upload"]
    E --> G["Azure OpenAI chat answer"]
    F --> H["Structured KPI extraction with Pydantic"]
    H --> I["PostgreSQL"]
    I --> J["Company comparison dashboard"]
```

1. **Ingest.** PyMuPDF4LLM converts the PDF to Markdown. LangChain splits it at changes in meaning. Each indexed chunk carries its text, embedding, company, fiscal year and source filename. The upload filename supplies the company and year, for example `2024_Apple.pdf`.
2. **Answer a question.** Azure AI Search runs a keyword query and returns up to 20 passages. Sending both company and year restricts the search to that company-year. Azure OpenAI receives the passages and the question, with instructions to acknowledge insufficient evidence.
3. **Populate the dashboard.** During ingestion, a separate retrieval step supplies financial statements to the extraction model. Its Pydantic schema covers revenue, net income, operating income, operating cash flow, total assets, total liabilities, risks and growth drivers. The dashboard reads the latest saved record for each company-year.

**Stack:** Python 3.12, FastAPI and Jinja2 for the API and dashboard, LangChain and PyMuPDF4LLM for ingestion, Azure OpenAI and Azure AI Search for Q&A, Pydantic for structured output, PostgreSQL for metrics, and Docker for local packaging.

## Design decisions

| Decision | Reason and trade-off |
| --- | --- |
| Semantic chunking | Annual reports often explain a figure in the sentences immediately after it. LangChain’s percentile-based semantic splitter can keep those sentences together when the topic continues. Fixed-size chunks are cheaper to produce and easier to bound. The evaluation below does not isolate the effect of chunking. |
| Keyword search with metadata filters | Labels such as “total net sales” and “operating income” provide terms to search for directly. Company and year filters narrow the candidate reports. This gives a simple baseline and avoids generating a query embedding for every question. The index stores vectors for later experiments. |
| Structured extraction plus a financial cross-check | Pydantic checks the response fields and types. For the manual check, the reference is the company's reported figure: match the line item, fiscal year, currency and scale. For example, Apple's FY2024 total net sales of 391,035 in a USD-millions table correspond to USD 391.035 billion. A schema-valid number can still come from the wrong column. |

## Evaluation

The manual review covered **40 questions** about Apple, Microsoft and Tesla. Each response was checked against the expected answer and, separately, against the passages supplied to the model.

| Measure | Result | What was checked |
| --- | ---: | --- |
| Answer correctness | 35/40 (87.5%) | Did the answer agree with the source report, including the year and unit where relevant? |
| Grounded answers | 36/40 (90%) | Did the retrieved passages support the answer's factual claims? |

Errors were traced to pages containing financial tables. For example, the Markdown conversion of a table may separate a value from its year or unit. A reviewer needs the row label and column heading to determine what that value represents.

**Retrieval hit rate.** The reported before/after figures are **67% and 85%**. The original query count, cutoff, hit labels and configuration change are undocumented, so the two percentages cannot yet be reproduced or attributed to a specific change.

**Repeatable check.** [The reference set](eval/questions.json) contains 40 newly assembled questions, expected answers and links to the supporting report lines. It is a separate set for future runs. To measure Hit@20, run each question with its company and year. Count one hit when at least one of the first 20 retrieved passages contains enough evidence for the expected answer. For a table lookup, that includes enough context to identify the metric, year and unit. Divide the number of hits by 40. Record the actual passages and generated answers for each run, and keep the questions, filters and cutoff fixed when comparing retrieval methods.

## Run locally

Start in the repository root. Both the Python and Docker options use the same external Azure and PostgreSQL services.

### 1. Configure the services

Copy the blank template and fill the new file with your own settings.

```powershell
Copy-Item .env.example .env
```

- **Azure OpenAI:** Set the resource endpoint, key, API version, and the deployment names for chat and embeddings. The search index expects embeddings with **1,536 dimensions**.
- **Azure AI Search:** Set the endpoint, index name and a key with permission to create or update the index, upload documents and search them. Startup creates or updates the index.
- **PostgreSQL:** Use a reachable TLS-enabled server. Set the host, port, database name, user and password. The app connects to the maintenance database `postgres` at startup. Either create the target database ahead of time with the app user as its owner, or give that user permission to create it. The app creates the `financial_metrics` table in the target database. When running Docker on Windows with PostgreSQL on the host, use `host.docker.internal` as the host.

### 2. Start the app

**Docker**

```sh
docker build -f dockerfile -t investor-intelligence .
docker run --rm -p 127.0.0.1:8000:8000 --env-file .env investor-intelligence
```

**Python on Windows**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Open the [dashboard](http://localhost:8000) or the [interactive API docs](http://localhost:8000/docs).

### 3. Ingest a report and ask a question

Upload `data/raw_pdfs/2024_Apple.pdf` through **Ingest Report** on the dashboard. To compare companies, also upload the Microsoft and Tesla PDFs. The API equivalent for Apple and a scoped question are shown below in PowerShell.

```powershell
curl.exe -F "file=@data/raw_pdfs/2024_Apple.pdf" http://localhost:8000/api/upload

$body = @{
    company = "Apple"
    year = 2024
    question = "Why did Mac net sales increase in FY2024?"
} | ConvertTo-Json

Invoke-RestMethod -Method Post -Uri http://localhost:8000/api/chat -ContentType "application/json" -Body $body
```

### Example answer and source

**Question:** Why did Apple's Mac net sales increase in FY2024?

**Reference answer:** Apple attributed the increase primarily to higher laptop sales.

**Supporting passage:** “Mac net sales increased during 2024 compared to 2023 due primarily to higher net sales of laptops.” [Apple FY2024 Form 10-K, Products and Services Performance](data/markdown/2024_Apple.md?plain=1#L376-L378)

This example quotes the checked-in report. A live run can use different wording. To inspect retrieval directly, use Azure AI Search's Search Explorer with the same question, the filter `company eq 'Apple' and year eq '2024'`, `top: 20`, and select `content,source_file`.

## Limitations and future work

- **Table-heavy pages.** Preserve column headings and units with each row, then rerun the table questions to see whether correctness improves.
- **Citations in chat.** Return the source filename and supporting excerpt with each answer. Page-level citations would also require retaining page metadata during ingestion.
- **Retrieval comparison.** Compare keyword, vector and hybrid retrieval on the same reference questions. Report hit counts, cutoff and examples of changed results.

## Acknowledgments

I built this project while following a YouTube tutorial and adapted some starter files from its companion GitHub repository. The sample financial data comes from the companies' own annual reports in [data/raw_pdfs](data/raw_pdfs).
