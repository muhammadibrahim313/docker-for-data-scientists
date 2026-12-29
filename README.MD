# Iris Classifier API (Dockerized)
[![Build and Deploy ML API](https://github.com/muhammadibrahim313/docker-for-data-scientists/actions/workflows/deploy.yml/badge.svg)](https://github.com/muhammadibrahim313/docker-for-data-scientists/actions/workflows/deploy.yml)
<br>

A containerized ML API that predicts Iris flower species.

## Tech Stack

- Python
- FastAPI
- scikit-learn
- Docker
- Render

## Run Locally

```bash
docker build -t iris-classifier .
docker run -p 8000:8000 iris-classifier
```

Then open http://localhost:8000

## Author

Muhammad Ibrahim Qasmi
