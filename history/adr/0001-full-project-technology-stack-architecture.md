---
adr_id: 0001
title: Full Project Technology Stack & Architecture
status: Proposed
date: 2025-11-30
---

# Full Project Technology Stack & Architecture

## Context

This project aims to build an AI/Spec-Driven Docusaurus book with an integrated RAG chatbot. A foundational decision is the selection of core technologies for both frontend and backend components, as well as the overall architectural pattern to ensure scalability, maintainability, and alignment with the project's goals and bonus objectives for reusable intelligence.

## Decision

1.  **Frontend Framework**: Docusaurus v3+, React, MDX for static site generation and documentation.
2.  **Backend Framework**: FastAPI (Python 3.10+) for building robust API services.
3.  **Database for Metadata**: Neon Serverless Postgres for relational data storage (e.g., document metadata, chat history).
4.  **Vector Database**: Qdrant Cloud (Free Tier) for high-performance vector embeddings storage and similarity search.
5.  **Conversational AI/RAG Engine**: OpenAI GPT-5 Agents/ChatKit SDK for agentic reasoning, RAG pipeline orchestration, and user interaction.
6.  **Project Structure**: Monorepo-like, with `book/` for Docusaurus, `backend/` for FastAPI, and `spec/` for documentation.

## Consequences

### Positive
-   **Rapid Development**: Leveraging established, high-performance frameworks like Docusaurus and FastAPI accelerates development cycles.
-   **Scalability**: Cloud-native services like Neon Postgres and Qdrant Cloud provide built-in scalability for data management.
-   **Rich RAG Capabilities**: OpenAI Agents/ChatKit offer advanced RAG features, including agentic orchestration and customizable UI components.
-   **Maintainability**: Clear separation of concerns in the monorepo structure and use of well-documented technologies enhance maintainability.
-   **Community Support**: All selected technologies have active communities and extensive documentation.
-   **Bonus Objective Alignment**: Directly supports the implementation of reusable intelligence (Subagents and Skills).

### Negative
-   **Vendor Lock-in**: Reliance on specific cloud providers (Neon, Qdrant Cloud) and OpenAI APIs introduces some level of vendor lock-in.
-   **Cost Management**: While Free Tier for Qdrant is available, scaling beyond this will incur costs. OpenAI API usage also incurs costs.
-   **Integration Complexity**: Integrating multiple distinct services (Docusaurus, FastAPI, Postgres, Qdrant, OpenAI Agents) requires careful orchestration and error handling.
-   **Learning Curve**: Team members new to any of these specific technologies may require a learning period.

## Alternatives

1.  **Alternative Frontend**: Next.js, Gatsby, or VuePress.
    -   **Trade-offs**: Docusaurus is optimized for documentation sites, offering features like MDX support, search, and versioning out-of-the-box, which aligns perfectly with the book project. Other frameworks would require more custom development for these features.
2.  **Alternative Backend**: Node.js with Express/NestJS, or Go with Gin/Echo.
    -   **Trade-offs**: Python with FastAPI offers excellent performance, a strong ecosystem for AI/ML (critical for RAG), and aligns well with prompt engineering and agent development using Python-based SDKs.
3.  **Alternative Databases**: MongoDB/Cassandra for metadata, Pinecone/Weaviate for vector storage.
    -   **Trade-offs**: Neon Postgres provides serverless scalability and strong SQL capabilities for structured metadata. Qdrant was chosen for its performance, features, and free-tier offering. Other vector databases offer similar capabilities but might have different pricing models or ecosystem integrations.
4.  **Alternative RAG/Agent Framework**: LangChain, LlamaIndex, custom implementations.
    -   **Trade-offs**: OpenAI Agents/ChatKit SDK offers direct integration with OpenAI's models and a visual builder, which can streamline development and deployment of agentic workflows. LangChain/LlamaIndex are powerful but might require more manual integration with OpenAI's latest agent features.

## References

-   `specs/ai-rag-book/plan.md`
-   `specs/ai-rag-book/research.md`
-   `specs/ai-rag-book/data-model.md`
-   `specs/ai-rag-book/contracts/health.yaml`
-   `specs/ai-rag-book/contracts/ingest.yaml`
-   `specs/ai-rag-book/contracts/query.yaml`
