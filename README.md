# Docker Test App

A containerized Node.js application demonstrating user authentication (signup and login) with MongoDB and Docker.

## Features

- User registration and login forms
- Secure password hashing using bcryptjs
- Authentication using JSON Web Tokens (JWT)
- Persistent MongoDB database
- Mongo Express interface for database administration
- Seamless local development with Docker volume mounts

## Tech Stack

- **Backend:** ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)
- **Database:** ![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=flat&logo=mongodb&logoColor=white)
- **Auth:** bcryptjs, ![JSON Web Tokens](https://img.shields.io/badge/JWT-000000?style=flat&logo=JSON%20web%20tokens&logoColor=white)
- **Containerization:** ![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=flat&logo=docker&logoColor=white)

## Project Structure

```text
docker-testapp/
├── .env                  # Environment variables (local dev)
├── .gitignore            # Git ignore rules
├── .dockerignore         # Docker build ignore rules
├── Dockerfile            # App container image definition
├── mongodb.yaml          # Docker Compose service orchestration
├── package.json          # Node.js dependencies
├── server.js             # Express server — all API routes
└── public/
    ├── index.html        # Frontend — signup and login forms
    └── style.css         # Form styling
```

## Getting Started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running.

### Run the Application

1. Open your terminal and start the application in detached mode:

```bash
docker compose -f mongodb.yaml up -d
```

2. Open your web browser and navigate to the following services:

| Service | URL | Description |
|---------|-----|-------------|
| Application | http://localhost:5050 | Signup and login user interface |
| MongoDB | localhost:27017 | Database (used by the app internally) |
| Mongo Express | http://localhost:8081 | Database administration UI (login: admin / qwerty) |

### Development Workflow

Because the local directory is mounted as a volume in `mongodb.yaml`, you can edit files like `public/index.html` and simply refresh your browser to see the changes immediately without rebuilding the container.

If you modify `package.json` or `Dockerfile`, you will need to rebuild the image:

```bash
docker compose -f mongodb.yaml up -d --build
```

### Stop the Application

To stop the running containers without deleting your database data:

```bash
docker compose -f mongodb.yaml down
```

### Reset the Database

To stop the containers and remove all persistent data volumes (wiping the database):

```bash
docker compose -f mongodb.yaml down -v
```

## API Endpoints

### POST /addUser — Create a new user

**Request Header:** `Content-Type: application/x-www-form-urlencoded`

| Field | Type | Description |
|-------|------|-------------|
| email | string | User's email |
| username | string | User's display name |
| password | string | User's password (hashed before storage) |

**Response:**
- `201` — `{ "message": "User created" }`
- `500` — `{ "error": "Internal server error" }`

### POST /login — Authenticate a user

**Request Header:** `Content-Type: application/json`

| Field | Type | Description |
|-------|------|-------------|
| email | string | User's email |
| password | string | User's password |

**Response:**
- `200` — `{ "token": "<jwt_token>" }` (expires in 1 hour)
- `401` — `{ "error": "Invalid credentials" }`
- `500` — `{ "error": "Internal server error" }`

### GET /getUsers — List all users

**Response:**
- `200` — JSON array of users (the password field is excluded for security)
- `500` — `{ "error": "Internal server error" }`

## Environment Variables

### Local Development (.env)

| Variable | Value | Description |
|----------|-------|-------------|
| `MONGO_URL` | `mongodb://admin:qwerty@localhost:27017` | MongoDB connection string |
| `PORT` | `5050` | Server listening port |
| `JWT_SECRET` | `super-secret-key-change-in-production` | Secret key for signing JWT tokens |

### Docker Compose (mongodb.yaml)

The application container receives environment variables directly from `mongodb.yaml`. The `mongo` and `mongo-express` services use their own specific environment variables for database credentials.

## Architecture and Workflow

1. **Startup:** The Node.js application connects to MongoDB and waits for a healthy connection before accepting requests.
2. **Signup:** A user submits the signup form. The password is hashed using bcryptjs and safely stored in MongoDB.
3. **Login:** A user submits their email and password. The server verifies the credentials against the stored hash. Upon success, a JWT token is generated and returned.
4. **Data Persistence:** MongoDB data is stored in a Docker named volume (`mongo_data`), ensuring that user records survive container restarts.

## Key Security Practices

- Passwords are **hashed** with bcryptjs prior to storage. Plain text passwords are never saved.
- The `GET /getUsers` endpoint intentionally **excludes the password field** from query results.
- Authentication tokens (JWT) expire after **1 hour**.
- The `.env` file is included in `.gitignore` to prevent credentials from being committed to version control.
- MongoDB is configured to require **authentication**. Anonymous access is strictly prohibited.

## Important Notes

- This project is intended for learning and demonstration purposes and is not fully production-ready.
- The JWT token is displayed directly on the login page for demonstration. In a real-world application, tokens should be stored in an HTTP-only cookie or secure local storage.
- Default credentials (such as `admin` and `qwerty`) must be changed before deploying to any non-local environment.
