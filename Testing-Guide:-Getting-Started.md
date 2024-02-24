
## Table of Contents

- [Prequisities](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/Testing-Guide:-Getting-Started#prerequisites)

- [Installation](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/Testing-Guide:-Getting-Started#installation)

- [Generating Tests](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/Testing-Guide:-Getting-Started#generating-tests)

- [Running and Debugging Tests](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/Testing-Guide:-Getting-Started#running-and-debugging-tests)

## Prerequisites
Ensure that the following are installed:
- [Please visit the prequisites from the Developer's Guide](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/Developers-Guide:-Getting-Started#prerequisites)

## Installation

### Local Installation

Playwright

1. Clone repository

```bash 
git clone https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4.git
```
2. Install dependencies

```bash 
npx playwright install --with-deps 
```

## Generating Tests

## Running and Debugging Tests

### Running Tests

Playwright
- for local testing, cd into the testing folder and run ` npx playwright test ` to run all tests in testing folder

### Debugging Tests

headless

Playwright tests are ran by default in headless mode so using the default command
```bash
npx playwright test
```

headed
```bash
npx playwright test --headed
```

ui
```bash
npx playwright test --ui
```
