
# AgentLab — API Contract

## 1. Purpose

This document defines how the React frontend communicates
with the FastAPI backend.

All endpoint definitions are initially proposed.
An endpoint becomes agreed upon when both teammates approve
its request and response schema.

## 2. Base Configuration

Local backend:

http://localhost:8000

API prefix:

/api/v1

API documentation:

http://localhost:8000/docs

## 3. Initial Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /health | Backend health |
| GET | /api/v1/modules | List learning modules |
| GET | /api/v1/lessons | List lessons |
| GET | /api/v1/lessons/{id} | Get lesson details |
| POST | /api/v1/llm/generate | Generate LLM response |
| POST | /api/v1/llm/stream | Stream LLM response |
| POST | /api/v1/llm/structured | Generate structured output |
| POST | /api/v1/rag/ingest | Ingest a document |
| POST | /api/v1/rag/query | Query uploaded documents |
| GET | /api/v1/progress | Retrieve learning progress |

These endpoints are planned, not implemented.

## 4. Health Endpoint

GET /api/v1/health

Proposed response:

{
  "status": "ok",
  "application": "AgentLab"
}

## 5. LLM Generation

POST /api/v1/llm/generate

Proposed request:

{
  "system_prompt": "You are a helpful assistant.",
  "user_prompt": "Explain RAG simply.",
  "model": "configured-model",
  "temperature": 0.7,
  "max_tokens": 500
}

Proposed response:

{
  "response": "RAG stands for...",
  "model": "configured-model",
  "usage": null,
  "latency_ms": 1200
}

The exact schema and supported provider metadata must be
confirmed during implementation.

## 6. Error Handling

Use appropriate HTTP status codes.

Examples:
- 400: Invalid request
- 401: Authentication or provider credential issue
- 422: Request validation error
- 429: Rate limit
- 500: Unexpected server error
- 502: Upstream provider error
- 504: Upstream timeout

Never return secrets or internal stack traces to the frontend.

## 7. Frontend Integration Rules

- Use a centralized API client.
- Define TypeScript types for API requests and responses.
- Do not hardcode backend URLs throughout components.
- Use environment configuration for the API base URL.
- Handle loading, success, and error states.
- Do not invent endpoints or response properties.

## 8. Change Management

Before changing an agreed API contract:

1. Inform the other teammate.
2. Explain why the change is required.
3. Update this document.
4. Update backend schemas and frontend types.
5. Test the integration.

Record the current contract version and implementation status
when endpoints are finalized.
