# Getting Started for Developers

## Table of Contents
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Running Tests](#running-tests)

## Prerequisites
Before you begin, ensure you have the following software installed on your machine:
- [Git](https://git-scm.com/downloads) - for version control
- [Docker](https://www.docker.com/get-started) - for containerization
- [Node.js](https://nodejs.org/en/) and npm
- [PostgreSQL](https://www.postgresql.org/download/) - running background database

## Note
The set up will consist of **3 sections**: Installation, Configuration, and Running the Application.
There will be **2 sections** in each step:
1. **Local** for developers who prefer to run the application directly on their local machine without Docker
2. **Dockerized** for developers who prefer to run the application in a Dockerized environment

## Installation

Follow these steps to get your development environment set up:

### Local Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4.git
2. Install Frontend and Backend Dependencies:
   ```bash
   cd backend && npm install
   cd ../frontend && npm install

### Dockerized Installation
- Remember to have installed [Docker](https://www.docker.com/get-started)

1. Clone the repository:
   ```bash
   git clone https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4.git
- No need to manually install dependencies, as Docker will handle this

## Configuration

### Configuration
1. Set up PostgreSQL (only for Local)
- Install [PostgreSQL](https://www.postgresql.org/download/) on your local machine and create a user and the database you would like to use.
- Make sure the user you would like to use has the necessary permissions. A superuser would work best.
2. Environment Configuration
- Create a `.env` file in the **backend** root directory with the necessary environment variables
   ```makefile
  # Database Variables
  DB_DIALECT=postgres
  DB_NAME=my_database
  DB_USER=postgres
  DB_PASS=my_password
  POSTGRES_PASSWORD=my_password
  DB_HOST=localhost

  # User Variables
  DEFAULT_USERNAME=admin
  DEFAULT_PASSWORD=admin
  JWT_SECRET=your_secret

  # Environment
  NODE_ENV=development

  # Testing
  TEST_USERNAME=tester
  TEST_PASSWORD=tester
   ```
- Create a `.env` file in the **frontend** root directory with the necessary environment variables
  ```makefile
  # Credentials (from backend .env file)
  VITE_TEST_USERNAME=tester 
  VITE_TEST_PASSWORD=tester

  # Client
  VITE_API_URL=http://127.0.0.1:3000
  ```

### Useful Docker Commands
- `docker-compose build {--no-cache (does not reuse cache)} {service-name (builds specific service)}`: Builds the container
- `docker-compose up {--build (builds before starting)} {-d (detach from container console)}`: Starts all containers
- `docker-compose down`: Stops all containers
- `docker-compose exec {service-name} bash`: Attach to a running container's bash terminal to interact with it
- `docker-compose ps`: List all running containers and details
- [Docker Commands & Troubleshooting](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/FAQ-&-Troubleshooting#Useful-Docker-Commands)

## Running the Application

### Local
1. Run both backend and frontend on separate terminals
   ```bash
   cd backend && npm run devstart
   cd ../frontend && npm run dev
2. The backend will run on `http://localhost:3000`, and the frontend will run on `http://localhost:8080`

### Dockerized
1. Use `docker-compose up` to start the docker container
- Necessary images and dependencies will start downloading, then the container will start
- During startup, you will see 4 colour-coded services that represent their consoles (or you can check in Docker Desktop app)
2. Once started, the backend will run on `http://localhost:3000`, and the frontend will run on `http://localhost:8080`

### Container Ports
- **Frontend(Vite-React)**: http://localhost:8080
- **Backend(Express)**: http://localhost:3000
- **Database(PostgreSQL)**: N/A (Port 5432)
- **RDMS(PGAdmin)**: http://localhost:5050

- **[Guide to access PGAdmin4](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/Guides#accessing-pgadmin-4-from-the-container)**

## Running Tests

### Unit Tests & Integration Tests
For Backend, we are using **Jest/Supertest** for automated unit/integration tests. For Frontend, we are using **Vitest** for automated unit/integration tests.
- Unit tests **must** end with ".unit.test"
- Integration tests **must** end with ".integ.test"

#### Frontend
- If running **local**, `cd` into the `frontend` directory.
- If running **dockerized**, go into the service container using `docker-compose exec frontend bash`.

#### Backend
- If running **local**, `cd` into the `backend` directory.
- If running **dockerized**, go into the service container using `docker-compose exec backend bash`

#### Testing Scripts
- `npm run test`: Will run all tests with ending file name: "test.js"
- `npm run unit-test`: Will run all unit tests with ending file name: ".unit.test"
- `npm run integ-test`: Will run all integration tests with ending file name: ".integ.test"

### End-to-End (Playwright), Smoke Tests, System Tests, Load Tests, Performance Tests
These tests test the system **as a whole**, so they are located in the `/testing` folder.

#### Stress test
- If running **dockerized**, go into the service container using `docker-compose exec frontend bash` and use the commands "chmod +x stress-test.sh" and "./stress-test.sh" respectively.

For more information, go to the [GitHub Wiki Playwright Guide](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/Guides#setting-up--using-playwright)

#### Smoke Tests
- If running **local**, go into the `testing` directory and the `smoke-test` directory and run `npx playwright test`. It will run all smoke tests

#### @TODO Docker

## Contribution

### Making Proper Issues

### Contributing to Issues

## Feature branch documentation
For documenting your work done in the sprint please fill out this form [Feature report template](https://docs.google.com/document/d/1eTof6n0KgN3WKTMJykOLiqn-jHQs6TBB3e6pq86MBII/edit?usp=sharing)