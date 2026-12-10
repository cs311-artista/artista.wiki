# For contributors

This guide is for new members of the Artista team. It covers what you need to go from a fresh clone
to a merged Pull Request.

- How the team organizes itself (Scrum, roles, reviewers, stand-ups) is in the wiki: [Development Process](https://github.com/cs311-artista/artista/wiki/Development-Process),
  [Team & Roles](https://github.com/cs311-artista/artista/wiki/Team-&-Roles) and [Communication](https://github.com/cs311-artista/artista/wiki/Communication).
- How the app is built is in [Application Architectural Design](https://github.com/cs311-artista/artista/wiki/Application-Architectural-Design)
  and in the diagram [`resources/architecture_v3.png`](https://github.com/cs311-artista/artista/blob/main/resources/architecture_v3.png).
- The detailed code conventions and the repository map are in [`AGENTS.md`](https://github.com/cs311-artista/artista/blob/main/AGENTS.md). It is written for AI agents,
  but its rules apply to everyone.

## 1. Getting started

You need Android Studio, JDK 25, Node.js 22 (for the Firebase CLI) and an Android emulator on API 34 with Google APIs (the one CI uses).

1. Clone the repository and open it in Android Studio.
2. Add the API keys to `local.properties` at the root of the project:
   ```properties
   MAPS_API_KEY=...
   ORS_API_KEY=...
   ```
   - `MAPS_API_KEY` (Google Maps) is in the [Google Cloud console](https://console.cloud.google.com/apis/credentials?project=artista-b15e3) of the project.
   - `ORS_API_KEY` (walking routes with OpenRouteService) is shared privately by the team.
3. Put the Firebase configuration in `app/google-services.json`. Ask a teammate for it, or download it from the Firebase console of the project.
4. Install the Firebase CLI to run the instrumented tests:
   ```bash
   npm install --global firebase-tools
   firebase emulators:start --only auth,firestore
   ```
   The Auth emulator listens on port 9099 and Firestore on 8080 (see `firebase.json`).

`local.properties` and `app/google-services.json` hold secrets and are in `.gitignore`. Never force-add them,
and never paste their content into an issue, a PR or a chat.

## 2. Picking work

- Work comes from **GitHub Issues** on the Scrum Board. Take an issue that is assigned to you for the current Sprint.
- The issue's description and acceptance criteria are the spec. If something is unclear, ask in the issue so the answer stays with the work.
- Move the card on the Scrum Board when you start and when your PR is merged.

## 3. Branches

Create one branch per issue from an up-to-date `main`, named `<type>/<short-description>`
(e.g. `feat/login-screen`, `fix/location-permission-crash`). The type is one of the commit types below.
The issue number goes in the PR, not in the branch name.

## 4. Code conventions

The full list is in the [Code conventions](https://github.com/cs311-artista/artista/blob/main/AGENTS.md#code-conventions) section of `AGENTS.md`. In short:

- **Architecture**: MVVM. ViewModels depend on repository **interfaces** (`XRepository`), never on an implementation.
  Each data source has an `XRepositoryFirestore`/`XRepositoryRemote`, an `XRepositoryLocal` for tests and previews,
  and an `XRepositoryProvider`. Each ViewModel has a `provideFactory(...)` in its `companion object`.
- **Reuse before creating**: check the repository map in `AGENTS.md` and extend the feature's existing package.
  Shared composables go in `ui/components/`.
- **Errors**: repositories throw `AppException`, ViewModels use `launchCatching`, the UI shows `toMessageRes()`.
- **Theme**: no hardcoded sizes or colors in screens. Use `ui/theme/Dimensions.kt` and `ui/theme/Color.kt`.
- **Language**: everything in English (code, comments, tests, commits, PRs).
- **KDoc** on every public class and function, with `@param`, `@return`, `@throws` and `@author` (your GitHub ID).
  Comments explain *why*, not *what*.
- **No dead code**: delete what you replace, with its tests. No unused code, no `TODO()` stubs, no commented-out code.
- **Formatting**: run `./gradlew ktfmtFormat` before committing.

## 5. Testing

- **Tests are required** and go in the **same PR** as the feature. Writing them first (TDD) is encouraged, not mandatory.
- Prefer **unit tests** (`app/src/test/`, Robolectric included). Use instrumented tests (`app/src/androidTest/`)
  for what needs a device: end-to-end journeys and Firebase.
- Reuse the fakes in `app/src/sharedTest/` (`FakeAuthRepository`, ...) before writing new ones.
- UI tests find elements by **test tags** (`Modifier.testTag(...)`), declared in a `…TestTags` object next to the screen.
  Never by pixel position or screen coordinates.
- Keep **one `@Preview` per screen**, showing its main state.

Before pushing, run:

```bash
./gradlew ktfmtCheck   # formatting
./gradlew check        # unit tests + lint
```

If your change touches code covered by instrumented tests, start an Android emulator and the Firebase emulators, then run:

```bash
./gradlew connectedDebugAndroidTest
```

## 6. Commits

We follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

- Types: `feat`, `fix`, `refactor`, `test`, `docs`, `style`, `build`, `ci`, `chore`.
- Description in the imperative mood, lowercase, no trailing period, first line at most 72 characters.
- Use the body to explain *why* when it is not obvious.
- The issue is linked from the PR. A `Refs #12` footer in a commit is allowed but not required.
- Keep commits small and focused, and push regularly.
- Stage only the files you changed: no `git add .` or `git add -A`.
- If an AI agent wrote part of the change, credit it with a `Co-authored-by:` footer.

## 7. Pull Requests

- One issue, one focused PR. Aim for **fewer than 500 added lines, tests included**. Above 1000 lines, agree with
  your reviewer first or split the feature into a **merge stack** (branches that build on each other).
- Open a draft PR early if you want feedback before the work is complete.
- The description says what changed and why, shows screenshots for UI changes, and **links the issue** (`Closes #12`).
- Request a review from your **assigned reviewer** (see [Team & Roles](https://github.com/cs311-artista/artista/wiki/Team-&-Roles#who-reviews-whom)).
- Merge once you have **at least one approving review** and **CI is green**. CI runs after you push, so the rule is
  "green before merging", not "green before pushing".
- Keep your branch up to date with `main` and resolve conflicts before merging.

## 8. Code reviews

The reviewer checks that:

- the change matches the issue's acceptance criteria;
- it follows the architecture and conventions of section 4;
- it comes with meaningful tests, and CI is green;
- it leaves no dead code, hardcoded values or missing KDoc;
- the code is readable without the author explaining it.

Review assigned PRs promptly so nobody stays blocked. The Scrum Master makes sure reviews happen in time.
The author answers every comment, by fixing it or by explaining why not.

## 9. Working with AI agents

AI agents (Claude Code, Copilot, ...) are welcome, within these rules:

- Agents read [`AGENTS.md`](https://github.com/cs311-artista/artista/blob/main/AGENTS.md). Keep it up to date when the conventions or the repository map change.
- Agents write code and tests and run local builds. Humans commit, push, open and review PRs, and manage issues.
- Credit the agent: a `Co-authored-by:` footer in the commit and a `Co-authored-by:` comment at the top of each file it created or modified.
- **You own every line you submit.** Review the agent's diff as carefully as a teammate's. "The agent wrote it" is not a defense.

## 10. Definition of done

Check each box before merging:

- [ ] The feature matches the acceptance criteria of its issue.
- [ ] Tests are written and included in the PR.
- [ ] `./gradlew ktfmtCheck` and `./gradlew check` pass.
- [ ] Instrumented tests pass (`./gradlew connectedDebugAndroidTest`) if the change touches code they cover.
- [ ] New public classes and functions have KDoc. No dead code is left.
- [ ] The PR links its issue and has at least one approving review.
- [ ] CI is green.
