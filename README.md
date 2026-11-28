# AI-Powered Investor Intelligence Platform

<img width="1906" height="945" alt="RAGproject" src="https://github.com/user-attachments/assets/5024af81-e07e-47ed-a4ab-a40c439522f2" />

Upload annual reports, compare company financial metrics on a dashboard, and ask questions about a selected company's report. The FastAPI app uses Azure AI Search to retrieve report passages, Azure OpenAI to extract insights and answer questions, and PostgreSQL to store the results.

## Prerequisites

* Python 3.12+
* UV Package Manager

## Setup

### 1. Install UV

#### Windows

```bash
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

#### macOS/Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Verify installation:

```bash
uv --version
```

---

### 2. Create Virtual Environment

```bash
uv venv
```

---

### 3. Activate Virtual Environment

#### Windows

```bash
.venv\Scripts\activate
```

#### macOS/Linux

```bash
source .venv/bin/activate
```

---

### 4. Install Dependencies

```bash
uv pip install -r requirements.txt
```

---

### 5. Configure Environment Variables

Create a `.env` file and configure all required environment variables before running the application.

---

### 6. Run the Application

```bash
python app.py
```

### Run locally with Docker

With Docker running and the same `.env` file configured, run the following commands from the project root.

```bash
docker build -f dockerfile -t investor-intelligence .
docker run --rm -p 127.0.0.1:8000:8000 --env-file .env investor-intelligence
```

Open the dashboard at `http://localhost:8000`. The container needs network access to the configured Azure services and PostgreSQL database.

---

## Project Features

* Annual Report Upload & Processing
* KPI Extraction using Azure OpenAI
* Azure AI Search Integration
* Semantic chunking and text-based retrieval of report passages
* RAG-based Chatbot
* PostgreSQL KPI Storage
* Investor Insights Dashboard

---

## Technology Stack

### Backend

* FastAPI
* Python 3.12

### AI Services

* Azure OpenAI
* Azure AI Search

### Database

* Azure PostgreSQL

### Local containerization

* Docker

### Package Management

* UV

---

## Notes

* Ensure all Azure resources are configured before running the application.
* Verify that PostgreSQL firewall rules allow access from the application.
* Store secrets in environment variables and never commit `.env` files to source control.
