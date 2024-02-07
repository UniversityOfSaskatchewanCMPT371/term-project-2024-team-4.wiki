# Getting Started for Developers

## Table of Contents
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Running Tests](#running-tests)
- [Getting Help](#getting-help)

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

### Local Configuration
1. Set up PostgreSQL
- Install [PostgreSQL](https://www.postgresql.org/download/) on your local machine and create a user and the database you would like to use.
- Make sure the user you would like to use has the necessary permissions. A superuser would work best.
2. Environment Configuration
- Create a `.env` file in the backend root directory with the necessary environment variables
   ```makefile
   DB_DIALECT=postgres (**must be postgres**)
   DB_NAME=$database_name
   DB_USER=$username
   DB_PASS=$password
   DB_HOST=localhost (**must be localhost**)

### Dockerized Configuration
1. Useful Docker Commands
- `docker-compose build`: rebuild the container upon relevant docker file changes
- `docker-compose up`: starts the container
- `docker-compose down`: stop the container
- `docker-compose ps`: list running containers
- `docker-compose exec <service-name> /bin/bash`: access the bash terminal to interact with the container
- `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' term-project-2024-team-4-postgres-1`: special script to find ip of containers' postgres service

## Running the Application

### Local
1. Run both backend and frontend on separate terminals
   ```bash
   cd backend && npm run devstart
   cd ../frontend && npm start
2. The backend will run on `http://localhost:3000`, and the frontend will run on `http://localhost:8080`

### Dockerized
1. Use `docker-compose up` to start the docker container
- Necessary images and dependencies will start downloading, then the container will start
- During startup, you will see 4 colour-coded services that represent their logs
2. Once started, the backend will run on `http://localhost:3000`, and the frontend will run on `http://localhost:8080`

#### Accessing Database using PGAdmin4 Service
Additionally, PGAdmin4 can be accessed at `http://localhost:5050`. Instructions to access database via PGAdmin4:
1. Head to `http://localhost:5050`
2. Enter credentials specified in `docker-compose.yaml`
- At default it will be username: `admin@admin.com` and password: `root`
3. Press "Connect Server" and enter a name for it (can be anything)
4. Head to "Connection" tab and find the "Host name/address" through the terminal using this script:
   ```docker
   docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' term-project-2024-team-4-postgres-1
5. Enter database, username, and password specified in `docker-compose.yaml`. Default is db: `postgres`, username: `postgres`, and password: `mypassword`
6. Connect and should be able to access "my_database" with pre-generated schemas through Sequelize

## Running Tests
- @TODO