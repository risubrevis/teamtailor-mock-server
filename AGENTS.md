# Agent Instructions: Teamtailor Mock Server Maintenance

## 1. Project Context
- **Purpose**: This project provides a local mock of the Teamtailor Job Board API using Stoplight Prism.
- **Goal**: Keep `teamtailor-spec.yaml` synchronized with the official Teamtailor Job Board API documentation.
- **Mock Server**: Running in Docker at `http://127.0.0.1:4010`.

## 2. Using Context7 for Updates
- **Source of Truth**: Always use the Context7 MCP tool to fetch the latest documentation for the Teamtailor API.
- **Trigger**: When asked to update the spec, first call `get-library-docs` for "Teamtailor API" or "Teamtailor Job Board API".
- **Standard**: Teamtailor uses the **JSON API v1** specification. Ensure all mock responses in `teamtailor-spec.yaml` strictly follow this format (e.g., `data`, `attributes`, `relationships`, and `included` keys).

## 3. Maintenance Workflow
1. **Check for Changes**: Compare the current `teamtailor-spec.yaml` with the documentation fetched via Context7.
2. **Update Schema**: If new fields or endpoints (like `POST /job-applications`) are added to the official API, reflect them in the YAML.
3. **Verify Compliance**: Ensure that the `openapi: 3.1.0` structure is valid.
4. **Prism Validation**: After updating the YAML, the agent should assume Prism will auto-reload the file due to the Docker volume mount.

## 4. Coding Standards
- Use clear examples in the `example` section of the OpenAPI spec.
- Maintain consistent indentation (2 spaces) in the YAML file.
- Add comments in the YAML explaining which API version the current spec matches (e.g., `X-Api-Version: 20260329`).