# Implementation Plan: AI/Spec-Driven Book + RAG Chatbot Project

**Branch**: `master` | **Date**: 2025-11-30 | **Spec**: [link to feature spec]
**Input**: Feature specification from `/specs/ai-rag-book/spec.md`

**Note**: This template is filled in by the `/sp.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

This project aims to create a complete technical book using Docusaurus, generated entirely through specifications and deployed to GitHub Pages. It also includes an integrated Retrieval-Augmented Generation (RAG) chatbot embedded within the Docusaurus site, featuring a FastAPI backend, Neon Serverless Postgres, Qdrant Cloud for vector embeddings, and OpenAI Agents/ChatKit for question answering. A bonus objective is to add reusable intelligence using Claude Code Subagents and Agent Skills.

## Technical Context

**Language/Version**: Python 3.10+, Node.js 18+, React, MDX
**Primary Dependencies**: FastAPI, Uvicorn, Neon Postgres, Qdrant Cloud, OpenAI GPT-5 Agents/ChatKit SDK, Pydantic, Docusaurus v3+
**Storage**: Neon Serverless Postgres (metadata), Qdrant Cloud (vector embeddings)
**Testing**: NEEDS CLARIFICATION (specific testing frameworks/approach not detailed)
**Target Platform**: GitHub Pages (frontend), Linux server (backend - implied by FastAPI/Uvicorn)
**Project Type**: Web application (Docusaurus frontend + FastAPI backend)
**Performance Goals**: AI answers only from book content, FastAPI works in production, Qdrant + Postgres integrated properly (from Success Criteria). Specific latency/throughput metrics for RAG pipeline are NEEDS CLARIFICATION.
**Constraints**: OpenAI API Key, Claude Code environment, Spec-Kit Plus installation. Resource caps for Neon/Qdrant Free Tier.
**Scale/Scope**: Full Docusaurus project (8-12 chapters), embedded RAG chatbot (entire book / user-selected text), 3-5 Subagents, 6+ reusable skills. Specific user scale or document volume for RAG is NEEDS CLARIFICATION.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [ ] **Identity & Role**: Aligned (Project fits within the scope of an AI Engineering Assistant)
- [ ] **Project Purpose**: Aligned (Goals directly match defined project purpose)
- [ ] **Writing Style Rules**: Aligned (Plan adheres to precise wording for technical specs)
- [ ] **Behavior & Interaction Rules**: Aligned (Plan follows Spec-Kit Plus principles)
- [ ] **Output Format Rules**: Aligned (Plan respects format rules for plan.md and other artifacts)
- [ ] **Constraints**: Aligned (Plan respects technology and complexity constraints)
- [ ] **Reusable Intelligence Rules**: Aligned (Plan includes design of Subagents and Skills for bonus points)
- [ ] **Safety Rules**: Aligned (Plan avoids hallucination, relies on real frameworks, structured output)
- [ ] **Final Execution Rule**: Aligned (Plan outlines generation of structured plan, tasks, files, and explanations consistent with rules)

## Project Structure

### Documentation (this feature)

```text
specs/ai-rag-book/
├── plan.md              # This file (/sp.plan command output)
├── research.md          # Phase 0 output (/sp.plan command)
├── data-model.md        # Phase 1 output (/sp.plan command)
├── quickstart.md        # Phase 1 output (/sp.plan command)
├── contracts/           # Phase 1 output (/sp.plan command)
└── tasks.md             # Phase 2 output (/sp.tasks command - NOT created by /sp.plan)
```

### Source Code (repository root)

```text
/
├── book/
│   ├── docusaurus.config.js
│   ├── sidebars.js
│   ├── docs/
│   │   ├── intro.md
│   │   ├── chapter-1-spec-driven-dev.md
│   │   ├── chapter-2-docusaurus.md
│   │   ├── chapter-3-rag-theory.md
│   │   ├── chapter-4-fastapi.md
│   │   ├── chapter-5-qdrant.md
│   │   ├── chapter-6-openai-agents.md
│   │   ├── chapter-7-chat-frontend.md
│   │   └── chapter-8-deployment.md
│   └── src/components/ChatbotWidget.jsx
│
├── backend/
│   ├── main.py
│   ├── routers/
│   │   ├── ingest.py
│   │   ├── query.py
│   │   └── health.py
│   ├── db/
│   │   ├── schema.sql
│   │   └── connection.py
│   ├── rag/
│   │   ├── embeddings.py
│   │   ├── vector_store.py
│   │   └── pipeline.py
│   └── agents/
│       ├── handler.py
│       └── skills/
│└── spec/
├── constitution.md
├── plan.md
└── tasks/
```

**Structure Decision**: The project will follow a monorepo-like structure with `book/` for the Docusaurus frontend, `backend/` for the FastAPI application, and `spec/` for specification documents.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
|           |            |                                     |

## Milestones

### Milestone 1 — Docusaurus Setup
- Create Docusaurus project
- Deploy boilerplate to GitHub Pages
- Generate book outline

### Milestone 2 — Write Full Book via Specs
- Generate chapters using tasks
- Create MDX formatting
- Add examples, diagrams, code blocks

### Milestone 3 — Backend Setup
- Initialize FastAPI project
- Connect Neon Postgres
- Connect Qdrant Cloud
- Create `/ingest` and `/query` endpoints

### Milestone 4 — RAG Pipeline
- Build embeddings generator
- Build vector search
- Integrate OpenAI Agents

### Milestone 5 — Chat UI Integration
- Create embedded React widget
- Connect to FastAPI backend
- Add “select text → ask AI” feature

### Milestone 6 — Testing & Optimization
- Fix broken links
- Improve embeddings pipeline
- Optimize query results
- Add examples & demos

### Milestone 7 — Bonus: Reusable Intelligence
- Create 3–5 Subagents
- Create 6+ reusable skills
- Add them to `/agents` folder

## Success Criteria

### Book
- Fully published on GitHub Pages
- 8+ chapters
- Proper navigation, search, layout

### RAG System
- User can highlight text and ask questions
- AI answers only from book content
- FastAPI works in production
- Qdrant + Postgres integrated properly

### Bonus
- At least 3 subagents
- At least 6 agent skills
- Modular and reusable intelligence in project

## Dependencies
- Node.js 18+
- Python 3.10+
- Qdrant Cloud account
- Neon account
- GitHub Pages
- OpenAI API Key
- Claude Code environment
- Spec-Kit Plus installation

## Risks & Mitigation

### Risk: RAG results irrelevant
Mitigation: Improve chunking + embeddings.

### Risk: GitHub Pages build errors
Mitigation: Use correct baseUrl + orgName + projectName.

### Risk: CORS errors
Mitigation: Configure FastAPI CORS correctly.

### Risk: Backend slow
Mitigation: Use async libraries and connection pooling.
