# NovaShop — Development Guide

## 1. Development Workflow

NovaShop follows a lightweight GitHub Flow development process.

1. Create or select a GitHub issue.
2. Synchronize the local `main` branch with the remote repository.
3. Create a dedicated branch for the task.
4. Implement the required changes.
5. Review and test the changes locally.
6. Create meaningful commits.
7. Push the branch to GitHub.
8. Open a pull request targeting `main`.
9. Review the changes and resolve any identified issues.
10. Merge the pull request and update the local repository.

## 2. Branch Naming Conventions

Branches should use descriptive names with an appropriate prefix.

| Prefix | Purpose | Example |
|---|---|---|
| `feat/` | New functionality | `feat/product-search` |
| `fix/` | Bug fixes | `fix/invalid-cart-quantity` |
| `docs/` | Documentation | `docs/update-requirements` |
| `refactor/` | Code restructuring | `refactor/order-service` |
| `test/` | Automated testing | `test/checkout-validation` |
| `chore/` | Project maintenance | `chore/setup-gitignore` |
| `ci/` | CI/CD configuration | `ci/backend-tests` |

## 3. Commit Message Conventions

NovaShop follows Conventional Commits.

Commit messages should use the format:

`type(optional-scope): description`

Examples:

- `feat(cart): implement add-to-cart functionality`
- `fix(order): prevent negative inventory`
- `docs: update database documentation`
- `test(checkout): add transaction rollback tests`
- `chore: configure development environment`

Each commit should represent a focused and meaningful change.

## 4. Pull Request Guidelines

A pull request should:

- Include a clear title and description.
- Reference the related GitHub issue when applicable.
- Describe the implemented changes.
- Explain how the changes were verified.
- Identify known limitations or unresolved concerns.
- Avoid unrelated changes.

Pull requests should be reviewed before merging into `main`.

## 5. Code Quality and Security

- Keep code readable and maintainable.
- Follow consistent naming conventions.
- Validate user input on the backend.
- Do not commit passwords, API keys, access tokens, or sensitive information.
- Add or update tests when implementing business logic.
- Update related documentation when requirements or system behavior change.

## 6. Definition of Done

A task is considered complete when:

- The relevant acceptance criteria are satisfied.
- The changes have been reviewed.
- Relevant tests pass, where applicable.
- Required documentation has been updated.
- No known critical issues remain.
- The changes have been merged into `main`.

This guide will evolve as NovaShop progresses through development.