# Teamtailor Mock Server

A local mock server for the Teamtailor Job Board API, powered by **Stoplight Prism** and **Docker**. This allows for zero-cost, high-frequency integration testing of the Statamic Teamtailor Sync addon.

## Authentication

The mock server simulates Teamtailor's API key authentication. It checks the `Authorization` header against the `TEAMTAILOR_API_KEY` defined in your `.env` file.

1. **Create .env file**:
   ```bash
   cp .env.example .env
   ```
2. **Configure your key**:
   Open `.env` and set `TEAMTAILOR_API_KEY=your-secret-key`.

## Quick Start

1. **Start the server**:
   ```bash
   docker compose up -d
   ```

2. **Wait for ready**:
   The server is ready when `docker compose ps` shows `healthy` or when logs show "listening on 4010".

3. **Verify the API**:
   
   **List Jobs** (Replace `your-secret-key` with the one in your `.env`):
   ```bash
   curl -H "X-Api-Version: 20260329" \
        -H "Authorization: Token token=your-secret-key" \
        http://127.0.0.1:4010/v1/jobs
   ```

   **List Hired Applications**:
   ```bash
   curl -H "X-Api-Version: 20260329" \
        -H "Authorization: Token token=your-secret-key" \
        "http://127.0.0.1:4010/v1/job-applications?filter[stage-type]=hired"
   ```

4. **Stop the server**:
   ```bash
   docker compose down
   ```

## Updating the Specification

1. **Fetch the latest documentation** using the Context7 MCP tool.
2. **Update `teamtailor-spec.yaml`** to reflect any changes.
3. **Restart the containers** (`docker compose up -d`) to apply changes.

## API Versioning

The mock server is configured for `X-Api-Version: 20260329`. Always include this header in your requests to match the current specification version.