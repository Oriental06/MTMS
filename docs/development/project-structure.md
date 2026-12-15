\# Project Structure



This document describes the directory structure of the Motorbike Tour Management System (MTMS) repository and defines the responsibilities of its main directories and files.



MTMS follows a \*\*monorepo\*\* approach, keeping the frontend, backend, documentation, and project configuration within a single Git repository.



\## 1. Repository Overview



```text

MTMS/

├── .github/

├── backend/

├── frontend/

├── docs/

├── .gitignore

├── README.md

├── CONTRIBUTING.md

└── CHANGELOG.md

```



\## 2. Main Directories



\### 2.1 Backend (`backend/`)



Contains the Python backend application built with FastAPI.



It is responsible for:

\- Implementing REST API endpoints.

\- Handling business logic and application services.

\- Managing database interactions.

\- Implementing authentication and authorization.

\- Validating incoming and outgoing data.



The backend follows a Modular Monolith architecture, organizing functionality into independent business modules.



\### 2.2 Frontend (`frontend/`)



Contains the web application built with Next.js, React, and TypeScript.



It is responsible for:

\- Providing the user interface.

\- Handling user interactions and navigation.

\- Communicating with the backend through REST APIs.

\- Managing frontend application state.

\- Displaying and validating application data.



\### 2.3 Documentation (`docs/`)



Contains technical documentation and project development guidelines.



| Directory | Purpose |

|---|---|

| `api/` | REST API specifications and documentation |

| `architecture/` | System architecture and design decisions |

| `architecture/decisions/` | Architecture Decision Records (ADRs) |

| `database/` | Database schema, relationships, and design |

| `deployment/` | Deployment configuration and procedures |

| `development/` | Development setup, coding standards, and Git workflow |

| `operations/` | Operational procedures and maintenance |

| `requirements/` | Functional and non-functional requirements |

| `security/` | Security guidelines and documentation |

| `testing/` | Testing strategies and procedures |



\### 2.4 GitHub Configuration (`.github/`)



Contains GitHub-specific configuration and collaboration templates.



\- `ISSUE\_TEMPLATE/`: Templates for reporting bugs and requesting features.

\- `PULL\_REQUEST\_TEMPLATE.md`: Standardizes Pull Request descriptions.



\## 3. Root-Level Files



| File | Purpose |

|---|---|

| `.gitignore` | Specifies files and directories Git should ignore |

| `README.md` | Introduces the project and explains how to get started |

| `CONTRIBUTING.md` | Defines contribution and collaboration guidelines |

| `CHANGELOG.md` | Records notable project changes |



Additional configuration files, such as `docker-compose.yml` and `.env.example`, will be introduced when the development environment is established.



\## 4. Application Internal Structure



The following structures describe the intended organization of the applications. They will be created progressively during implementation.



\### 4.1 Backend Structure



```text

backend/

├── app/

│   ├── main.py

│   ├── core/

│   ├── modules/

│   │   ├── identity/

│   │   ├── organizations/

│   │   ├── tours/

│   │   ├── participants/

│   │   ├── vehicles/

│   │   └── expenses/

│   └── shared/

├── tests/

└── pyproject.toml

```



\- `core/`: Application configuration and shared infrastructure.

\- `modules/`: Independent business modules.

\- `shared/`: Reusable components shared across modules.

\- `tests/`: Backend automated tests.

\- `pyproject.toml`: Python project metadata and tooling configuration.



\### 4.2 Frontend Structure



```text

frontend/

├── public/

├── src/

│   ├── app/

│   ├── components/

│   ├── features/

│   ├── lib/

│   └── types/

└── package.json

```



\- `app/`: Application pages, layouts, and routing.

\- `components/`: Reusable UI components.

\- `features/`: Feature-specific components and logic.

\- `lib/`: Shared utilities and API clients.

\- `types/`: Shared TypeScript type definitions.

\- `public/`: Static assets.



\## 5. Structural Guidelines



\- Keep frontend and backend responsibilities separated.

\- Organize backend functionality by business module.

\- Avoid unnecessary dependencies between business modules.

\- Keep shared code in appropriate shared directories rather than duplicating it.

\- Store project documentation under `docs/`.

\- Do not introduce unnecessary directories or abstractions before they are needed.

\- Update this document when significant structural changes are made.



\## 6. Future Changes



This structure represents the initial organization of MTMS. It may evolve as the application grows, provided that changes maintain clear separation of responsibilities and consistency with the project's architectural decisions.

