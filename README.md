# shop-backend

Express and MongoDB backend API for the Lesson Shop application.

## Endpoints

- `GET /api/lessons` — list all lessons
- `POST /api/orders` — create a new order
- `PUT /api/lessons/:id` — update a lesson by ID

## Setup

```bash
npm install
cp .env.example .env
# Set MONGODB_URI in .env
npm start
```

For development with auto-reload:

```bash
npm run devStart
```
