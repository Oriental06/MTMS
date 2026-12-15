\# Contributing to MTMS



This document defines the contribution workflow and development practices for the Motorbike Tour Management System (MTMS).



All contributors are expected to follow these guidelines to maintain consistency, code quality, and effective collaboration throughout the project.



\## 1. Before You Start



Before making changes:



1\. Read the repository's `README.md` to understand the project.

2\. Follow `docs/development/setup-guide.md` to configure your development environment.

3\. Review `docs/development/coding-standards.md`.

4\. Review `docs/development/naming-conventions.md`.

5\. Check existing GitHub Issues and Pull Requests to avoid duplicated work.



If you encounter unclear requirements or technical decisions, discuss them with the team before proceeding.



\## 2. Development Workflow



MTMS uses \*\*GitHub Flow\*\* as its branching strategy.



The `main` branch is the primary stable branch. All development work must be performed on short-lived task branches and integrated through Pull Requests.



\### 2.1 Branch Naming



Use the following prefixes to identify the purpose of each branch:



| Prefix | Purpose | Example |

|---|---|---|

| `feature/` | New functionality | `feature/tour-management` |

| `fix/` | Bug fixes | `fix/login-validation` |

| `docs/` | Documentation changes | `docs/api-guidelines` |

| `chore/` | Maintenance tasks | `chore/update-dependencies` |

| `refactor/` | Code restructuring | `refactor/tour-service` |

| `test/` | Test-related changes | `test/tour-endpoints` |



Branch names should be lowercase and use hyphens to separate words.



\### 2.2 Standard Workflow



Follow these steps when working on a task:



\*\*Step 1 — Update the main branch\*\*



```bash

git switch main

git pull origin main

```



\*\*Step 2 — Create a task branch\*\*



```bash

git switch -c feature/your-feature-name

```



Choose the appropriate prefix for the task.



\*\*Step 3 — Implement your changes\*\*



\- Keep changes focused on the assigned task.

\- Follow the project's coding and naming conventions.

\- Add or update tests when necessary.

\- Update relevant documentation when behavior or technical decisions change.



\*\*Step 4 — Review and test locally\*\*



Before committing, inspect your changes and run relevant tests or quality checks.



```bash

git status

git diff

```



\*\*Step 5 — Commit and push\*\*



Commit your changes using the project's commit message convention.



```bash

git add .

git commit -m "feat(scope): describe your change"

git push -u origin feature/your-feature-name

```



\*\*Step 6 — Open a Pull Request\*\*



Create a Pull Request targeting `main`.



Follow the repository's Pull Request template and provide enough information for reviewers to understand the changes.



\*\*Step 7 — Address review feedback\*\*



Make requested improvements and push additional commits to the same branch.



\*\*Step 8 — Merge and clean up\*\*



After the Pull Request satisfies the review and check requirements:



\- Merge using \*\*Squash and Merge\*\*.

\- Delete the remote task branch.

\- Update your local `main` branch.



```bash

git switch main

git pull origin main

git branch -d feature/your-feature-name

```



\## 3. Commit Message Convention



MTMS follows \*\*Conventional Commits\*\*.



Use this format:



```text

<type>(<scope>): <description>

```



\### 3.1 Commit Types



| Type | Description |

|---|---|

| `feat` | Introduce new functionality |

| `fix` | Fix a bug |

| `docs` | Add or update documentation |

| `refactor` | Restructure code without changing intended behavior |

| `test` | Add or update tests |

| `chore` | Perform maintenance tasks |

| `style` | Make formatting changes without affecting functionality |



\### 3.2 Examples



```text

feat(auth): implement user login

feat(tours): add tour creation endpoint

fix(expenses): correct expense calculation

docs(api): document tour endpoints

refactor(users): simplify user service

test(tours): add tour validation tests

chore(deps): update backend dependencies

```



Commit messages should be concise and accurately describe the changes.



\## 4. Coding and Quality Standards



All contributions must follow the project's established development standards.



\- Use the conventions defined in `docs/development/coding-standards.md`.

\- Follow naming rules in `docs/development/naming-conventions.md`.

\- Write readable, maintainable, and modular code.

\- Keep business logic separate from framework-specific implementation where practical.

\- Avoid unnecessary dependencies and unrelated modifications.

\- Handle errors and validate input appropriately.

\- Add or update automated tests when introducing or modifying functionality.

\- Remove temporary debugging code before submitting changes.

\- Do not commit secrets, credentials, or local environment files.



Contributors should prioritize maintainability and consistency over unnecessary complexity.



\## 5. Pull Request Guidelines



Every Pull Request must:



\- Target the `main` branch.

\- Have a clear and descriptive title.

\- Explain the purpose of the changes.

\- Summarize the important implementation details.

\- Reference a related GitHub Issue when applicable.

\- Describe the testing performed.

\- Identify known limitations or follow-up work when relevant.



Keep Pull Requests focused on a single task whenever possible. Smaller changes are generally easier to understand, test, and review.



\### 5.1 Code Review



\- Request a review from another contributor when available.

\- Reviewers should check correctness, readability, maintainability, and consistency with project architecture.

\- Address relevant review comments before merging.

\- At least one teammate approval is expected when another developer is available.

\- Solo contributions do not require an approval when no other reviewer is available.



\### 5.2 Merge Requirements



\- Required automated checks must pass once CI checks are configured.

\- Use \*\*Squash and Merge\*\* as the default merge strategy.

\- Delete the task branch after merging.

\- Do not merge unresolved changes that could compromise the stability of `main`.



\## 6. Issue Management



GitHub Issues are used to track bugs and proposed improvements.



Use the appropriate issue template:



\- \*\*Bug Report:\*\* Report unexpected behavior, defects, or errors.

\- \*\*Feature Request:\*\* Propose new functionality or technical improvements.



Before creating an issue:



1\. Search existing issues for duplicates.

2\. Provide a clear and descriptive title.

3\. Include relevant technical details.

4\. Attach logs, screenshots, or reproduction steps when applicable.



Keep discussions constructive and focused on resolving the issue.



\## 7. Documentation



Documentation should be maintained alongside the implementation.



Update relevant documentation when changes affect:



\- System architecture or design decisions.

\- API endpoints or request/response formats.

\- Database structure or relationships.

\- Development setup or dependencies.

\- Testing procedures.

\- Deployment or operational procedures.

\- Security requirements.



Architecture changes that affect established project decisions should be discussed with the team and documented appropriately.



\## 8. General Collaboration Principles



All contributors are expected to:



\- Communicate technical decisions clearly.

\- Keep changes focused and reviewable.

\- Respect established project conventions.

\- Ask questions when requirements or implementation details are unclear.

\- Provide constructive feedback during code reviews.

\- Consider the impact of changes on other modules and existing functionality.



The goal is to maintain a consistent, understandable, and maintainable codebase as MTMS evolves.

