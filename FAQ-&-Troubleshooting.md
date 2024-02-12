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

## Useful Docker Commands
- `docker-compose build {--no-cache (does not reuse cache)} {service-name (builds specific service)}`: Builds the container
- `docker-compose up {--build (builds before starting)} {-d (detach from container console)}`: Starts all containers
- `docker-compose down`: Stops all containers
- `docker-compose ps`: List all running containers and details
- `docker-compose exec {service-name} bash`: Attach to a running container's bash terminal to interact with it
- `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' term-project-2024-team-4-postgres-1`: special script to find ip of containers' postgres service
