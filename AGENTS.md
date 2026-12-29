
# AgentLab — Master AI Development Instructions

## 1. Project Identity

AgentLab is a free, open-source, interactive learning platform for
Generative AI and Agentic AI engineering.

Tagline: Learn. Experiment. Build. Break. Debug.

The platform combines:
- Guided learning
- Independent experimentation
- Interactive AI playgrounds
- Practical coding challenges
- Progress tracking

The goal is to help developers learn AI engineering by building,
experimenting, testing, and debugging real implementations.

## 2. Product Scope

### MVP modules

1. LLM Playground
2. Guided Learning
3. Coding Challenges
4. RAG Playground
5. Progress Tracking

### Future modules

- AI Agent Playground
- Multi-Agent Studio
- MCP Lab
- AI Evaluation and Observability Lab

Do not implement future modules unless explicitly assigned.

## 3. Technology Stack

### Frontend
- React
- TypeScript
- Tailwind CSS
- React Router
- Lucide React

### Backend
- Python
- FastAPI
- Pydantic
- Uvicorn
- Pytest

### AI
- Groq API initially
- Reusable LLM provider architecture
- Sentence Transformers for embeddings initially
- Qdrant for vector storage

### Storage and Testing
- SQLite initially
- Pytest for backend
- Vitest for frontend

Do not introduce major technologies or dependencies without
discussing the change with the team.

## 4. Architecture Principles

- Keep frontend and backend separate.
- Use modular, reusable components and services.
- Keep API routes separate from business logic.
- Use Pydantic for backend request and response validation.
- Keep provider-specific LLM code behind a reusable interface.
- Keep configuration and secrets outside source code.
- Make code testable and maintainable.
- Avoid unnecessary abstractions and overengineering.

## 5. Team Responsibilities

### Backend and AI Engineering — Owner: You

Primary ownership:
- FastAPI architecture
- API endpoints and schemas
- Groq integration
- LLM services
- Prompt handling
- Structured outputs
- Streaming
- RAG pipeline
- Embeddings
- Qdrant integration
- Backend tests

### Frontend and Learning Platform — Owner: Teammate

Primary ownership:
- React and TypeScript architecture
- Dashboard
- Navigation
- LLM Playground interface
- Learning interfaces
- Coding challenge interfaces
- RAG Playground interface
- Progress tracking UI
- Frontend tests

Both teammates must understand the overall architecture
and review each other's contributions.

## 6. Coding Rules

- Write readable and maintainable code.
- Use meaningful variable and function names.
- Avoid duplicate implementations.
- Keep functions focused on one responsibility.
- Handle errors explicitly.
- Add tests for important functionality.
- Follow the existing folder structure.
- Do not rewrite unrelated files.
- Do not add dependencies without a clear reason.
- Do not claim a feature is complete without testing it.

## 7. Security Rules

- Never hardcode API keys.
- Never commit .env files containing real secrets.
- Never expose provider secrets in frontend code.
- Never log API keys or sensitive credentials.
- Validate user inputs.
- Do not execute arbitrary user-submitted code inside the
  main FastAPI application.
- Do not store user API keys in browser localStorage.

## 8. Git Rules

- main contains stable releases.
- develop is the integration branch.
- Feature work must happen on separate feature branches.
- Do not commit directly to main.
- Use Pull Requests for integration.
- Test changes before requesting review.
- Do not overwrite another teammate's work.

## 9. AI Assistant Rules

Before implementing a task:

1. Read this file.
2. Read PROJECT_STATUS.md.
3. Read TASK_BOARD.md.
4. Read API_CONTRACT.md when the task involves APIs.
5. Inspect the existing code before changing it.
6. Confirm the task and affected files.
7. Implement only the assigned scope.

After implementation:

1. Explain what changed.
2. List modified files.
3. Explain how to run and test the changes.
4. Report test results honestly.
5. Identify any remaining issues.
6. Never mark a task complete without verification.

If requirements are unclear, ask before making major architectural
decisions.

## 10. Documentation Rule

When architecture, APIs, dependencies, or project progress change,
update the relevant documentation.

PROJECT_STATUS.md must reflect the actual project state.

TASK_BOARD.md must reflect task ownership and progress.

API_CONTRACT.md must reflect agreed API behavior.

Never invent completed features or undocumented endpoints.
