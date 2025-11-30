---
description: "Task list for AI/Spec-Driven Book + RAG Chatbot Project implementation"
---

# Tasks: AI/Spec-Driven Book + RAG Chatbot Project

**Input**: Design documents from `/specs/ai-rag-book/`
**Prerequisites**: plan.md (required), research.md, data-model.md, contracts/, quickstart.md

**Tests**: Tests are included where relevant for API endpoints and system functionality, following best practices identified in `research.md`.

**Organization**: Tasks are grouped by user story (milestones from `plan.md`) to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description with file path`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Web app**: `backend/src/`, `frontend/src/` (adjusting `src/` to `book/` and `backend/` as per project structure)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure.

- [ ] T001 Create Docusaurus project boilerplate in `book/`
- [ ] T002 Initialize Python project with FastAPI dependencies in `backend/`
- [ ] T003 [P] Configure `.env` file structure in `backend/.env`
- [ ] T004 [P] Configure linting and formatting tools for Node.js in `book/package.json` and Python in `backend/pyproject.toml` (or similar config files)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T005 Create database schema in `backend/db/schema.sql` based on `data-model.md`
- [ ] T006 Implement database connection in `backend/db/connection.py`
- [ ] T007 Initialize Qdrant client and collection setup in `backend/rag/vector_store.py`
- [ ] T008 Configure FastAPI `main.py` with basic routing and CORS in `backend/main.py`
- [ ] T009 Configure basic error handling and logging in `backend/main.py`

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Docusaurus Setup (Priority: P1) 🎯 MVP

**Goal**: Have a basic Docusaurus site deployed to GitHub Pages with a preliminary outline.

**Independent Test**: The Docusaurus site is accessible on GitHub Pages and displays the basic structure.

### Implementation for User Story 1

- [ ] T010 [US1] Install Docusaurus dependencies in `book/`
- [ ] T011 [US1] Configure `docusaurus.config.js` for GitHub Pages deployment in `book/docusaurus.config.js`
- [ ] T012 [US1] Configure `sidebars.js` with initial book outline in `book/sidebars.js`
- [ ] T013 [US1] Create `intro.md` in `book/docs/intro.md`
- [ ] T014 [US1] Set up GitHub Actions for Docusaurus deployment (boilerplate) in `.github/workflows/docusaurus-deploy.yml`

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - Write Full Book via Specs (Priority: P2)

**Goal**: Generate 8-12 chapters of the book with MDX formatting, examples, and code blocks.

**Independent Test**: All chapters are visible and correctly formatted on the Docusaurus site.

### Implementation for User Story 2

- [ ] T015 [US2] Create `chapter-1-spec-driven-dev.md` in `book/docs/chapter-1-spec-driven-dev.md`
- [ ] T016 [US2] Create `chapter-2-docusaurus.md` in `book/docs/chapter-2-docusaurus.md`
- [ ] T017 [US2] Create `chapter-3-rag-theory.md` in `book/docs/chapter-3-rag-theory.md`
- [ ] T018 [US2] Create `chapter-4-fastapi.md` in `book/docs/chapter-4-fastapi.md`
- [ ] T019 [US2] Create `chapter-5-qdrant.md` in `book/docs/chapter-5-qdrant.md`
- [ ] T020 [US2] Create `chapter-6-openai-agents.md` in `book/docs/chapter-6-openai-agents.md`
- [ ] T021 [US2] Create `chapter-7-chat-frontend.md` in `book/docs/chapter-7-chat-frontend.md`
- [ ] T022 [US2] Create `chapter-8-deployment.md` in `book/docs/chapter-8-deployment.md`
- [ ] T023 [US2] Ensure MDX formatting, code blocks, and examples are used across chapters (review existing).

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - Backend Setup (Priority: P3)

**Goal**: Have a functional FastAPI backend with database and Qdrant connections, and basic API endpoints (`/health`, `/ingest`, `/query`).

**Independent Test**: All API endpoints defined in `contracts/` are callable and return expected responses (e.g., `/health` returns 200 ok).

### Tests for User Story 3

- [ ] T024 [P] [US3] Write API contract test for `/health` endpoint in `backend/tests/contracts/test_health_api.py`
- [ ] T025 [P] [US3] Write API contract test for `/ingest` endpoint in `backend/tests/contracts/test_ingest_api.py`
- [ ] T026 [P] [US3] Write API contract test for `/query` endpoint in `backend/tests/contracts/test_query_api.py`

### Implementation for User Story 3

- [ ] T027 [P] [US3] Create FastAPI `main.py` entry point in `backend/main.py`
- [ ] T028 [P] [US3] Implement health check router in `backend/routers/health.py` (based on `contracts/health.yaml`)
- [ ] T029 [P] [US3] Implement ingestion router in `backend/routers/ingest.py` (based on `contracts/ingest.yaml`, handling Document/Chunk models from `data-model.md`)
- [ ] T030 [P] [US3] Implement query router in `backend/routers/query.py` (based on `contracts/query.yaml`, handling Query/Answer models from `data-model.md`)
- [ ] T031 [US3] Integrate routers into `backend/main.py`
- [ ] T032 [P] [US3] Add `requirements.txt` to `backend/requirements.txt` based on `plan.md` dependencies

**Checkpoint**: At this point, User Stories 1, 2, AND 3 should all work independently

---

## Phase 6: User Story 4 - RAG Pipeline (Priority: P4)

**Goal**: Build the core RAG pipeline components: embeddings generator, vector search, and OpenAI Agent integration.

**Independent Test**: Can successfully ingest a document, generate embeddings, store in Qdrant, and perform a basic vector search. OpenAI Agents can process a query using a dummy context.

### Tests for User Story 4

- [ ] T033 [P] [US4] Write unit test for embeddings generation in `backend/tests/rag/test_embeddings.py`
- [ ] T034 [P] [US4] Write integration test for Qdrant vector store operations in `backend/tests/rag/test_vector_store.py`

### Implementation for User Story 4

- [ ] T035 [P] [US4] Implement embeddings generation logic in `backend/rag/embeddings.py`
- [ ] T036 [P] [US4] Implement Qdrant vector store operations (indexing, search) in `backend/rag/vector_store.py`
- [ ] T037 [P] [US4] Design and implement RAG pipeline orchestration in `backend/rag/pipeline.py` (incorporating chunking, metadata, hybrid search, re-ranking)
- [ ] T038 [P] [US4] Implement OpenAI Agent handler in `backend/agents/handler.py` (integrate with RAG pipeline)

**Checkpoint**: At this point, User Stories 1, 2, 3, AND 4 should all work independently

---

## Phase 7: User Story 5 - Chat UI Integration (Priority: P5)

**Goal**: Create an embedded React chatbot widget in Docusaurus that connects to the FastAPI backend and supports text selection for contextual Q&A.

**Independent Test**: The chatbot widget appears on the Docusaurus site, can send queries to the backend, and display answers. Text selection feature works.

### Implementation for User Story 5

- [ ] T039 [US5] Create React `ChatbotWidget.jsx` component in `book/src/components/ChatbotWidget.jsx`
- [ ] T040 [US5] Implement frontend logic for sending queries to `backend/query` endpoint in `book/src/components/ChatbotWidget.jsx`
- [ ] T041 [US5] Implement frontend logic for displaying RAG answers and document references in `book/src/components/ChatbotWidget.jsx`
- [ ] T042 [US5] Implement client-side text selection feature for contextual queries in `book/src/components/ChatbotWidget.jsx`
- [ ] T043 [US5] Integrate `ChatbotWidget.jsx` into a Docusaurus page or layout.

**Checkpoint**: At this point, User Stories 1, 2, 3, 4, AND 5 should all work independently

---

## Phase 8: User Story 6 - Testing & Optimization (Priority: P6)

**Goal**: Ensure the entire system is robust, performant, and error-free, with improved RAG quality.

**Independent Test**: Automated tests pass, no broken links, RAG answers are highly relevant and faithful.

### Implementation for User Story 6

- [ ] T044 [P] [US6] Implement Docusaurus link validation and linting in GitHub Actions (`.github/workflows/docusaurus-ci.yml`)
- [ ] T045 [P] [US6] Write additional unit/integration tests for FastAPI backend in `backend/tests/`
- [ ] T046 [US6] Implement RAG result relevancy and faithfulness evaluation metrics in `backend/rag/evaluation.py`
- [ ] T047 [US6] Optimize chunking strategy and embedding generation in `backend/rag/embeddings.py` and `backend/rag/pipeline.py`
- [ ] T048 [US6] Optimize query results through reranking and hybrid search tuning in `backend/rag/pipeline.py`

**Checkpoint**: All user stories should now be independently functional

---

## Phase 9: User Story 7 - Bonus: Reusable Intelligence (Priority: P7)

**Goal**: Create Subagents and Agent Skills as described in the plan.

**Independent Test**: Defined Subagents and Skills are functional and can be invoked.

### Implementation for User Story 7

- [ ] T049 [P] [US7] Design and create `BookWriter Agent` in `backend/agents/book_writer.py`
- [ ] T050 [P] [US7] Design and create `Editor Agent` in `backend/agents/editor.py`
- [ ] T051 [P] [US7] Design and create `Architect Agent` in `backend/agents/architect.py`
- [ ] T052 [P] [US7] Design and create `RAG Engineer Agent` in `backend/agents/rag_engineer.py`
- [ ] T053 [P] [US7] Design and create `Backend Developer Agent` in `backend/agents/backend_developer.py`
- [ ] T054 [P] [US7] Implement `generate_chapter` skill in `backend/agents/skills/generate_chapter.py`
- [ ] T055 [P] [US7] Implement `generate_code_file` skill in `backend/agents/skills/generate_code_file.py`
- [ ] T056 [P] [US7] Implement `create_fastapi_router` skill in `backend/agents/skills/create_fastapi_router.py`
- [ ] T057 [P] [US7] Implement `build_vector_index` skill in `backend/agents/skills/build_vector_index.py`
- [ ] T058 [P] [US7] Implement `run_rag_query` skill in `backend/agents/skills/run_rag_query.py`
- [ ] T059 [P] [US7] Implement `improve_writing` skill in `backend/agents/skills/improve_writing.py`
- [ ] T060 [P] [US7] Implement `fix_errors` skill in `backend/agents/skills/fix_errors.py`

**Checkpoint**: All user stories, including bonus reusable intelligence, should now be functional.

---

## Phase 10: Polish & Cross-Cutting Concerns

**Purpose**: Final improvements that affect multiple user stories.

- [ ] T061 [P] Update `README.md` with project overview and setup instructions
- [ ] T062 Code cleanup and refactoring across frontend and backend
- [ ] T063 Ensure all dependencies are correctly listed and installed (`backend/requirements.txt`, `book/package.json`)
- [ ] T064 Run `quickstart.md` validation to ensure local setup instructions are accurate

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P7)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 4 (P4)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 5 (P5)**: Can start after Foundational (Phase 2) - Depends on US3 (Backend Setup) for API connectivity
- **User Story 6 (P6)**: Can start after Foundational (Phase 2) - Depends on US1 (Docusaurus Setup) and US3 (Backend Setup) for testing infrastructure and RAG optimization.
- **User Story 7 (P7)**: Can start after Foundational (Phase 2) - No direct dependencies on other *implementation* stories, but enriches the overall project.

### Within Each User Story

- Tests (if included) MUST be written and FAIL before implementation
- Models before services
- Services before endpoints
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, many user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Many implementation tasks within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members, especially those without direct dependencies.

---

## Parallel Example: User Story 3 - Backend Setup

```bash
# Launch all contract tests for User Story 3 together:
Task: "Write API contract test for /health endpoint in backend/tests/contracts/test_health_api.py"
Task: "Write API contract test for /ingest endpoint in backend/tests/contracts/test_ingest_api.py"
Task: "Write API contract test for /query endpoint in backend/tests/contracts/test_query_api.py"

