# Open QA Agent (Team 3): rules for Claude Code

Open QA Agent is an open-source, clean-room alternative to commercial AI QA platforms such as ContextQA: AI-assisted test creation, execution and reporting.

**Stack:** To be decided by the PM in REQUIREMENTS.md and approved by the CTO
**CTO / approver:** Sakshi. Nothing merges without CTO approval.

## The workflow (always in this order)

1. **Spec first.** The `pm` agent writes or updates stories in `REQUIREMENTS.md`. Each story has an ID (`OQ-<n>`) and acceptance criteria IDs (`OQ-<n>.AC<m>`).
2. **CTO approval before code.** The spec's status line must read `Approved by CTO` (with a date) before any product code is written. If it does not, stop and ask.
3. **One story per branch and PR.** The `developer` agent implements a single story on a branch named `oq-<n>-short-name`, opens a PR that lists the AC IDs it covers, and keeps CI green.
4. **Tester verifies.** The `tester` agent checks every AC ID with evidence (command output, test name, screenshot) and posts a verification table on the PR. Failures go back to the developer as bug reports, not fixes.
5. **CTO merges.** Only after CI is green and the tester has signed off.

## Rules

- No product code without an approved spec. Scaffolding, docs and CI config are fine.
- CI must be green before review. Never skip, disable or delete a test to get green.
- No secrets in the repo. Keys come from environment variables; `.env` is gitignored.
- Keep PRs small: one story, its tests, and doc updates.
- Update README and CLI help for any new command or config.
- **Clean room only.** The PM may study the reference product's *public* website, marketing pages and public docs to write a feature spec in our own words. Nobody copies its code, front-end bundles, prompts, branding, logos, screenshots, copy text or data.
- Never call, scrape or reverse-engineer the reference product's private or authenticated APIs, and never bypass its terms of service or any access control.
- The Developer works only from REQUIREMENTS.md, never from the reference product directly.
- Everything we ship is our own original work under the repo's open-source license.

## Agents

| Agent | Writes | Never |
|---|---|---|
| `pm` | `REQUIREMENTS.md`, `docs/` | writes or edits code |
| `developer` | code, tests, CI, docs for its story | changes requirements or marks its own story verified |
| `tester` | verification reports and bug reports (as PR comments or `docs/test-reports/`) | edits application code or tests to make them pass |

Use them explicitly, for example: "use the pm agent to split OQ-3 into tasks", "use the developer agent to build OQ-1", "use the tester agent to verify OQ-1".

## Definition of done (per story)

- Every AC ID is covered by at least one automated check.
- The tester has verified every AC ID with evidence.
- CI is green and the CTO has merged the PR.
