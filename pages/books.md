<img src="../assets/page-books.svg" alt="Open Books — from the first line of Python to tested, deployed APIs. Free to read." width="100%">

[← Back to profile](../README.md) · [Engineering](./engineering.md) · [Research](./research.md)

## Open books on nikoriak.dev

Four free books in Ukrainian (the Django book also in English). Each one stands on its own and goes from the first line of code to a working project with tests and Docker. Text under CC BY 4.0, code under MIT.

**[All books and a reading order → nikoriak.dev](https://nikoriak.dev/)**

| Book | What you build | Read | Source |
| :--- | :--- | :--- | :--- |
| **Python Fundamentals** | From your first program to classes, algorithms and concurrency. Chapters are Jupyter notebooks that open in Colab. | [nikoriak.dev/python-fundamentals](https://nikoriak.dev/python-fundamentals/) | [repo](https://github.com/NikoriakViktor/python-fundamentals) |
| **Django Engineering: Notes Chat App** | Notes with a group chat, from HTTP to production: ORM, forms, services, REST API, WebSocket, Celery, Docker. | [Ukrainian](https://nikoriak.dev/notes_chat_app/) · [English](https://nikoriak.dev/notes_chat_app/en/) | [repo](https://github.com/NikoriakViktor/notes_chat_app) |
| **FastAPI Engineering: News Hub** | A news aggregator in 12 steps: Pydantic, async SQLAlchemy, Redis, tests, LLM, security, Compose and CI/CD. | [nikoriak.dev/news_hub](https://nikoriak.dev/news_hub/) | [repo](https://github.com/NikoriakViktor/news_hub) |
| **Data Science & Visualization** | Open data about Ukraine: pandas, Plotly, SQL in DuckDB and your own dashboard on Dash. | [nikoriak.dev/data-science-visualization](https://nikoriak.dev/data-science-visualization/) | [repo](https://github.com/NikoriakViktor/data-science-visualization) |

## How the books are built

```mermaid
flowchart LR
  C[Real code<br/>in the repo] --> R[Real runs<br/>outputs copied, never invented]
  R --> D[Data-flow diagrams<br/>clickable, step by step]
  D --> T[Tests in CI<br/>for every step]
  T --> S[Static site<br/>Zensical · GitHub Pages]
```

- **Every output is real.** SQL, logs and test results in the text come from actual runs of the code next to them.
- **One project per book.** The reader extends the same application chapter by chapter, so each idea lands in working code.
- **Diagrams show the data flow.** Requests, queries and background jobs are drawn step by step, with the same data as the code.
- **The books are code too.** Each repository builds its site in CI with a strict build, and News Hub runs the tests of every step.

## Interests

Python for GIS, satellite data analysis and applied GeoAI. These are the bridge between the books and my [research](./research.md).

[← Back to profile](../README.md)
