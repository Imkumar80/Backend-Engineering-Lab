# Backend Engineering Lab

A hands-on backend engineering curriculum built around practical assessments. The lab starts with Python and FastAPI fundamentals and progressively moves toward the backend foundations used in AI systems.

## Learning approach

Each assessment follows:

**Research → Design → Implement → Test → Commit → Review**

The objective is to understand the engineering decisions behind each implementation, not merely to make endpoints work.

## Repository structure

```text
Backend-Engineering-Lab/
├── Assessment-1/
│   ├── ps.md
│   ├── README.md
│   ├── requirements.txt
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── schemas/
│   │   └── services/
│   └── tests/
├── Assessment-2/
│   ├── ps.md
│   ├── README.md
│   ├── app/
│   └── tests/
└── README.md
```

## Assessments

| Assessment | Project | Focus | Status |
|---|---|---|---|
| 1 | ServiceDesk REST API | FastAPI, REST, Pydantic, validation, testing | In progress |
| 2 | Async Job Processing API | Async programming and background work | Planned |
| 3 | LLM Inference API | Model serving and streaming | Planned |
| 4 | RAG Backend | Embeddings and retrieval | Planned |
| 5 | AI Agent API | Tool calling and orchestration | Planned |
| 6 | Production AI Gateway | Reliability and observability | Planned |

## Technology direction

- Python
- FastAPI and Pydantic
- Pytest and HTTPX
- Ruff
- Later assessments will introduce persistence, asynchronous processing, model serving, retrieval, agent orchestration, and deployment as needed.

Each assessment documents its own dependencies. Avoid adding infrastructure or dependencies before the assessment requires them.

## Progress

- [x] Create the learning repository
- [x] Add the Assessment 1 problem statement
- [ ] Implement ServiceDesk API
- [ ] Add automated tests
- [ ] Complete documentation and quality checks
