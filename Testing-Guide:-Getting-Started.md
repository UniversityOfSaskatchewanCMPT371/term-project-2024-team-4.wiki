
## Table of Contents

- [Prequisities](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/Testing-Guide:-Getting-Started#prerequisites)

- [Installation](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/Testing-Guide:-Getting-Started#installation)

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

## Running and Debugging Tests

### Running Tests

For running unit tests in **Jest** and **Vitest**, please visit the [developer's guide for running tests](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-4/wiki/Developers-Guide:-Getting-Started#running-tests)

Playwright
- for local testing, cd into the testing folder and then one of the following options:

**Headless**

Playwright tests are ran by default in headless mode so using the default command
```bash
npx playwright test
```

**Headed**

To see how playwright interacts with the website

```bash
npx playwright test --headed
```

### Debugging Tests

**UI**

To visually see each step of your test and its interaction with website

```bash
npx playwright test --ui
```

