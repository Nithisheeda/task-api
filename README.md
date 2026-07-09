# Personal Task Manager API

A simple CRUD API for managing personal tasks, built with FastAPI and SQLite.

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Run

```bash
uvicorn main:app --reload
```

The API will be available at `http://127.0.0.1:8000`. Interactive docs at `http://127.0.0.1:8000/docs`.

Tasks are stored in `tasks.db` (SQLite), created automatically on first run.

## Endpoints

| Method | Path            | Description        |
|--------|-----------------|---------------------|
| POST   | /tasks          | Create a task       |
| GET    | /tasks          | List all tasks      |
| GET    | /tasks/{id}     | Get a single task   |
| PUT    | /tasks/{id}     | Update a task       |
| DELETE | /tasks/{id}     | Delete a task       |
