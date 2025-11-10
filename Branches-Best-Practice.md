# Branch practice Ressearch

1. Main Branch
* Name: main (or master)
* Purpose: Always holds production-ready code.
* Rules:
* No direct commits — only merge via Pull Requests (PRs).
* PRs must be reviewed and pass all tests before merging.

2. Develop Branch
* Name: develop
* Purpose: The integration branch for all new work.
* Rules:
* All feature branches are merged here first.
* When stable, develop → main.

3. Feature Branches (per task)
* Each developer works on their own feature branch:
* Name: feature/<short-description>
* e.g. feature/login-form, feature/cart-api, feature/user-profile

***

## Steps:
* Branch off from develop
* Work & commit changes
* Push your branch
* Open a Pull Request to develop
* Code review + merge after approval
