# Resume Search Engine

A production-oriented backend project for uploading resumes, extracting and
chunking their content, generating embeddings, and performing structured and
semantic candidate searches with PostgreSQL and pgvector.

## Current status

The project currently includes its Python project contract and Docker-based
development infrastructure.

FastAPI application code has not been added yet.

## Technology stack

- Python 3.13
- uv
- Docker
- Docker Compose
- PostgreSQL 17
- pgvector 0.8.5

## Development environment

Docker is the source of truth for the project runtime. Host-level Python and uv
installations are not required.

### Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose

### Environment configuration

Create the local environment file:

```bash
cp .env.example .env