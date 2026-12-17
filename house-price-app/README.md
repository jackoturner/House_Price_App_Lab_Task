# house-price-app

California Housing Price Estimator — Lab 11 (AI Implementation and Impact in
Software Engineering, CMP-X316-0), Jack Turner A00011257.

Trains a scikit-learn regression model on the California housing dataset
(20,640 samples, 8 numerical features), serves it with FastAPI + Pydantic
validation, and packages it in a security-hardened Docker container
(non-root `appuser`, health check via Docker Compose).

## Run with Docker

    docker compose up -d --build
    docker ps

Then open http://127.0.0.1:8000/ for the web UI, /health for the health
check and /docs for Swagger UI.

## Run without Docker

    python -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt
    python train.py
    python -m uvicorn app.main:app --reload

## Tests

    python -m pytest -v
