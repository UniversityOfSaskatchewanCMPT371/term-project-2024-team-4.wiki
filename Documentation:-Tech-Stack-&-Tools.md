# Tech Stack and Tools

This page outlines the technologies and tools used in the project, including their purpose and how they are utilized.

## Frontend Main Stack
**Languages**: JavaScript, HTML, CSS
- **[React.js](https://react.dev/reference/react)**: Used to build UI with component-based architecture
- **[Vite](https://vitejs.dev/guide/)**: Build tool paired with React.js, chosen for fast cold start, hot module replacement and other feature enhancements.
- **[Material UI](https://mui.com/components/)**: A component library chosen over Bootstrap due to the availability of more components that were suitable for our needs (visual data)
- **[Vitest](https://vitest.dev/guide/why.html)**: Testing Framework that comes with Vite

### Frontend Libraries
- **[loglevel](https://www.npmjs.com/package/loglevel)**: Multi-level logging library chosen for simplicity & transport to client console


## Backend Main Stack
**Languages**: JavaScript, SQL
- **[Express.js](https://expressjs.com/)**: Web app framework chosen over Django due to superior support for asynchronous operations and concurrency
- **[PostgreSQL](https://www.postgresql.org/about/)**: Relational Database System chosen over SQLite for scalability, complex queries, and concurrent transactions.
- **[TypeORM](https://www.npmjs.com/package/typeorm)**: Object Relational Mapper (ORM) chosen over Sequelize for its superior support over inheritance patterns
- **[Jest](https://www.npmjs.com/package/jest)**: Testing framework chosen for extensive support for automated unit tests and additional features

### Backend Middleware
- **[Winston](https://www.npmjs.com/package/winston)**: Multi-level logging framework chosen for support in transporting logs to both console and log files
- **[Morgan](https://www.npmjs.com/package/morgan)**: HTTP Request Logger used with Winston to log all http requests and transport to console & log files
- **[Cookie-Parser](https://www.npmjs.com/package/cookie-parser)**: Used to parse cookies for use in managing user sessions
- **[cors](https://www.npmjs.com/package/cors)**: To enable Cross-Origin Resource Sharing (CORS) to allow frontend and backend to communicate
- **[dotenv](https://www.npmjs.com/package/dotenv)**: To load environment variables from .env files in development

## Other Tools
- **Docker**: Tool for containerizing the application, ensuring consistent environments across development and production
- **Git**: Version control system for tracking changes in the codebase
- **ESLint**: Linter for identifying and reporting on patterns in JavaScript
- **Prettier**: Code Formatter to maintain consistent code quality & style
- **Github Actions**: For use of CI/CD pipeline
