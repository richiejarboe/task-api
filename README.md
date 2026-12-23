# Task Management API

A RESTful API for creating and retrieving tasks, developed as part of backend development coursework.

## Features

- Task creation and retrieval
- Filtering tasks by completion status
- Request validation
- Centralized error handling
- PostgreSQL database integration
- Prisma database migrations
- Swagger API documentation
- Health check endpoint

## Technologies

- Node.js
- Express.js
- PostgreSQL
- Prisma ORM
- Express Validator
- Swagger/OpenAPI

## Architecture

The application follows a layered architecture consisting of routes, middleware, controllers, services, and repositories.

## My Contributions

- Implemented task filtering through an optional completion status query parameter.
- Updated OpenAPI documentation to support the new filtering functionality.
- Updated project dependencies and deployment documentation.
- Worked with an existing layered backend architecture using Express and Prisma.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/tasks` | Retrieve all tasks |
| GET | `/tasks?completed=true` | Retrieve completed tasks |
| GET | `/tasks?completed=false` | Retrieve incomplete tasks |
| POST | `/tasks` | Create a task |
| GET | `/health` | Check API status |

## Getting Started

### Prerequisites

- Node.js 24
- npm
- PostgreSQL

### Installation

```bash
git clone https://github.com/richiejarboe/task-api.git
cd task-api
npm ci
```

Create a PostgreSQL development database.

Copy `.env.example` to `.env` and configure the database connection string.

Apply database migrations and generate the Prisma client:

```bash
npx prisma migrate deploy
npx prisma generate
```

Start the development server:

```bash
npm run dev
```

## API Documentation

Interactive Swagger documentation is available locally at:

http://localhost:3000/api-docs

## Attribution

This project builds upon a course-provided starter repository:

https://github.com/lijuan-cao/task-api
