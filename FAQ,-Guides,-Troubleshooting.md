# FAQs & Troubleshooting

This section aims to address common issues and questions that arise during the use and development of this project. It's a resource for finding quick solutions and understanding more about the project.

## Common Issues

Here, we list some of the frequent problems users might encounter, along with their solutions.

### General Issues

#### Issue 1: [Brief Description of Issue]
- **Problem**: [Detailed problem description]
- **Solution**: [Step-by-step solution or explanation]

#### Issue 2: [Brief Description of Issue]
- **Problem**: [Detailed problem description]
- **Solution**: [Step-by-step solution or explanation]

### Docker Issues

#### node_modules not updated upon installing or removing a dependency
- **Problem**: Docker uses cache to reduce the time it takes to build and run containers. We believe that the `node_modules` folder is being reused rather than being updated.
- **Solution**: Rebuild the image using ```docker-compose build --no-cache <service-name>```. For example, if a dependency was added to the "backend" service (names specified in docker-compose.yaml), then the command would be ```docker-compose build --no-cache backend```

## FAQs

Frequently Asked Questions (FAQs) provide quick answers to common inquiries.

### Question 1: [Question]
- **Answer**: [Answer]

### Question 2: [Question]
- **Answer**: [Answer]

## Other Helpful Guides

### Useful Docker Commands
- `docker-compose build {--no-cache (does not reuse cache)} {service-name (builds specific service)}`: Builds the container
- `docker-compose up {--build (builds before starting)} {-d (detach from container console)}`: Starts all containers
- `docker-compose down`: Stops all containers
- `docker-compose ps`: List all running containers and details
- `docker-compose exec {service-name} bash`: Attach to a running container's bash terminal to interact with it
- `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' term-project-2024-team-4-postgres-1`: special script to find ip of containers' postgres service

### Accessing PGAdmin 4 From the Container
Additionally, PGAdmin4 can be accessed at `http://localhost:5050`. Instructions to access database via PGAdmin4:
1. Head to `http://localhost:5050`
2. Enter credentials specified in `docker-compose.yaml`
- At default it will be username: `admin@admin.com` and password: `root`
3. Press "Connect Server" and enter a name for it (can be anything)
4. Head to "Connection" tab and find the "Host name/address" through the terminal using this script:
   ```docker
   docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' term-project-2024-team-4-postgres-1
5. Enter database, username, and password specified in `docker-compose.yaml`. Default is db: `postgres`, username: `postgres`, and password: `mypassword`
6. Connect and should be able to access "my_database" with pre-generated schemas

### Setting up & Using ESLint/Prettier

#### VSCode
1. Download the [ESLint Extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
2. Download the [Prettier Extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
3. Set to auto-format on save by pressing `CTRL + SHIFT + P` and going to `Open User Settings (JSON)` and adding these:
```
"editor.formatOnSave": true,
"editor.codeActionsOnSave": {
  "source.fixAll.eslint": "explicit"
},
"editor.defaultFormatter": "esbenp.prettier-vscode"
```
4. Run `npm install` in both frontend and backend directories to make sure ESLint and Prettier packages are installed

#### Using ESLint & Prettier
- There are separate configurations in both frontend/ and backend/, so these steps should be done on both ends.
1. `npm run format` will check code formatting using Prettier in the directory
2. `npm run format:fix` will fix all code formatting errors using Prettier in the directory
3. `npm run lint` will show all linting errors in the directory
4. `npm run lint:fix` will fix all linting errors in the directory


