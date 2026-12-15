\# Coding Standards



This document defines the initial coding standards for the Motorbike Tour Management System (MTMS). Its purpose is to maintain consistency, readability, maintainability, and code quality across the project.



These standards apply to all contributors working on the MTMS codebase.



\## 1. General Principles



All contributors should follow these principles:



\- \*\*Readability:\*\* Write code that is easy to understand and maintain.

\- \*\*Consistency:\*\* Follow the same conventions throughout the project.

\- \*\*Simplicity:\*\* Prefer straightforward solutions over unnecessary complexity.

\- \*\*Separation of Concerns:\*\* Keep different responsibilities separated.

\- \*\*Maintainability:\*\* Write code that can be modified and extended without unnecessary difficulty.



Additional rules:



\- Use meaningful and descriptive names for variables, functions, classes, and files.

\- Keep functions and methods focused on a single responsibility.

\- Avoid unnecessary code duplication.

\- Avoid overly complex logic when a simpler implementation is possible.

\- Add comments to explain why something is done when the reasoning is not obvious.

\- Do not commit passwords, API keys, access tokens, or other sensitive information.



\## 2. Backend Coding Standards



\*\*Technology:\*\* Python, FastAPI, SQLAlchemy, and Pydantic.



\### 2.1 Python Style



\- Follow PEP 8 conventions.

\- Use `snake\_case` for variables, functions, and module names.

\- Use `PascalCase` for class names.

\- Use `UPPER\_SNAKE\_CASE` for constants.

\- Use type hints for function parameters and return values.

\- Prefer clear and descriptive names over abbreviations.

\- Keep functions and classes focused on specific responsibilities.



Example:



```python

MAX\_PARTICIPANTS = 20





def calculate\_total\_expense(expenses: list\[float]) -> float:

&#x20;   return sum(expenses)





class ExpenseService:

&#x20;   pass

```



\### 2.2 Code Quality



\- Use \*\*Ruff\*\* for Python linting and formatting.

\- Use \*\*Pytest\*\* for automated testing.

\- Use Python type hints to improve code clarity and detect potential errors.

\- Handle exceptions explicitly and avoid silently ignoring errors.

\- Avoid placing business logic directly inside API route handlers.



\## 3. Frontend Coding Standards



\*\*Technology:\*\* Next.js, React, TypeScript, and Tailwind CSS.



\### 3.1 TypeScript and React Style



\- Use `camelCase` for variables and functions.

\- Use `PascalCase` for React components, interfaces, and types.

\- Use descriptive names for components, properties, and variables.

\- Enable TypeScript strict mode.

\- Define appropriate types for component properties and application data.

\- Prefer functional React components.

\- Keep components focused on a specific responsibility.



Example:



```tsx

interface TourParticipant {

&#x20; id: number;

&#x20; fullName: string;

}



function ParticipantCard({

&#x20; participant,

}: {

&#x20; participant: TourParticipant;

}) {

&#x20; return <div>{participant.fullName}</div>;

}

```



\### 3.2 Code Quality



\- Use \*\*ESLint\*\* for code quality checks.

\- Use \*\*Prettier\*\* for consistent code formatting.

\- Use Tailwind CSS utility classes for styling.

\- Avoid unnecessary component complexity.

\- Separate reusable components from page-specific components when appropriate.



\## 4. Architecture and Code Organization



MTMS follows a \*\*Modular Monolith\*\* architecture.



Contributors should:



\- Organize backend code according to business modules.

\- Keep module responsibilities clearly defined.

\- Avoid unnecessary dependencies between modules.

\- Keep business logic independent of framework-specific code where practical.

\- Access another module's functionality through clearly defined interfaces rather than directly modifying its internal implementation.

\- Avoid introducing microservices unless there is a justified architectural need.



\## 5. Testing Standards



\- Write automated tests for important business logic.

\- Test expected behavior and relevant edge cases.

\- Use Pytest for backend testing.

\- Add frontend and end-to-end tests as the frontend develops.

\- Ensure tests pass before submitting a Pull Request.

\- Fix identified regressions before merging changes.



\## 6. Git and Version Control



All contributors must follow the project's GitHub Flow workflow.



\- Create a short-lived branch for each task.

\- Use the appropriate branch prefixes: `feature/`, `fix/`, `docs/`, `chore/`, `refactor/`, or `test/`.

\- Submit changes through Pull Requests targeting `main`.

\- Write clear and descriptive commit messages following Conventional Commits.

\- Review changes before merging.

\- Use Squash and Merge as the default merge strategy.

\- Delete merged branches when they are no longer needed.



Examples of commit messages:



```text

feat(auth): add user login

fix(tours): correct tour participant count

docs(api): document tour endpoints

refactor(expenses): simplify expense calculation

test(auth): add login validation tests

```



For more details, refer to \[Git Workflow](git-workflow.md).



\## 7. Security Standards



\- Never commit secrets or sensitive credentials to the repository.

\- Store environment-specific configuration in environment variables.

\- Validate and sanitize incoming data where appropriate.

\- Enforce authentication and authorization for protected operations.

\- Ensure users can only access data they are authorized to access.

\- Avoid exposing internal errors, sensitive information, or credentials in API responses and logs.



\## 8. Future Improvements



These standards represent the initial baseline for MTMS. They may evolve as the project grows.



Additional standards and tooling configurations can be introduced when needed, including:



\- More comprehensive static type checking.

\- Frontend unit testing conventions.

\- API documentation conventions.

\- Database migration conventions.

\- Logging and monitoring standards.

\- Automated code quality checks through GitHub Actions.



Changes to these standards should be discussed with the team and documented when appropriate.

