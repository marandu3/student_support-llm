# 🎓 UDSM Student Support Assistant

A full-stack AI-powered student support system for the **University of Dar es Salaam (UDSM)**. The application allows students to ask questions about university regulations, academic calendars, admission requirements, examination rules, and other university documents through a modern React frontend backed by a FastAPI REST API and a locally hosted Large Language Model (LLM).

The system uses **Retrieval-Augmented Generation (RAG)** to provide accurate, document-based responses by combining semantic search with a local **Ollama** language model.

---

## Repository

```text
https://github.com/marandu3/student_support-llm.git
```

---

# Project Structure

```
student_support-llm/
│
├── frontend/          # React + TypeScript + Vite application
├── backend/           # FastAPI + Ollama + RAG API
└── README.md
```

---

# Technologies Used

## Frontend

- React
- TypeScript
- Vite
- React Router
- Axios
- CSS

## Backend

- FastAPI
- Python 3.12
- Ollama (Phi-3)
- FAISS
- Sentence Transformers
- PyTorch
- Pydantic

---

# Frontend

The frontend provides a responsive user interface where users can:

- Register and log in
- Chat with the AI assistant
- Upload documents
- View conversation history
- Submit feedback
- Receive streamed AI responses

---

## Prerequisites

Before running the frontend, install:

- Node.js (v18 or newer recommended)
- npm

Verify installation:

```bash
node -v
npm -v
```

---

## Frontend Installation

Clone the repository:

```bash
git clone https://github.com/marandu3/student_support-llm.git
```

Navigate to the frontend directory:

```bash
cd student_support-llm/frontend
```

Install dependencies:

```bash
npm install
```

---

## Running the Frontend

Start the development server:

```bash
npm run dev
```

Vite will display something similar to:

```text
VITE vX.X.X ready

➜ Local: http://localhost:5173
```

Open the displayed URL in your browser.

---

## Frontend Build

Build the application for production:

```bash
npm run build
```

The compiled application will be generated inside:

```
dist/
```

---

## Preview Production Build

```bash
npm run preview
```

---

## Frontend Available Scripts

| Command | Description |
|----------|-------------|
| `npm install` | Install project dependencies |
| `npm run dev` | Run development server |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build |

---

# Backend

The backend is built with **FastAPI** and integrates a local **Ollama Phi-3** model with **Retrieval-Augmented Generation (RAG)** to answer questions using official UDSM documents.

---

## Backend Features

- Retrieval-Augmented Generation (RAG)
- Local LLM inference using Ollama
- Semantic document search using FAISS
- PDF, TXT and Markdown document support
- Automatic embedding generation
- GPU acceleration (optional)
- Streaming AI responses (Server-Sent Events)
- User authentication
- File uploads
- Session tracking
- Conversation history
- Feedback system
- Structured logging
- Rotating log files
- Custom exception handling
- Optional API Key authentication
- Configurable CORS

---

## Backend Architecture

| File | Responsibility |
|------|----------------|
| `main.py` | FastAPI application and API endpoints |
| `config.py` | Configuration and environment variables |
| `model.py` | Pydantic request and response models |
| `services.py` | Business logic |
| `rag_engine.py` | Document loading, embeddings and FAISS retrieval |
| `llm_client.py` | Communication with Ollama |
| `logger.py` | Logging configuration |
| `utils.py` | Helper utilities |
| `exceptions.py` | Custom exceptions |
| `prompts.py` | Prompt templates |
| `data/` | UDSM documents, FAQ and cached embeddings |
| `tests/` | API tests |

---

## Backend Requirements

Install:

- Python 3.12
- Ollama

Download the Phi-3 model:

```bash
ollama pull phi3
```

Optional:

- NVIDIA GPU with CUDA for faster embeddings.

---

## Backend Installation

Navigate to the backend directory:

```bash
cd student_support-llm/backend
```

Create a virtual environment:

```bash
python3.12 -m venv venv312
```

Activate it.

### Windows PowerShell

```bash
venv312\Scripts\Activate.ps1
```

### Git Bash

```bash
source venv312/Scripts/activate
```

### Linux/macOS

```bash
source venv312/bin/activate
```

---

### Install PyTorch

GPU:

```bash
pip install torch --index-url https://download.pytorch.org/whl/cu124
```

CPU:

```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
```

---

Install the remaining dependencies:

```bash
pip install -r requirements.txt
```

(Optional)

```bash
cp .env.example .env
```

---

## Running the Backend

Ensure Ollama is running:

```bash
ollama pull phi3
```

Start the API:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Interactive API documentation:

```
http://127.0.0.1:8000/docs
```

On the first startup, the backend builds the FAISS index. Future startups load the cached index automatically.

---

# API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/` | Welcome message |
| GET | `/health` | Backend and model status |
| GET | `/model` | Installed Ollama models |
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | User login |
| GET | `/auth/me` | Current authenticated user |
| POST | `/ask` | Ask a question |
| POST | `/ask/stream` | Stream AI response |
| POST | `/upload` | Upload text/markdown document |
| POST | `/feedback` | Submit feedback |
| GET | `/history` | Retrieve conversation history |
| DELETE | `/history` | Delete conversation history |

---

# Authentication

The backend supports two authentication methods.

## User Authentication

Register:

```bash
POST /auth/register
```

Login:

```bash
POST /auth/login
```

Passwords are securely hashed using:

- PBKDF2-HMAC-SHA256
- Per-user random salts

Successful authentication returns a signed Bearer Token.

---

## API Key Authentication

Authentication can optionally be enforced by configuring:

```env
REQUIRE_AUTH=true

AUTH_SECRET=change-me

API_KEY=udsm-secret-123

API_KEY_HEADER=X-API-Key
```

Protected endpoints accept either:

- Bearer Token

or

- API Key

---

# Configuration

Most settings can be configured through `.env`.

Important options include:

- MODEL_NAME
- OLLAMA_URL
- LOG_LEVEL
- MAX_FILE_SIZE
- EMBEDDING_DEVICE
- CHUNK_SIZE
- CHUNK_OVERLAP
- TOP_K
- REQUIRE_AUTH
- AUTH_SECRET
- AUTH_TOKEN_TTL
- API_KEY
- CORS_ORIGINS

---

# Testing

Run the backend server first.

Execute the standalone test suite:

```bash
python tests/test_api.py
```

or with PyTest:

```bash
pytest tests/test_api.py
```

If API key authentication is enabled:

```bash
export API_KEY=udsm-secret-123
```

before running the tests.

---

# Troubleshooting

### LLM service unavailable

Ensure Ollama is running.

```bash
ollama list
```

---

### Model not found

Download the model:

```bash
ollama pull phi3
```

---

### PyTorch installation fails

Use Python **3.12**.

Later Python versions currently do not provide compatible wheels for some dependencies.

---

### Slow embeddings

Use CUDA-enabled PyTorch and set:

```env
EMBEDDING_DEVICE=cuda
```

---

### RAG not updating after document edits

Delete:

```
backend/data/.cache/
```

The backend will automatically rebuild the FAISS index.

---

# License

This project was developed for educational purposes as a University of Dar es Salaam student support system.

---

# Authors

Developed by contributors to the **UDSM Student Support Assistant** project.

Repository:

**https://github.com/marandu3/student_support-llm**