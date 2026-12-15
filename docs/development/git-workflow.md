\# Git Workflow



\## 1. Overview



MTMS follows GitHub Flow as its official Git branching strategy.



The workflow uses one primary branch (`main`) and short-lived task branches.



All changes should be integrated into `main` through Pull Requests.



\## 2. Main Branch



`main` is the primary integration branch.



Rules:

\- Must remain stable and deployable.

\- Direct pushes are prohibited once branch protection is configured.

\- Changes must be reviewed before merging.

\- Automated checks must pass when configured.



\## 3. Branch Naming Convention



| Prefix | Purpose |

|---|---|

| feature/ | New functionality |

| fix/ | Bug fixes |

| docs/ | Documentation |

| chore/ | Maintenance and configuration |

| refactor/ | Code restructuring |

| test/ | Testing-related changes |



Examples:

\- feature/user-authentication

\- feature/tour-management

\- fix/invalid-tour-date

\- docs/api-guidelines

\- chore/docker-setup



\## 4. Development Workflow



1\. Synchronize the local main branch.

2\. Create a short-lived branch from main.

3\. Implement the assigned task.

4\. Commit changes using Conventional Commits.

5\. Push the branch to GitHub.

6\. Open a Pull Request targeting main.

7\. Review the changes and resolve feedback.

8\. Ensure required checks pass.

9\. Squash and Merge the Pull Request.

10\. Delete the merged branch.



\## 5. Commit Convention



MTMS follows Conventional Commits.



Format:



type(scope): description



Examples:

\- feat(auth): implement user login

\- fix(tours): validate tour start date

\- docs(api): document authentication endpoints

\- chore(project): configure Docker

\- refactor(tours): separate business logic

\- test(auth): add login unit tests



Common types:

\- feat: New feature

\- fix: Bug fix

\- docs: Documentation

\- chore: Maintenance

\- refactor: Code restructuring

\- test: Tests

\- ci: Continuous integration

\- build: Build system or dependencies



\## 6. Pull Request Rules



\- Every change targeting main must use a Pull Request.

\- PR titles must clearly describe the change.

\- PR descriptions must explain what changed and how it was tested.

\- Review feedback must be addressed.

\- Required automated checks must pass.

\- Squash and Merge is the default merge strategy.



\## 7. Branch Cleanup



After merging:

\- Delete the remote feature branch.

\- Remove the corresponding local branch.

\- Synchronize the local main branch.



\## 8. General Rules



\- Never commit secrets or credentials.

\- Keep commits focused and descriptive.

\- Avoid unrelated changes in one Pull Request.

\- Keep branches short-lived.

\- Synchronize with main regularly.

\- Do not force-push shared branches without team agreement.



