
# Task 4+ – AI Memory System REST API

This project exposes an AI memory system via FastAPI with production-ready enhancements.

## Endpoints
- GET /health
- POST /memories
- GET /memories/search?q=...&top_k=...
- GET /memories
- DELETE /memories/{id}
- POST /evaluate

## Highlights
- Health monitoring
- Configurable top-k retrieval
- Similarity scores returned
- Evaluation endpoint
- Swagger UI & Docker support

## Run
pip install -r requirements.txt
uvicorn api:app --reload
