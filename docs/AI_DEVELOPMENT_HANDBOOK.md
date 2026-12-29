
# AgentLab — AI Development Handbook

## 1. Purpose

AgentLab is developed collaboratively using AI coding assistants.

AI tools may help with:
- Code generation
- Debugging
- Refactoring
- Testing
- Documentation
- Architecture suggestions

AI-generated code must always be reviewed and tested by the
responsible teammate.

AI assistants do not make independent product decisions.

## 2. Source of Truth

The GitHub repository is the central source of truth.

Every AI assistant must use the latest available versions of:

1. AGENTS.md
2. PROJECT_STATUS.md
3. TASK_BOARD.md
4. API_CONTRACT.md

Do not rely on outdated chat history when repository documentation
contains newer decisions.

## 3. Team Ownership

### Backend and AI Engineering
Owner: You

Responsible for:
- FastAPI
- Backend configuration
- Pydantic schemas
- Groq provider
- LLM generation
- Structured outputs
- Streaming
- RAG
- Embeddings
- Qdrant
- Backend testing

### Frontend and Learning Platform
Owner: Teammate

Responsible for:
- React
- TypeScript
- Dashboard
- Navigation
- LLM Playground UI
- Learning pages
- Coding challenges UI
- RAG Playground UI
- Progress tracking
- Frontend testing

Ownership does not prevent collaboration or code review.

## 4. Parallel Development Rules

Both teammates should work on separate feature branches.

Before starting a task:
1. Check TASK_BOARD.md.
2. Confirm that the task is assigned.
3. Check dependencies.
4. Check whether another teammate is modifying the same files.
5. Read the relevant project documentation.

Do not independently change shared interfaces.

## 5. API Coordination

The backend owner proposes API contracts.

The frontend owner reviews and confirms the request and response
formats before implementing integration.

Once an API contract is agreed upon, do not change it silently.

Any breaking change must be communicated and documented.

## 6. AI Coding Workflow

For every task:

1. Understand the task.
2. Inspect the existing implementation.
3. Ask the AI assistant for an implementation plan.
4. Generate code in small steps.
5. Review every changed file.
6. Run tests.
7. Inspect the Git diff.
8. Update documentation.
9. Commit and push.
10. Open a Pull Request.

## 7. GitHub Workflow

main:
Stable release branch.

develop:
Integration branch.

feature/*:
Individual feature branches.

Every feature should have:
- A GitHub Issue
- An assigned owner
- Clear acceptance criteria
- A feature branch
- Tests where applicable
- A Pull Request

## 8. Pull Request Review

The other teammate should review:
- Correctness
- Maintainability
- Security
- Compatibility
- Tests
- Documentation

Do not merge failing or unexplained code.

## 9. Progress Synchronization

Update PROJECT_STATUS.md when:
- A milestone changes.
- A feature is completed.
- A major blocker appears.
- Integration status changes.

Update TASK_BOARD.md when:
- A task is assigned.
- Work begins.
- Work enters review.
- Work is completed.
- A task is blocked.

Do not overwrite another teammate's recent updates.
Pull the latest develop branch before editing shared documents.

## 10. Definition of Done

A task is complete only when:
- Acceptance criteria are satisfied.
- Implementation has been reviewed.
- Relevant tests pass.
- No secrets are committed.
- Documentation is updated.
- The Pull Request is reviewed and merged.

## 11. Communication

Communicate:
- What is being implemented.
- Which files are being modified.
- What API changes are proposed.
- What blockers exist.
- When a feature is ready for integration.

The goal is to prevent duplicated work and integration conflicts.
