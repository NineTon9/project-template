# Contributing to NineTon9 Community

**Engineer the Extraordinary.** We welcome clear problem reports, documentation improvements, thoughtful design discussions, and focused implementation contributions. Follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Before you begin

- Read the [setup guide](docs/SETUP.md) and relevant architecture decisions.
- Search existing issues and pull requests to avoid duplicate work.
- Use the appropriate issue form; explain the problem, constraints, and testable acceptance criteria.
- Discuss substantial changes with maintainers before committing to implementation.
- Keep vulnerabilities private and follow [Security](SECURITY.md).
- The [license decision](README.md#licensing) is pending. Maintainers must clarify contribution and distribution terms before accepting external code. Do not add a license or third-party material without approval and permission.

## Contribution standards

Keep changes focused and explain their user or operational value. Follow the selected ecosystem's conventions and `.editorconfig`; document exceptions. Prefer understandable interfaces, explicit errors, and minimal dependencies. Describe compatibility implications and migration steps. Never commit credentials, private user data, or production logs. Use synthetic fixtures and sanitized diagnostic output.

Treat accessibility as part of design and review: consider keyboard and assistive technology access, readable content, error messages, contrast, and alternatives to motion or sensory-only cues. For changes without a user interface, explain any effects on clients, generated documentation, or accessible error handling.

## Branch naming

Create a branch from the repository's current default branch. Use lowercase words separated by hyphens:

```text
<type>/<short-description>
<type>/<issue-number>-<short-description>
```

Use `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, or `chore`. Examples: `docs/setup-guide`, `fix/42-validation-message`. Issue numbers are optional; examples do not refer to existing work. Do not commit directly to the shared default branch.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>[optional scope][!]: <short description>

[optional explanation]

[optional footers]
```

Use `feat` for new behavior, `fix` for defects, and descriptive types such as `docs`, `test`, or `chore` for other work. For example: `docs(setup): explain local configuration`. Mark breaking changes with `!` or a `BREAKING CHANGE:` footer and explain migration requirements. A commit should represent one coherent change.

## Pull request workflow

1. Fork the repository or create a branch if you have access; follow the branch convention above.
2. Establish observable acceptance criteria with the issue or PR description.
3. Implement the smallest complete change and update affected documentation.
4. Run applicable checks from [Testing](docs/TESTING.md). Record commands, environments, and results; explain unavailable checks.
5. Open a draft PR early when design feedback is useful. Link related issues and use closing keywords only when the change fully resolves them.
6. Complete the PR template, including accessibility, security, compatibility, and rollout considerations. Mark irrelevant checks as not applicable with a reason.
7. Request maintainer review, address feedback, and rerun checks affected by revisions. Never resolve a reviewer's concern without explaining the resolution.
8. Maintainers merge after review and relevant checks pass, using the repository's documented merge strategy. If squashing, use a Conventional Commit title.

## Definition of done

- Acceptance criteria are satisfied, including relevant failure and edge cases.
- Tests or documented manual evidence demonstrate the changed behavior.
- Accessibility impact is evaluated and applicable checks pass.
- Setup, usage, interface, and operational documentation reflect the change.
- Notable user-facing changes appear under Unreleased in [Changelog](CHANGELOG.md).
- Compatibility, security, privacy, and dependency implications are addressed.
- Remaining limitations and follow-up work are explicitly recorded.

Review the work respectfully and explain the reason behind requested changes. Response times depend on maintainer availability; this template makes no service-level commitments.