# Launch parallel implementation tasks for User Story 3:
Task: "Create FastAPI main.py entry point in backend/main.py"
Task: "Implement health check router in backend/routers/health.py"
Task: "Implement ingestion router in backend/routers/ingest.py"
Task: "Implement query router in backend/routers/query.py"
Task: "Add requirements.txt to backend/requirements.txt"
```

---

## Implementation Strategy

### MVP First (User Story 1 & 3 Initial)

1.  Complete Phase 1: Setup
2.  Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3.  Complete Phase 3: User Story 1 (Docusaurus Setup) — Deploy a basic Docusaurus site.
4.  Complete Phase 5: User Story 3 (Backend Setup) — Get basic API functional.
5.  **STOP and VALIDATE**: Test User Story 1 (site accessible) and User Story 3 (API endpoints callable) independently.
6.  Deploy/demo if ready (e.g., Docusaurus boilerplate + backend health check).

### Incremental Delivery

1.  Complete Setup + Foundational → Foundation ready
2.  Add User Story 1 → Test independently → Deploy/Demo (Basic Docusaurus site)
3.  Add User Story 3 → Test independently → Deploy/Demo (Basic backend APIs)
4.  Add User Story 2 → Test independently → Deploy/Demo (Full book content)
5.  Add User Story 4 → Test independently → Deploy/Demo (Core RAG pipeline)
6.  Add User Story 5 → Test independently → Deploy/Demo (Integrated Chat UI)
7.  Add User Story 6 → Test independently → Deploy/Demo (Optimized & Tested System)
8.  Add User Story 7 → Test independently → Deploy/Demo (Reusable Intelligence)
9.  Each story adds value without breaking previous stories.

### Parallel Team Strategy

With multiple developers:

1.  Team completes Setup + Foundational together.
2.  Once Foundational is done:
    -   Developer A: User Story 1 (Docusaurus Setup) & User Story 2 (Write Full Book)
    -   Developer B: User Story 3 (Backend Setup) & User Story 4 (RAG Pipeline)
    -   Developer C: User Story 5 (Chat UI Integration) & User Story 7 (Reusable Intelligence)
    -   Developer D: User Story 6 (Testing & Optimization) - can start earlier on foundational tests.
3.  Stories complete and integrate independently, with careful coordination for dependencies.

---

## Notes

-   [P] tasks = different files, no dependencies
-   [Story] label maps task to specific user story for traceability
-   Each user story should be independently completable and testable
-   Verify tests fail before implementing
-   Commit after each task or logical group
-   Stop at any checkpoint to validate story independently
-   Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
