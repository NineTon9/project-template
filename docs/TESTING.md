# Testing — NineTon9 Community

## Strategy and current status

No application or test runner has been selected. Adopting projects must define commands, environments, and ownership here. Choose checks based on behavioral risk; coverage numbers alone do not establish correctness.

## Verification levels

| Level | Purpose and evidence |
| --- | --- |
| Static checks | Formatting, linting, type checks where supported, and dependency review |
| Unit | Domain rules, edge cases, and deterministic error handling |
| Integration | Contracts with storage, services, devices, or operating-system interfaces |
| End-to-end | Critical user or consumer workflows, including representative failures |
| Nonfunctional | Applicable accessibility, security, performance, resilience, and compatibility targets |
| Documentation | Valid links, usable examples, accurate setup instructions, and valid configuration snippets |

Use synthetic, minimal fixtures. Isolate state, control time and randomness where relevant, and clean up resources. Avoid production dependencies and secrets. Explain any external service requirement and how contributors can use a safe substitute.

## Acceptance criteria

Before implementation, describe observable results and failure behavior. For example: “Given invalid input, the operation reports the invalid field, preserves valid input where applicable, and makes no unintended state change.” This is an example, not an implemented feature.

Map each criterion to automated checks or repeatable manual steps. Test authorization boundaries, empty and invalid input, retries, interrupted operations, and compatibility where applicable. For a regression, demonstrate that the check detects the original defect when feasible.

## Project execution matrix — pending

| Check | Command or manual procedure | Environment and expected result |
| --- | --- | --- |
| Formatting and static analysis | TODO | TODO |
| Unit and integration | TODO | TODO |
| Critical workflows | TODO | TODO |
| Accessibility | TODO | TODO |
| Security and dependency review | TODO | TODO |
| Performance and compatibility | TODO | TODO |

Record justified exclusions instead of implying every category is implemented. Select CI tooling separately; this template does not install workflows.

## Accessibility review

For web and mobile interfaces, combine automated checks with manual review of keyboard or alternative input, focus order and visibility, screen reader names and announcements, contrast, zoom or text scaling, non-color status cues, touch targets, and reduced motion. Check error recovery and important workflows on relevant devices. Document the project's chosen accessibility standard and target level before release.

For APIs, libraries, or command-line tools, assess readable documentation, actionable errors, output that does not rely solely on color, and effects on downstream interfaces. Record “not applicable” with a reason for UI-only checks.

## Evidence and completion checklist

- [ ] Acceptance criteria and relevant failure cases pass.
- [ ] Commands or manual steps, revision, environment, and results are recorded in the PR.
- [ ] Relevant platform and compatibility combinations are covered.
- [ ] Accessibility checks are complete or exclusions are explained.
- [ ] Logs, screenshots, and fixtures are sanitized; screenshots have descriptive context.
- [ ] Updated examples and Markdown links are verified.
- [ ] Skipped checks and known defects have a rationale and follow-up owner.

Investigate flaky tests; do not conceal failures by repeated reruns. If a test must be quarantined, record the reason, owner, and restoration criteria. Update this guide when changing test tools or required checks.
