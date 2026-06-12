# DOC Query – Intelligent Document Query System

An AI-powered document intelligence platform that enables users to upload documents and interact with them using natural language queries. The system leverages Retrieval-Augmented Generation (RAG), vector search, and Large Language Models (LLMs) to provide context-aware answers from uploaded documents.

## Features

* Upload and manage documents securely
* Retrieval-Augmented Generation (RAG) based question answering
* Semantic search using vector embeddings
* Context-aware document querying
* FastAPI-powered backend APIs
* PostgreSQL database integration
* AWS S3 document storage
* Dockerized deployment
* Responsive React frontend

## Tech Stack

### Frontend

* React.js
* JavaScript
* CSS

### Backend

* FastAPI
* Python
* RESTful APIs

### Database & Storage

* PostgreSQL
* AWS S3

### AI/ML Components

* Retrieval-Augmented Generation (RAG)
* Vector Database
* Embedding-based Semantic Search
* LLM-powered Response Generation
* Autogen Agents

### DevOps

* Docker
* Docker Compose

---

## System Architecture

```text
User Query
     │
     ▼
 React Frontend
     │
     ▼
 FastAPI Backend
     │
     ├── PostgreSQL (Metadata)
     ├── AWS S3 (Document Storage)
     └── Vector Database
              │
              ▼
      Semantic Retrieval
              │
              ▼
        RAG Pipeline
              │
              ▼
       LLM Response
              │
              ▼
            User
```

## Workflow

1. User uploads documents through the frontend.
2. Documents are stored in AWS S3.
3. Text is processed and converted into embeddings.
4. Embeddings are stored in a vector database.
5. User submits a query.
6. Relevant document chunks are retrieved using semantic search.
7. Retrieved context is passed to the LLM through a RAG pipeline.
8. The generated answer is returned to the user.

## Key Highlights

* Implemented document ingestion and processing workflows.
* Enabled semantic retrieval using vector embeddings.
* Integrated RAG architecture for accurate contextual responses.
* Developed scalable APIs using FastAPI.
* Containerized the application using Docker for easier deployment.

## Future Enhancements

* Multi-document chat support
* PDF highlighting and citations
* User authentication and role management
* Conversation history tracking
* Advanced document analytics

## Getting Started

### Clone Repository

```bash
git clone <repository-url>
cd doc-query-rag-system
```

### Run with Docker

```bash
docker-compose up --build
```

### Start Frontend

```bash
cd assgnmnt-frontend
npm install
npm start
```

### Start Backend

```bash
cd Backend
pip install -r requirements.txt
uvicorn main:app --reload
```

## Project Objective

The goal of this project is to simplify document understanding by combining modern NLP techniques, vector search, and Retrieval-Augmented Generation (RAG), enabling users to extract insights from large document collections through natural language interaction.
