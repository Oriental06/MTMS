\# MTMS Development Environment Setup



\## 1. Overview



This document describes the tools and software required to develop MTMS.



The project uses a Next.js frontend, a Python FastAPI backend, and PostgreSQL as its database.



\## 2. Required Tools



| Tool | Purpose |

|---|---|

| Git | Version control |

| GitHub | Remote repository and collaboration |

| Visual Studio Code | Code editor |

| Python | Backend development |

| uv | Python dependency management |

| Node.js | Frontend development |

| npm | Frontend package management |

| PostgreSQL | Relational database |

| Docker | Application containerization |



\## 3. Development Architecture



\- Frontend: Next.js, React, TypeScript

\- Backend: Python, FastAPI

\- Database: PostgreSQL

\- ORM: SQLAlchemy

\- Database migrations: Alembic



\## 4. Repository Workflow



MTMS follows GitHub Flow.



Developers should:

1\. Synchronize their local main branch.

2\. Create a task-specific branch.

3\. Implement changes.

4\. Commit using Conventional Commits.

5\. Push their branch.

6\. Open a Pull Request.

7\. Address review feedback.

8\. Merge after approval and successful checks.



\## 5. Environment Configuration



Sensitive configuration must be stored in environment variables.



Never commit real credentials, API keys, or database passwords.



An `.env.example` file should be provided as a template when application configuration is established.



\## 6. Additional Instructions



Detailed installation commands, dependency versions, and application startup instructions will be added as the development environment is finalized.



