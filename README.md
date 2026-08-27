# FastAPI App

A basic FastAPI application with welcome and greeting endpoints.

## Requirements

Install FastAPI and Uvicorn:

```powershell
python -m pip install fastapi uvicorn
```

## Run

From the workspace root, run:

```powershell
python -m uvicorn main:app --app-dir fastapi --reload --host 127.0.0.1 --port 8001
```

The API will be available at <http://127.0.0.1:8001>.

## Endpoints

- `GET /` returns a welcome message.
- `GET /greet/{name}` returns a greeting for the supplied name.

Examples:

```text
http://127.0.0.1:8001/
http://127.0.0.1:8001/greet/Alex
```

Interactive API documentation is available at:

- Swagger UI: <http://127.0.0.1:8001/docs>
- ReDoc: <http://127.0.0.1:8001/redoc>

## Run From This Folder

If your terminal is already inside `fastapi`, use:

```powershell
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8001
```
