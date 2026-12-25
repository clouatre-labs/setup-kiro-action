# AI Policy

AI coding tools are used in this project, but correctness is established by verification, not by trust in a draft, human or machine. Every submitted change has exactly one accountable author: a human. Automated dependency bots are the only exception.

## For contributors

- You may use AI tools to draft, refactor, explore, or validate changes. You remain the author: you must be able to explain and defend every change, and you must run the test suite and validation harness yourself before requesting review. "The tool said it works" is not a test.
- Every PR must implement one validated issue. Out-of-scope changes are rejected on scope, regardless of quality.
- Do not attribute AI involvement anywhere in a contribution: no `Assisted-by:` trailers, no `Co-authored-by:` credit for AI systems, no disclosure of tooling in commit messages or PR descriptions. Tool assistance is never a defense for a defect. Copyright and responsibility for every change rest with the person whose GPG-signed `Signed-off-by` certifies the DCO.
- Write code that is readable and maintainable. Prefer simple, direct solutions. If a change cannot be explained clearly, simplify it.
- AI-generated text in issues, discussions, or review replies must be verified and edited by a human before posting; you own its content.
- Regenerating a submission without engaging review feedback is a violation, not a response. Repeated iterations of this kind count against the contribution.

## For reviewers

- Approval rests on a validated issue with acceptance criteria, green CI (format, lint, tests, conventional commits, signed commits), and targeted human review of high-risk surfaces: security, public API, authentication, data handling, and dependencies.
- Reviewers verify intent and risk, not every line. The contributor owns every line.
- Close on the rule, never on suspicion. "This changes files the issue does not touch" or "the author could not explain this function" are enforceable; "this looks AI-generated" is not.

We reserve the right to close PRs that do not meet these standards without review. Repeated violations or patterns of low-effort AI-generated submissions may result in restrictions on future contributions.
