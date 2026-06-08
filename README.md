# Docker Compose Task Summary

This repository contains my HTML summary page for the Docker Compose practical task.

The task was focused on containerizing and running a full stack application with Docker Compose.

---

## Project Overview

The practical task included two applications:

- React frontend
- Python Flask REST API backend

The goal was to create Dockerfiles for both services and run them together as one application stack using Docker Compose.

---

## Technologies Used

- Docker
- Docker Compose
- React
- Node.js
- Python
- Flask
- REST API
- SQLite
- HTML / CSS
- Git / GitHub

---

## Application Architecture

The application stack consists of two services:

| Service | Technology | Port | Description |
|---|---|---|---|
| Frontend | React | `3000` | Web UI / admin panel |
| Backend | Python Flask | `5000` | REST API service |

The frontend communicates with the backend API endpoint:

```text
http://localhost:5000/api/products
```

---

## What I Implemented

During this task I practiced:

1. Analyzing frontend and backend README files.
2. Understanding how both applications run locally.
3. Creating a Dockerfile for the React frontend.
4. Creating a Dockerfile for the Python Flask backend.
5. Adding `.dockerignore` files.
6. Creating a `compose.yaml` file.
7. Running both services together with Docker Compose.
8. Verifying frontend and backend from browser and terminal.
9. Testing that frontend receives data from backend.
10. Checking basic CRUD operations.

---

## Frontend Dockerfile Summary

The frontend Dockerfile uses Node.js and starts the React application inside a container.

Main steps:

- use Node.js image;
- set working directory;
- copy package files;
- install dependencies;
- copy application files;
- expose port `3000`;
- start frontend with `npm start`.

---

## Backend Dockerfile Summary

The backend Dockerfile uses Python and starts a Flask API inside a container.

Main steps:

- use Python image;
- set working directory;
- install dependencies from `requirements.txt`;
- copy application code;
- create default database data;
- expose port `5000`;
- start Flask app on `0.0.0.0`.

---

## Docker Compose Summary

The `compose.yaml` file describes two services:

- `backend`
- `frontend`

The backend is available on port `5000`, and the frontend is available on port `3000`.

The frontend service depends on the backend service and receives backend URL configuration through environment variables.

---

## Useful Commands

Start the full stack application:

```bash
docker compose up --build -d
```

Check running containers:

```bash
docker compose ps
```

Check logs:

```bash
docker compose logs
```

Stop the stack:

```bash
docker compose down
```

---

## Verification

Backend check:

```text
http://localhost:5000/api/products
```

Frontend check:

```text
http://localhost:3000
```

Expected result:

- backend returns JSON data;
- frontend opens in browser;
- product data is displayed in the frontend UI;
- basic CRUD operations work.

---

## What I Learned

- How to containerize frontend and backend applications
- How to define multi-service application stack
- How Docker Compose connects services
- How to use environment variables for frontend-backend communication
- How to verify containers, ports, logs and API endpoints
- Difference between browser `localhost` and Docker internal service networking

---

## Result

The final result is a working full stack application where React frontend and Python Flask backend run together using Docker Compose.

This repository demonstrates my practical understanding of Docker Compose, containerized application architecture and frontend-backend service communication.
