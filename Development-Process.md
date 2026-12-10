# Development Process

> The step-by-step rules for setting up the project, coding, testing, committing and opening a PR are on the [Contribution](https://github.com/cs311-artista/artista/wiki/Contribution) page. This page describes the team process around them.

## General Workflow

Development work is organized around GitHub Issues and the Scrum Board.

For a Sprint, the team selects Product Backlog items and breaks them down into Sprint Tasks. Each Sprint Task is represented by a GitHub Issue and assigned to a team member.

A developer works on their assigned task in a dedicated branch. Once the implementation and associated tests are complete, the developer opens a Pull Request.

The Pull Request must receive at least one accepting code review from another team member and must pass the repository's CI checks before it is merged.

After the PR is successfully merged, the corresponding issue is closed and the task is moved to the appropriate completed state on the Scrum Board.

## Branches

Each task should be developed on its own branch rather than directly on the main branch.

### Branch Naming

Format:
```
<type>/<short-description>
```

- `<type>` uses the same types as our commit messages (see below), e.g. `feat`, `fix`, `refactor`, `test`, `docs`, `ci`, `chore`.
- `<short-description>` is brief, lowercase, and hyphen-separated.
- The related issue is linked in the Pull Request, not in the branch name.

Examples:
```
feat/login-screen
fix/location-permission-crash
refactor/repository-layer
test/ci-setup
docs/update-readme
```

## Commits

The team follows the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) specification.

### Commit Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

| Type | Use for |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or updating tests |
| `docs` | Documentation only (README, wiki, comments) |
| `style` | Formatting changes with no logic change |
| `build` | Build system or dependency changes |
| `ci` | CI configuration changes |
| `chore` | Other maintenance tasks |

### Rules

- The description is written in the imperative mood ("add", not "added"), lowercase, with no trailing period.
- Keep the first line at 72 characters or fewer.
- The scope is optional and names the affected area, e.g. `feat(auth): ...`.
- Use the body to explain why the change was made when it isn't obvious.
- The issue is linked from the Pull Request. A `Refs #12` footer in a commit is allowed but not required.
- Mark breaking changes with `!` after the type/scope (`feat(api)!: ...`) and a `BREAKING CHANGE:` footer.

Commits should be meaningful, focused, and reasonably small. Avoid commits that mix unrelated changes. Push regularly rather than waiting until the end of a Sprint.

## Pull Requests

A Pull Request should contain a focused and reasonably self-contained change. Aim for fewer than 500 added lines, tests included. Above 1000 lines, agree with your reviewer first or split the feature into a merge stack. For this, build multiple branches for a single feature which branch off each-other and get merged into their parent.

The developer should:

1. Complete the implementation.
2. Write and run the relevant tests.
3. Open a Pull Request.
4. Link the relevant GitHub Issue.
5. Request a review from at least one teammate.
6. Address review comments.
7. Ensure CI checks pass.
8. Merge the PR once an accepting review has been received and CI passes.

Draft Pull Requests may be used when early feedback is desired before the implementation is complete.

## Code Reviews

Every Pull Request must be reviewed by at least one teammate.

Reviews should be thorough and should consider both the design and implementation.

The Scrum Master is responsible for ensuring that assigned reviews happen in a timely manner so that reviews do not unnecessarily block other team members.

## Testing and TDD

Tests are required for all new code. Test-Driven Development (TDD), writing the tests before the implementation, is encouraged but not mandatory.

Each team member is responsible for writing the tests associated with their own work.

The tests associated with a feature should be included in the same Pull Request as the feature.

## CI

The repository has Continuous Integration (CI) enabled.

CI checks must pass before a Pull Request is merged.

> Note: CI normally runs after code is pushed to GitHub. Therefore, the team requirement should be understood as **"CI must pass before merging"**, rather than "CI must pass before pushing."

## UI Tests

UI rendering tests should identify UI elements using test tags rather than relying on pixel positions or screen coordinates.