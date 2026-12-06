# TCS Annual Report - RAG-Based Financial Analysis Chatbot

A Flask API that retrieves relevant passages from a locally indexed TCS annual
report and can use OpenAI to generate an answer grounded in those passages.
Without an OpenAI API key, the API returns the matching document excerpts.

## Workflow Diagram

```mermaid
flowchart LR
    A[PDF: documents/tcs.pdf] --> B[batchjob.py]
    B --> C[Chunking + Embeddings]
    C --> D[FAISS Vector Store\nfaiss_index]

    U[User / Client] --> E[Flask API\napp.py /tcs]
    E --> F[Similarity Search in FAISS]
    D --> F
    F --> G[Relevant Chunks]
    G --> H[Prompt + Context]
    H --> I[OpenAI API]
    I --> J[Grounded Answer]
    J --> E
    E --> K[JSON Response]
```

This workflow shows the offline indexing step and the online query path:
- The annual report PDF is processed by `batchjob.py` to build the local FAISS index.
- When a user asks a question, the Flask API searches the indexed passages for the most relevant chunks.
- The matched chunks are combined with the question into a prompt and sent to the OpenAI model.
- The response is returned to the client as JSON.

## Requirements

- Python 3.10 or later
- A TCS annual report PDF that you are permitted to use
- An OpenAI API key for generated answers (optional)

## Setup

Run these commands from the project directory in PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Place the PDF at `documents/tcs.pdf`, then build the local FAISS index:

```powershell
python batchjob.py
```

The PDF and generated index are intentionally excluded from Git. Obtain and
place the report locally before building the index.

## Run the API

Optionally set your OpenAI API key and model in the environment. Do not commit
API keys or other secrets.

```powershell
$env:OPENAI_API_KEY = "your-api-key"
python app.py
```

The service listens on `http://127.0.0.1:5000`. Send a `POST` request to
`/tcs` with a JSON body:

```json
{
  "question": "What was TCS's revenue?"
}
```

The response includes `response` and `response_con`; `answer_type` indicates
whether it is an AI-generated answer or document excerpts. The API also accepts
`tcs_question` in place of `question`. A `GET /tcs?question=...` request is
supported as well.
