\# Naming Conventions



This document defines naming conventions for the Motorbike Tour Management System (MTMS). Consistent naming improves readability, reduces confusion, and makes collaboration easier across the codebase.



All contributors should follow these conventions when creating or modifying files, classes, functions, database objects, API endpoints, and configuration variables.



\## 1. General Principles



\- Use clear, descriptive names that communicate purpose.

\- Prefer consistency over personal naming preferences.

\- Avoid unnecessary abbreviations.

\- Use English for identifiers, filenames, and technical documentation.

\- Follow the conventions of each programming language and technology.



\## 2. Backend — Python



The backend uses Python and FastAPI.



| Element | Convention | Example |

|---|---|---|

| Variables | `snake\_case` | `tour\_id` |

| Functions | `snake\_case` | `get\_tour()` |

| Classes | `PascalCase` | `TourService` |

| Constants | `UPPER\_SNAKE\_CASE` | `MAX\_PARTICIPANTS` |

| Modules / Python files | `snake\_case` | `tour\_service.py` |

| Packages / directories | `snake\_case` | `tour\_management` |



Example:



```python

MAX\_PARTICIPANTS = 30



class TourService:

&#x20;   def get\_tour(self, tour\_id: int):

&#x20;       return tour\_id

```



\## 3. Frontend — TypeScript and React



The frontend uses Next.js, React, and TypeScript.



| Element | Convention | Example |

|---|---|---|

| Variables | `camelCase` | `tourId` |

| Functions | `camelCase` | `getTour()` |

| React components | `PascalCase` | `TourCard` |

| Interfaces / Types | `PascalCase` | `Tour` |

| Constants | `UPPER\_SNAKE\_CASE` | `MAX\_PARTICIPANTS` |

| Custom hooks | `use` + `camelCase` | `useTours()` |

| Component files | `PascalCase.tsx` | `TourCard.tsx` |

| Utility files | `camelCase.ts` | `dateUtils.ts` |



Example:



```tsx

const MAX\_PARTICIPANTS = 30;



interface Tour {

&#x20; id: number;

&#x20; tourName: string;

}



function TourCard({ tour }: { tour: Tour }) {

&#x20; return <div>{tour.tourName}</div>;

}

```



\## 4. Database — PostgreSQL



Database identifiers use `snake\_case`.



\### 4.1 Tables



\- Use plural nouns.

\- Use `snake\_case` for multiword names.

\- Use descriptive names representing the stored entities.



Examples:



| Table | Purpose |

|---|---|

| `users` | User accounts |

| `organizations` | Organizations |

| `organization\_members` | Memberships between users and organizations |

| `tours` | Tours |

| `tour\_stops` | Stops within tours |

| `tour\_participants` | Participants in tours |

| `vehicles` | Vehicles |

| `expenses` | Expenses |

| `expense\_shares` | Expense allocations |



\### 4.2 Columns



\- Use `snake\_case`.

\- Use `id` as the primary key column name.

\- Use `{referenced\_table\_singular}\_id` for foreign keys.

\- Use descriptive names for other columns.



Examples:



```sql

CREATE TABLE tours (

&#x20;   id BIGINT PRIMARY KEY,

&#x20;   organization\_id BIGINT NOT NULL,

&#x20;   tour\_name VARCHAR(255) NOT NULL,

&#x20;   start\_date DATE

);

```



\### 4.3 Indexes and Constraints



| Database object | Naming convention | Example |

|---|---|---|

| Primary key | `pk\_{table}` | `pk\_tours` |

| Foreign key | `fk\_{table}\_{column}` | `fk\_tours\_organization\_id` |

| Unique constraint | `uq\_{table}\_{column}` | `uq\_users\_email` |

| Index | `ix\_{table}\_{column}` | `ix\_tours\_organization\_id` |



For constraints involving multiple columns, include all relevant column names in their listed order.



\## 5. REST API



API endpoints use lowercase, plural resource names.



\- Use plural nouns for resource collections.

\- Use hyphens to separate words in multiword resource names.

\- Use path parameters to identify individual resources.

\- Use HTTP methods to represent the operation being performed.

\- Keep the API version in the URL.



Base path:



```text

/api/v1

```



Example endpoints:



| HTTP method | Endpoint | Purpose |

|---|---|---|

| GET | `/api/v1/tours` | Retrieve tours |

| GET | `/api/v1/tours/{tour\_id}` | Retrieve a specific tour |

| POST | `/api/v1/tours` | Create a tour |

| PATCH | `/api/v1/tours/{tour\_id}` | Update a tour |

| DELETE | `/api/v1/tours/{tour\_id}` | Delete a tour |

| GET | `/api/v1/tour-participants` | Retrieve tour participants |



Use `snake\_case` for path parameter names, such as `{tour\_id}`.



\## 6. Environment Variables



Environment variables use `UPPER\_SNAKE\_CASE`.



Examples:



```env

DATABASE\_URL=

SECRET\_KEY=

OPENAI\_API\_KEY=

```



Do not commit real secrets, credentials, or API keys to the repository.



\## 7. Consistency and Enforcement



\- Follow the conventions in this document when introducing new code.

\- Keep naming consistent across related modules and layers.

\- When a naming decision is not covered here, follow the established conventions of the relevant technology.

\- Discuss and document significant changes to these conventions with the team.



These conventions apply to new development and should be followed when modifying existing code. Existing identifiers do not need to be renamed solely for stylistic consistency unless there is a clear benefit.



\---



\*\*Document status:\*\* Development standard  

\*\*Scope:\*\* Backend, frontend, database, API, and configuration

