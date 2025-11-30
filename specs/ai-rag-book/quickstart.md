# Quickstart Guide: AI/Spec-Driven Book + RAG Chatbot

This guide will help you set up and run the Docusaurus book frontend and the FastAPI RAG chatbot backend locally.

## 1. Prerequisites

Ensure you have the following installed:

- **Node.js**: Version 18+ (for Docusaurus)
- **Python**: Version 3.10+ (for FastAPI backend)
- **Git**
- **Docker** (Optional, for local Postgres/Qdrant setup if not using cloud services)
- **Cloud Accounts**:
  - Qdrant Cloud (Free Tier)
  - Neon Serverless Postgres
  - OpenAI API Key (for embeddings and LLM)

## 2. Project Setup

### 2.1. Clone the Repository

```bash
git clone [YOUR_REPO_URL]
cd book
```

### 2.2. Environment Variables

Create a `.env` file in the `backend/` directory with the following:

```ini
OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
QDRANT_URL="YOUR_QDRANT_CLOUD_URL"
QDRANT_API_KEY="YOUR_QDRANT_API_KEY"
DATABASE_URL="YOUR_NEON_POSTGRES_CONNECTION_STRING"
```

### 2.3. Docusaurus Frontend Setup

Navigate to the `book/` directory and install dependencies:

```bash
cd book/
npm install
```

### 2.4. FastAPI Backend Setup

Navigate to the `backend/` directory, create a virtual environment, and install dependencies:

```bash
cd backend/
python -m venv venv
source venv/bin/activate  # On Windows: .\venv\Scripts\activate
pip install -r requirements.txt # You will need to create this file initially
```

## 3. Running the Services

### 3.1. Start the FastAPI Backend

Ensure your `.env` file is configured in the `backend/` directory. From the `backend/` directory, run:

```bash
source venv/bin/activate # Activate virtual environment if not already active
uvicorn main:app --reload --port 8000
```

This will start the API server on `http://127.0.0.1:8000`.

### 3.2. Start the Docusaurus Frontend

From the `book/` directory, run:

```bash
npm start
```

This will open the Docusaurus website in your browser, typically at `http://localhost:3000`.

## 4. Ingesting Documents (Example)

Once the backend is running, you can ingest documents using the `/ingest` API. You can use `curl` or a tool like Postman.

```bash
curl -X POST "http://127.0.0.1:8000/ingest" \
     -H "Content-Type: application/json" \
     -d '{
           "title": "Example Chapter",
           "content": "# Example Chapter\nThis is some example content for ingestion.",
           "source_path": "book/docs/example.md",
           "url": "http://localhost:3000/docs/example"
         }'
```

## 5. Querying the Chatbot (Example)

After ingesting documents, you can query the RAG chatbot using the `/query` API.

```bash
curl -X POST "http://127.0.0.1:8000/query" \
     -H "Content-Type: application/json" \
     -d '{ "query": "What is an example?" }'
```

## 6. Next Steps

- Integrate the ChatbotWidget into your Docusaurus site.
- Populate your Docusaurus `docs/` directory with actual book chapters.
- Develop the `requirements.txt` for your backend dependencies.
