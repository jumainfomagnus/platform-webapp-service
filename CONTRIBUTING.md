# Contributing Guide

Thank you for your interest in contributing to this project.

## Branch Naming Convention

| Branch Pattern | Purpose |
|---|---|
| `feature/{ticket-id}-{description}` | New features |
| `fix/{ticket-id}-{description}` | Bug fixes |
| `hotfix/{ticket-id}-{description}` | Emergency production fixes |
| `chore/{description}` | Maintenance tasks |
| `docs/{description}` | Documentation changes |

## Development Workflow

1. Create a branch from `main` using the naming convention above.
2. Make your changes, ensuring all tests pass locally.
3. Push your branch and open a pull request targeting `main`.
4. Fill out the pull request template completely.
5. Request review from the appropriate code owners.
6. Address all review feedback.
7. Merge after receiving the required approvals and passing all status checks.

## Code Standards

- Run `npm run lint` before committing — all linting errors must be resolved.
- Run `npm test` before pushing — all unit tests must pass.
- Maintain or improve code coverage (minimum 80% line coverage).
- Follow the existing code style and patterns in the repository.

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add user authentication endpoint
fix: resolve null pointer in payment processing
docs: update API reference for v2 endpoints
chore: upgrade dependencies to latest patch versions
```

## Pull Request Checklist

- [ ] Description clearly explains the change
- [ ] Linked to a relevant issue (if applicable)
- [ ] Tests added or updated
- [ ] Documentation updated (if applicable)
- [ ] No breaking changes (or breaking changes are documented)
- [ ] All CI checks pass
