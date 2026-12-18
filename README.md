# ContextRAG — Enterprise Document Intelligence and Multimodal RAG Platform

ContextRAG is an AI-powered document intelligence platform that transforms unstructured documents, scanned files, images, and handwritten notes into searchable knowledge. It combines **Retrieval-Augmented Generation (RAG), Optical Character Recognition (OCR), hybrid search, document layout analysis, and Large Language Models (LLMs)** to generate context-aware answers with source citations.

The platform supports document ingestion, text and layout extraction, semantic indexing, hybrid retrieval, reranking, conversational memory, and streaming responses. It also supports internet-based information retrieval where configured.

The system is built around modular backend services, asynchronous processing, vector search, caching, and configurable LLM providers.

---

## Table of Contents

- [Live Applications](#live-applications)
- [Overview](#overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Document AI Ingestion Pipeline](#document-ai-ingestion-pipeline)
- [Retrieval-Augmented Generation Pipeline](#retrieval-augmented-generation-rag-pipeline)
- [Authentication and User Interface](#authentication-and-user-interface)
- [Performance Engineering and Benchmarks](#performance-engineering-and-benchmarks)
- [API Overview](#api-overview)
- [Installation and Local Development](#installation-and-local-development)
- [Production Deployment Considerations](#production-deployment-considerations)
- [Monitoring and Evaluation](#monitoring-and-evaluation)
- [Engineering Highlights](#engineering-highlights)
- [Configuration Checklist](#configuration-checklist)
- [Author](#author)
- [License](#license)

---

## Live Applications

| Version | Application |
|---|---|
| Live Application v1 | [Open Application](https://enterprise-rag-application-3.onrender.com) |
| Live Application v2 | [Open Application](https://enterprise-document-intelligence-rag-6.onrender.com) |
| Final Live Application | [Open Application](https://enterprise-document-intelligence-rag-1-lw2p.onrender.com) |

---

## Overview

ContextRAG is designed to make information stored in complex documents accessible through natural-language conversations.

Traditional document search often relies on keyword matching and basic text extraction. ContextRAG extends this process by combining document structure awareness, semantic search, lexical retrieval, reranking, and LLM-based answer generation.

### Core Capabilities

- Process digital PDFs, scanned documents, images, and handwritten notes.
- Extract text, tables, and document structure.
- Perform OCR and image preprocessing.
- Generate semantic and layout-aware document chunks.
- Index document representations in vector databases.
- Retrieve information using dense and sparse search.
- Combine retrieval results using Reciprocal Rank Fusion.
- Improve retrieval relevance using cross-encoder reranking.
- Generate context-grounded responses with document citations.
- Maintain conversational context across sessions.
- Stream LLM responses to the frontend.
- Support multiple configurable LLM providers.
- Provide enterprise administration and usage analytics.

---

## Key Features

### 1. Document Intelligence and Multimodal Ingestion

ContextRAG supports multiple document formats and processing techniques.

- Multi-format document ingestion: PDF, DOCX, XLSX, PPTX, HTML, CSV, JSON, and Markdown.
- Digital and scanned PDF processing.
- Image text extraction using OCR.
- Handwritten document recognition.
- Image preprocessing using OpenCV.
- Document layout analysis and reading-order reconstruction.
- Table, text, and figure-aware processing.
- Structure-aware and parent-child chunking.
- Metadata extraction and document versioning.
- Batch document ingestion and background processing.

### 2. Retrieval-Augmented Generation

The RAG pipeline retrieves relevant document context before generating an answer.

- End-to-end RAG pipeline.
- Dense vector retrieval.
- BM25 lexical retrieval.
- Hybrid search using Reciprocal Rank Fusion (RRF).
- Query rewriting and multi-query retrieval.
- Cross-encoder reranking.
- Parent-child retrieval.
- Context compression.
- Source-grounded answer generation.
- Document-level citations.
- Configurable retrieval pipeline.

### 3. Conversational AI

- Multi-session conversations.
- Conversation memory.
- Context-aware follow-up questions.
- Streaming LLM responses.
- Configurable LLM providers.
- Internet-based information retrieval where configured.
- Source references for retrieved information.

### 4. Authentication and Security

- JWT-based authentication.
- OAuth 2.0 integration.
- Role-Based Access Control (RBAC).
- Organization and workspace access management.
- Prompt-injection detection.
- Jailbreak detection.
- PII detection.
- Secure file-upload validation.
- API rate limiting.
- Audit logging.
- AES-256 encryption support.

### 5. Enterprise Administration

The platform includes an administrative dashboard for managing application operations.

**Dashboard modules:**

- User management.
- Organization management.
- Workspace management.
- Document management.
- Knowledge-base management.
- Prompt management.
- AI playground.
- Model management.
- Analytics dashboard.
- Security center.
- Audit logs.
- Background-job monitoring.
- Token-usage analytics.
- Cost analytics.
- System monitoring.
- API management.
- Settings management.

---

## Technology Stack

### Backend

| Technology | Purpose |
|---|---|
| Python | Core application and AI processing |
| FastAPI | Python API services |
| Uvicorn | ASGI application server |
| Node.js | JavaScript runtime |
| Express.js | Backend services |
| TypeScript | Type-safe application development |

### Frontend

| Technology | Purpose |
|---|---|
| React | Frontend application |
| TypeScript | Type-safe frontend development |
| Vite | Frontend development and build tooling |

### Databases and Storage

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational data storage |
| SQLite | Lightweight relational storage |
| Qdrant | Vector database |
| Redis | Caching and background-processing infrastructure |
| ChromaDB | Alternative vector storage |
| FAISS | Similarity search and vector indexing |

### AI and Document Processing

| Technology | Purpose |
|---|---|
| LangChain | LLM and retrieval orchestration |
| LangGraph | Stateful AI workflow orchestration |
| Sentence Transformers | Embedding generation |
| Hugging Face | Transformer models |
| PaddleOCR | Text extraction from images |
| OpenCV | Image preprocessing |
| PyMuPDF | PDF text extraction and rendering |
| Ollama | Local LLM inference |
| Groq API | Cloud LLM inference |
| Google Gemini API | LLM inference |
| OpenAI API | LLM integration |

### Background Processing and Infrastructure

| Technology | Purpose |
|---|---|
| Celery | Asynchronous background processing |
| Docker | Application containerization |
| Docker Compose | Multi-container orchestration |
| Nginx | Reverse proxy and web server |

### Observability and Evaluation

| Technology | Purpose |
|---|---|
| LangSmith | LLM tracing and observability |
| RAGAS | RAG evaluation |
| Structured Logging | Application monitoring |
| Token Usage Tracking | LLM consumption analytics |
| Latency Metrics | Performance monitoring |

---

## System Architecture

ContextRAG follows a modular architecture that separates document ingestion, indexing, retrieval, generation, and application management.

### 1. High-Level Architecture

<p align="center">
  <img src="https://github.com/user-attachments/assets/8cd103ef-5f13-4f19-8b4b-44a43de72eb2" width="100%" alt="ContextRAG High-Level System Architecture"/>
</p>

### 2. Detailed Architecture Overview

<p align="center">
  <img src="https://github.com/user-attachments/assets/5f7c2bef-7777-4e74-9450-436aa4915746" width="100%" alt="ContextRAG Detailed Architecture Overview"/>
</p>

### 3. Main Processing Layers

| Layer | Responsibility |
|---|---|
| Application Layer | Authentication, APIs, frontend, sessions, and user interaction |
| Ingestion Layer | File validation, document detection, text extraction, and OCR |
| Processing Layer | Layout analysis, reading-order reconstruction, and chunking |
| Indexing Layer | Embedding generation, metadata storage, and vector indexing |
| Retrieval Layer | Dense search, BM25, hybrid fusion, and reranking |
| Generation Layer | Context construction, LLM inference, and answer generation |
| Infrastructure Layer | Redis, databases, background workers, monitoring, and deployment |

---

## Document AI Ingestion Pipeline

ContextRAG uses different processing paths for digital and scanned documents.

### Document Processing Architecture

```text
                         DOCUMENT
                            |
                            v
                   Document Detection
                            |
                +-----------+-----------+
                |                       |
                v                       v
           Digital PDF              Scanned PDF
                |                       |
                v                       v
             PyMuPDF                 PyMuPDF
          Text Extraction          Image Rendering
                |                       |
                |                       v
                |                    OpenCV
                |                Image Preprocessing
                |                       |
                |                       v
                |                   PaddleOCR
                |                       |
                +-----------+-----------+
                            |
                            v
                      Layout Analysis
                            |
                  +---------+---------+
                  |         |         |
                  v         v         v
                 Text     Tables    Figures
                  |         |         |
                  +---------+---------+
                            |
                            v
                      Reading Order
                            |
                            v
                   Semantic and Layout
                        Chunking
                            |
                            v
                   Embedding Generation
                            |
                            v
                         Qdrant
                            |
                            v
                       RAG Retrieval
                            |
                            v
                           LLM
                            |
                            v
                    Answer and Citations
```

### Document Processing Steps

1. Detect the uploaded document format.
2. Identify whether PDF pages contain digital text or scanned content.
3. Extract digital text using PyMuPDF.
4. Render scanned pages into images.
5. Apply image preprocessing using OpenCV.
6. Extract text using PaddleOCR.
7. Analyze document layouts and identify content structures.
8. Reconstruct logical reading order.
9. Generate semantic and layout-aware chunks.
10. Generate embeddings for processed content.
11. Store embeddings and associated metadata in Qdrant.

---

## Retrieval-Augmented Generation (RAG) Pipeline

The RAG pipeline retrieves relevant document context before generating an answer.

### RAG Architecture

```text
                      Documents
                          |
                          v
                     Document Loader
                          |
                          v
                     Text Extraction
                          |
                          v
                        Chunking
                          |
                          v
                  Embedding Generation
                          |
                          v
                Vector Database Storage
                          |
                          v
                      User Query
                          |
                          v
                    Query Embedding
                          |
                          v
                   Dense Retrieval
                          |
                          v
                   BM25 Retrieval
                          |
                          v
              Hybrid Search using RRF
                          |
                          v
                 Cross-Encoder Reranking
                          |
                          v
                 Top-K Relevant Chunks
                          |
                          v
                    Prompt Builder
                          |
                          v
                          LLM
                          |
                          v
                   Answer Generation
                          |
                          v
                  Citations and Response
```

### Query Processing Workflow

1. The user submits a question through the chat interface.
2. The query is transformed into an embedding.
3. Dense retrieval searches for semantically similar passages.
4. BM25 retrieves keyword-relevant passages.
5. Reciprocal Rank Fusion combines the retrieval rankings.
6. A reranker improves the ordering of relevant results.
7. The context builder prepares the final prompt.
8. The selected LLM generates a context-grounded response.
9. The application streams the answer and displays source citations.

### Retrieval Components

| Component | Responsibility |
|---|---|
| Dense Retrieval | Finds semantically similar document passages |
| BM25 | Retrieves keyword-relevant passages |
| Reciprocal Rank Fusion | Combines rankings from different retrieval systems |
| Cross-Encoder Reranking | Improves the ordering of retrieved documents |
| Context Builder | Constructs the final context for the LLM |
| LLM | Generates an answer using retrieved context |
| Citation Generator | Connects answers with their source documents |

---

## Authentication and User Interface

The application provides authentication interfaces, conversational AI, and document interaction capabilities.

### 1. User Authentication

<p align="center">
  <img src="https://github.com/user-attachments/assets/56e0b19b-a696-4778-9289-11e802604c88" width="85%" alt="Primary Authentication Interface"/>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/9156e91d-ac35-41f2-9d6d-d1d74532aa48" width="100%" alt="Authentication Interface 2"/>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/ebeb36b2-cd29-4293-ba39-15849b9eb52e" width="100%" alt="Authentication Interface 3"/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/b6a4299a-b0da-4213-bc3d-3debec242661" width="100%" alt="Authentication Interface 4"/>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/5eec4c82-e9a8-481f-a87e-5d03dd874faf" width="100%" alt="Authentication Interface 5"/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/284869ca-ac98-4ca8-b982-ea832074c668" width="100%" alt="Authentication Interface 6"/>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/ab64f57a-996e-4bac-a71a-7ddfe57f9eb6" width="100%" alt="Authentication Interface 7"/>
    </td>
  </tr>
</table>

### 2. AI Chat Interface

The conversational interface allows users to interact with their documents through natural-language questions and context-aware responses.

<p align="center">
  <img src="https://github.com/user-attachments/assets/74926251-6d60-4a8e-ba88-549e8c0f7f2c" width="90%" alt="AI Chat Interface 1"/>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/cc2e566b-9252-44f4-91a1-97ef31923e00" width="100%" alt="AI Chat Interface 2"/>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/7ba60784-5d2c-4c3a-a1c8-7bc23da11b7c" width="100%" alt="AI Chat Interface 3"/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/77e4a9aa-917b-4140-b0ae-56fe84d49f20" width="100%" alt="AI Chat Interface 4"/>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/52c4abaa-0fe9-45bb-9784-ea3460a2684b" width="100%" alt="AI Chat Interface 5"/>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/3bd1d94b-3c1f-4195-9669-fcde1539d02d" width="100%" alt="AI Chat Interface 6"/>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/741d29d8-fecd-4566-8edf-a578e421ef53" width="100%" alt="AI Chat Interface 7"/>
    </td>
  </tr>
</table>

---

## Performance Engineering and Benchmarks

The following figures are from the project's reported benchmark and optimization runs. They represent specific component, endpoint, and provider measurements rather than a single end-to-end RAG benchmark.

### 1. Storage Blocking Optimization

**Problem:** The admin health-check path synchronously read and parsed a 100.2 MB `db.json` file using `fs.readFileSync()` and `JSON.parse()`. The reported operation took 7,607 ms and blocked the Node.js event loop.

**Optimization:** Replaced the full-file read and parse in that check with `fs.statSync(DB_FILE)` against the in-memory database singleton.

| Metric | Before | After | Reported Improvement |
|---|---:|---:|---:|
| Storage monitoring check | 7,607 ms | 1 ms | Approximately 7,600× faster |

This optimization applies to the storage monitoring check; it does not mean that every database read or write takes 1 ms.

### 2. Retrieval and Caching Optimization

| Pipeline Operation | Before / Uncached | Optimized / Cached | Optimization |
|---|---:|---:|---|
| Storage monitoring check | 7,607 ms | 1 ms | In-memory metadata check |
| BM25 retrieval scoring | 120–180 ms | 15–30 ms | Query-term pre-filtering |
| Dense query embedding | 120–250 ms | Reported 0 ms on cache hit | In-memory LRU cache |
| Groq LLM generation | 1,800–4,500 ms (previous CPU Ollama setup) | 350–500 ms | Provider routing to Groq |
| Repeated / cached RAG query | 1,500–3,500 ms | Below 5 ms | Redis response cache |

**Redis caching:** Repeated or semantically equivalent requests can use cached responses instead of repeating the full embedding, retrieval, and generation workflow. Reported cache latency depends on a warm cache hit.

### 3. Express Endpoint Concurrency Benchmark

The following load test measures the Express identity endpoint, including request routing, authentication, and response handling. It is not a measurement of full document ingestion or end-to-end RAG throughput.

| Concurrent Streams | Requests | Success Rate | Mean Latency | P95 Latency | P99 Latency | Throughput |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 20 | 100% | 5.51 ms | 62.34 ms | 62.34 ms | 180 req/s |
| 5 | 100 | 100% | 4.10 ms | 6.25 ms | 7.84 ms | 1,182 req/s |
| 10 | 200 | 100% | 2.24 ms | 7.70 ms | 8.63 ms | 4,060 req/s |
| 25 | 500 | 100% | 5.16 ms | 16.38 ms | 21.03 ms | 4,801 req/s |
| 50 | 1,000 | 100% | 2.33 ms | 4.88 ms | 6.71 ms | 20,947 req/s |

### 4. Multimodal OCR and Handwriting Evaluation

The reported OCR evaluation contains 100 samples: 50 printed images and 50 handwritten notes.

| Category | Samples | CER | WER | Exact Match |
|---|---:|---:|---:|---:|
| Printed Images — Raw OCR | 50 | 0.97% | 2.00% | 45/50 (90%) |
| Printed Images — Preprocessed | 50 | 0.00% | 0.00% | 50/50 (100%) |
| Handwritten Notes — Raw OCR | 50 | 0.57% | 4.00% | 25/50 (50%) |
| Handwritten Notes — Preprocessed | 50 | 0.68% | 0.50% | 47/50 (94%) |

**Results:**

- Printed-image preprocessing improved exact match from 90% to 100%.
- Handwriting preprocessing improved exact match from 50% to 94%.
- Handwritten WER decreased from 4.00% to 0.50%.
- Handwritten CER increased slightly from 0.57% to 0.68%; therefore, not every OCR metric improved.

CER measures character-level errors, while WER measures word-level errors. Exact match measures the proportion of samples whose complete extracted text matches the reference.

### 5. LLM Provider Performance

The project uses configurable inference providers.

| Provider | Model | Reported TTFT | Reported Total Response | P99 | Output Throughput |
|---|---|---:|---:|---:|---:|
| Groq | `openai/gpt-oss-120b` | 280 ms | 616 ms | 780 ms | ~145 tokens/s |
| Google Gemini | `gemini-3-flash-preview` | 410 ms | 1,605 ms | 1,890 ms | ~92 tokens/s |
| Ollama | `llama3:latest` | 320 ms | 657 ms | 840 ms | Not reported |

These are reported provider measurements. Prompt size, output-token count, iteration count, network conditions, and warm-up procedure were not specified in the benchmark summary, so the values should not be treated as a controlled provider comparison.

---

## API Overview

The following are example endpoints documented for the project. Confirm the actual route prefixes and request schemas in the running API documentation.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/documents/upload` | Upload a document |
| POST | `/chat/query` | Submit a question |

### 1. Health Check

```http
GET /health
```

### 2. Upload Document

```http
POST /documents/upload
```

### 3. Ask a Question

```http
POST /chat/query
Content-Type: application/json
```

**Example Request:**

```json
{
  "question": "What is FastAPI?"
}
```

**Example Response:**

```json
{
  "answer": "FastAPI is a modern Python web framework designed for building high-performance APIs."
}
```

For the complete endpoint list, request schemas, and interactive testing, use the FastAPI Swagger interface after starting the backend.

```text
http://127.0.0.1:8000/docs
```

---

## Installation and Local Development

### Prerequisites

Install the following tools before starting:

- Python 3.11+
- Node.js and npm
- Git
- Docker Desktop (for containerized dependencies)
- Ollama (if using local LLM inference)

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-folder>
```

### 2. Create a Python Virtual Environment

```bash
python -m venv .venv
```

**Windows:**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux or macOS:**

```bash
source .venv/bin/activate
```

### 3. Install Python Dependencies

Use the requirements file belonging to the Python backend.

```bash
pip install -r requirements.txt
```

If the Python service has its own requirements file in a subdirectory, execute the command from that service directory.

### 4. Install Node.js Dependencies

From the directory containing `package.json`:

```bash
npm install
```

### 5. Configure Environment Variables

Create local `.env` files based on the configuration required by the application.

Example configuration categories:

```env
# LLM provider configuration
LLM_PROVIDER=groq

# Provider API credentials
GROQ_API_KEY=
GEMINI_API_KEY=

# Local model configuration
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3:latest

# Database and cache configuration
DATABASE_URL=
REDIS_URL=redis://localhost:6379
QDRANT_URL=http://localhost:6333
```

These are illustrative settings. Use the exact variable names expected by your current backend configuration.

Never commit real API keys, credentials, or production secrets to GitHub.

### 6. Start Infrastructure

If your repository contains a Docker Compose configuration:

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

View container logs:

```bash
docker compose logs -f
```

### 7. Start the Python Backend

From the Python service directory:

```bash
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 8. Start the Main Application

From the directory containing the relevant `package.json`:

```bash
npm run dev
```

Check the available project scripts before starting separate frontend, backend, or worker processes:

```bash
npm run
```

### 9. Start Background Workers

If the project uses Celery, start the worker using the actual Celery application module configured in the repository:

```bash
celery -A <celery_application_module> worker --loglevel=info --pool=solo
```

The module path is project-specific and should be taken from the worker configuration.

### 10. Access the Application

Open the frontend URL printed by the development server.

For FastAPI documentation:

```text
http://127.0.0.1:8000/docs
```

---

## Production Deployment Considerations

The project includes Docker, Redis, background processing, API services, and reverse-proxy components. For a production deployment, configure and test the following operational controls for the target environment.

### Application and Infrastructure

- Run application services in containers.
- Use a reverse proxy such as Nginx.
- Keep secrets in environment variables or a dedicated secrets manager.
- Use persistent storage for database and uploaded-document data.
- Configure database backups and restore procedures.
- Configure Redis persistence or recovery according to its role.
- Use health and readiness checks.
- Configure resource limits for containers.
- Run application processes with least-privilege permissions.

### Security

- Enforce authentication and authorization on protected routes.
- Validate uploaded file types, sizes, and content.
- Restrict cross-origin access to trusted origins.
- Apply API rate limits.
- Protect internal services from SSRF.
- Avoid logging credentials, tokens, and sensitive document content.
- Rotate secrets and signing keys.
- Review tenant isolation and workspace-level access boundaries.

### Reliability and Observability

- Use structured application logs.
- Track API latency and error rates.
- Monitor background-job failures and retries.
- Monitor Redis, database, and Qdrant health.
- Track LLM usage and provider failures.
- Configure timeouts and bounded retries.
- Test backup restoration and service recovery.
- Run load tests against the complete document-to-answer workflow before making end-to-end capacity claims.

---

## Monitoring and Evaluation

### 1. Monitoring

The project includes or integrates monitoring capabilities for:

- Request logging.
- Token-usage tracking.
- Prompt and response tracking.
- Response latency.
- Retrieval latency.
- Background-job monitoring.
- Error monitoring.
- LangSmith tracing.

### 2. RAG Evaluation Metrics

The retrieval and generation pipeline can be evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| Faithfulness | Measures whether generated answers are supported by retrieved context |
| Context Precision | Evaluates the relevance of retrieved context |
| Context Recall | Evaluates how much relevant context is retrieved |
| Answer Relevancy | Measures how relevant the answer is to the question |
| Retrieval Precision | Measures the proportion of retrieved results that are relevant |
| Retrieval Recall | Measures the proportion of relevant results successfully retrieved |
| MRR | Evaluates the ranking position of relevant results |
| nDCG | Evaluates ranking quality using graded relevance |
| Hallucination Analysis | Identifies unsupported generated statements |

Evaluation scores depend on the dataset, ground-truth annotations, and evaluation configuration.

---

## Engineering Highlights

The implementation demonstrates several practical backend and AI engineering concepts.

1. **Document Processing:** Separate extraction paths for digital PDFs and scanned documents.
2. **Hybrid Retrieval:** Combines dense vector search with BM25 lexical search.
3. **Ranking Optimization:** Uses Reciprocal Rank Fusion and reranking to improve retrieval ordering.
4. **Caching:** Uses Redis and in-memory caching to reduce repeated computation.
5. **Asynchronous Processing:** Uses background workers for long-running operations where configured.
6. **LLM Provider Routing:** Supports cloud and local inference providers.
7. **Streaming:** Sends generated responses incrementally.
8. **Access Control:** Organizes authentication and role-based access.
9. **Performance Engineering:** Reduces synchronous blocking and unnecessary retrieval work.
10. **Observability:** Tracks application and AI pipeline behavior.

---

## Configuration Checklist

Before deploying a fresh environment, verify the following:

- [ ] Configure all required environment variables.
- [ ] Confirm database connectivity.
- [ ] Ensure Qdrant collections and embedding dimensions match the configured embedding model.
- [ ] Verify Redis connectivity.
- [ ] Confirm background workers use the correct queue configuration.
- [ ] Download required local models if using Ollama.
- [ ] Confirm the frontend API base URL points to the correct backend.
- [ ] Test document upload and processing.
- [ ] Verify semantic and hybrid retrieval.
- [ ] Test answer generation and source citations.
- [ ] Verify streaming responses.
- [ ] Check background-job processing and retries.
- [ ] Confirm monitoring and logging are operational.

---

## Author

**Rohit Kumar**

Computer Science and Engineering  
IIIT Nagpur

**Areas of Interest**

- Backend Engineering
- Distributed Systems
- Document Intelligence
- Retrieval-Augmented Generation
- Vector Search
- AI Application Development
- Scalable API Design

**Connect with me:**

- GitHub: [rohi5431](https://github.com/rohi5431)
- LinkedIn: [Rohit Kumar](https://www.linkedin.com/in/rohit-kumar-3707382a2/)
- Email: [rohitk60316@gmail.com](mailto:rohitk60316@gmail.com)

---

## License

Add a license file to the repository if you intend to distribute or reuse the project under an open-source license.
