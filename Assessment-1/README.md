# Assessment 1 — ServiceDesk REST API

Build a small, structured REST API for creating and managing employee IT support tickets.

## Scope

This assessment uses Python 3.12, FastAPI, Pydantic, in-memory storage, Pytest, HTTPX, and Ruff. Database integration is intentionally out of scope.

Read [the complete problem statement](ps.md) before implementation.

## Planned application structure

```text
Assessment-1/
├── ps.md
├── README.md
├── requirements.txt
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── tickets.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   └── ticket.py
│   └── services/
│       ├── __init__.py
│       └── ticket_service.py
└── tests/
    ├── __init__.py
    ├── conftest.py
    └── test_tickets.py
```

## Setup

Create and activate a Python 3.12 virtual environment, then install the dependencies listed in `requirements.txt`.

## Run

The intended development command is:

```bash
uvicorn app.main:app --reload
```

Once the application is implemented, Swagger UI will be available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

## Test and lint

```bash
pytest -v
ruff check .
ruff format --check .
```

## Implementation status

- [ ] Project setup
- [ ] Pydantic schemas and enums
- [ ] Create ticket endpoint
- [ ] Ticket retrieval and filtering
- [ ] Partial update and deletion
- [ ] Automated tests
- [ ] Swagger and README verification
- [ ] Ruff checks
