# Troubleshooting and FAQs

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

#### Docker Issue 1: node_modules not updated upon installing or removing a dependency
- **Problem**: Docker uses cache to reduce the time it takes to build and run containers. We believe that the `node_modules` folder is being reused rather than being updated.
- **Solution**: Rebuild the image using ```docker-compose build --no-cache <service-name>```. For example, if a dependency was added to the "backend" service (names specified in docker-compose.yaml), then the command would be ```docker-compose build --no-cache backend```

#### Docker Issue 2: [Brief Description of Docker Issue]
- **Problem**: [Detailed problem description specific to Docker]
- **Solution**: [Step-by-step solution or explanation, including any Dockerfile adjustments or Docker commands]

(Continue with other Docker issues as necessary.)

## FAQs

Frequently Asked Questions (FAQs) provide quick answers to common inquiries.

### Question 1: [Question]
- **Answer**: [Answer]

### Question 2: [Question]
- **Answer**: [Answer]