
# AgentLab — GitHub Copilot Instructions

Follow the repository's AGENTS.md as the primary project instruction.

Before implementing any feature:
- Read PROJECT_STATUS.md.
- Read TASK_BOARD.md.
- Read API_CONTRACT.md if working on frontend/backend integration.
- Inspect existing code and follow established patterns.
- Confirm the assigned task and scope.

## General development requirements

- Do not generate the entire application at once.
- Implement one clearly defined task at a time.
- Prefer small, maintainable changes.
- Avoid unnecessary dependencies.
- Do not modify unrelated files.
- Do not invent API endpoints or response fields.
- Do not expose secrets or credentials.
- Add or update tests when behavior changes.
- Explain important implementation decisions.

## Backend requirements

- Use FastAPI and Pydantic.
- Keep routes, schemas, services, and configuration separated.
- Keep AI provider integration reusable.
- Handle provider errors, timeouts, and invalid inputs.
- Never hardcode API keys.

## Frontend requirements

- Use React and TypeScript.
- Prefer reusable components.
- Use typed API request and response definitions.
- Include loading, empty, success, and error states.
- Keep API communication in reusable service modules.
- Build responsive and accessible interfaces.

## Before finishing

Report:
1. Files created or modified.
2. Functionality implemented.
3. Tests executed and their results.
4. Any known limitations.
5. Documentation that needs updating.

Do not claim success unless the implementation has been tested.
