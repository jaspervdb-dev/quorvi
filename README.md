# quorvi - your public transport companion

Quorvi, the fifth and final iteration of the allezvia family, now published under jaspervdb.eu. This version differs from all the previous iteration because my goal is 100% human-written code. 

This will also be what I publish, on the app stores, etc.

## Project structure

| Part | Path | Tech stack | Description |
| --- | --- | --- | --- |
| API | [api/](./api/) | FastAPI (Python) | What interfaces between the app and the backend |
| App | [app/](./app/) | React Native (TSX) | The app itself, modern with glass |
| Backend | [backend/](./backend/) | Python | The backend, interpreting all feeds |
| Shared | [shared/](./shared/) | Python (primarily) | Shared crates between the API and backend, like the database functions |

> ©︎ jaspervdb