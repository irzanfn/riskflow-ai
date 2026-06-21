# Contributing

Thank you for contributing to RiskFlow AI. This project aims to follow professional engineering standards suitable for an enterprise banking and MLOps platform.

## Branch Naming Convention

Use short, descriptive branch names:

```text
<type>/<short-description>
```

Allowed branch types:

- `feature/`
- `fix/`
- `docs/`
- `refactor/`
- `test/`
- `build/`
- `ci/`
- `chore/`

Examples:

```text
feature/dataset-metadata
fix/token-refresh-validation
docs/backend-architecture
ci/backend-test-pipeline
```

## Commit Message Convention

Use Conventional Commits:

```text
<type>(optional-scope): <description>
```

Common types:

- `feat:` for new product functionality.
- `fix:` for bug fixes.
- `docs:` for documentation-only changes.
- `refactor:` for code changes that do not alter behavior.
- `test:` for adding or updating tests.
- `build:` for build system or dependency changes.
- `ci:` for continuous integration changes.
- `chore:` for maintenance tasks.

Examples:

```text
feat(auth): add refresh token rotation
fix(api): validate pagination limits
docs: document clean architecture layers
refactor(ml): isolate feature transformation strategy
test(backend): add repository contract tests
build: add backend dependency lockfile
ci: run lint and tests on pull requests
```

## Pull Request Workflow

1. Create a branch from the default branch.
2. Keep each pull request focused on one logical change.
3. Update documentation when standards, architecture, APIs, or behavior change.
4. Add or update tests for behavior changes.
5. Complete the pull request template.
6. Request review only after local validation is complete.
7. Address review comments with clear follow-up commits.

## Code Review Expectations

Reviews should prioritize:

- Correctness and security.
- Clean Architecture boundaries.
- Maintainability and readability.
- Testability and coverage.
- Operational reliability.
- Avoidance of unnecessary complexity.

Review comments should be specific, respectful, and actionable.

## Development Workflow

- Follow the project constitution before making changes.
- Prefer small, reviewable changes.
- Keep business logic in the domain layer once application code exists.
- Do not commit secrets, credentials, local environment files, generated artifacts, or large datasets.
- Use documented conventions for formatting, testing, linting, and commit messages.
