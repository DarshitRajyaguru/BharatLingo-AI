# BharatLingo AI

Production-ready SaaS starter for a multilingual Indian AI assistant supporting English, Hindi, Gujarati, Marathi, Tamil, Telugu, and Bengali.

## Developed Path
`C:\Users\DarshitShaileshkumar\Local Sites\core-development\app\public\bharatlingo-ai`

## Modules Delivered
- Multilingual AI chat with conversation history
- Voice assistant pipeline (Whisper STT + LLM + Coqui TTS)
- AI Business Helper (Instagram, WhatsApp, product descriptions, invoices, emails)
- Document translator for PDF/DOCX
- Government form assistant
- RAG knowledge engine with FAISS + multilingual embeddings
- JWT auth + Google login token verification
- Dashboard + Admin panel shells with animated UI

## Folder Structure
```text
bharatlingo-ai/
  backend/
    alembic/
    app/
      api/v1/
      core/
      db/
      models/
      schemas/
      services/
      utils/
    tests/
    requirements.txt
    Dockerfile
  frontend/
    src/app/
    src/components/
    src/lib/
    package.json
  infra/nginx/
  docs/
  docker-compose.yml
```

## Quick Start
```bash
cd bharatlingo-ai
powershell -ExecutionPolicy Bypass -File .\scripts\check-prereqs.ps1
powershell -ExecutionPolicy Bypass -File .\scripts\setup-windows.ps1 -InstallTools
docker compose up --build
```

See:
- `docs/usage-notes.md`
- `docs/windows-setup.md`
- `docs/grant-readiness-plan.md`
- `docs/installation.md`
- `docs/api-routes.md`
- `docs/architecture.md`
- `docs/deployment.md`
