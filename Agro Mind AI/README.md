# Agro Mind AI

Agro Mind AI is a machine learning project for crop recommendation and yield prediction.

## Project Structure
- `api/` – FastAPI/Flask app and saved models for inference
- `web/` – frontend (e.g. web UI) for interacting with the models

## Setup
1. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv venv
   venv\Scripts\activate  # on Windows
   ```
2. Install dependencies (once you have a `requirements.txt`):
   ```bash
   pip install -r requirements.txt
   ```

## Running the API
From the `Agro Mind AI` folder, run (example if using FastAPI + Uvicorn):
```bash
uvicorn api.app:app --reload
```

## Running the Web App
Open `web/index.html` in a browser, or serve it with any static file server.

## License
Project for academic/learning purposes.


## To run Backend
Set-Location "d:\Projects\Major Project\Agro Mind AI"

Set-ExecutionPolicy -Scope Process Bypass
.\venv\Scripts\Activate.ps1


python -m uvicorn api.app:app --reload --port 5002