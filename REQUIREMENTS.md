# Open QA Agent: Requirements Document

**Status:** Draft v0.1, awaiting CTO approval (no code until approved)
**Author:** PM agent | **Approver:** CTO (Sakshi) | **Date:** 2026-12-16

---

## 1. Purpose and portfolio value

Open QA Agent is an open-source, clean-room tool for AI-assisted web testing. A QA engineer describes tests in plain English (or asks an AI provider to draft them from a user story or a URL), runs them in real browsers with Playwright, and gets an HTML and JUnit report with screenshots and traces. When a locator breaks because the UI changed, the tool tries to find the intended element, but it never hides that: every heal is written to a reviewable record and only becomes permanent when a human accepts it. Failures are classified by likely root cause, flaky tests are flagged, and failures can be exported as bug reports through a pluggable exporter.

The whole tool runs offline in CI with a deterministic mock AI provider, so no API key is ever required to build, test or demo it.

For a QA engineer's portfolio it shows, in one repo: Playwright test execution across browsers, a test DSL and parser, AI test generation with guardrails and human review, self-healing locators done transparently, visual and API testing, failure triage and flaky detection, standard reporting formats, CI integration, and clean extension points.

## 2. Clean-room research summary

Research was limited to the reference product's public marketing pages, found through a normal web search and fetched without logging in. No authenticated pages, private APIs, front-end bundles, prompts or screenshots were accessed or copied. Capabilities below are described in our own words. Sources are listed in the Appendix.

| # | Capability the reference product publicly advertises (our wording) | Our story | How Open QA Agent differs |
|---|---|---|---|
| R1 | AI drafts test cases from an application flow, tickets, designs or requirement documents, including edge and failure cases | OQ-4 | Output is a declarative plain-English case file, never executable code. Drafts land in a `draft` state and need human acceptance. Offline mock provider is the default. |
| R2 | Tests described in plain language instead of scripts | OQ-3 | Small, documented, deterministic step grammar that is versioned in git and validated before running. |
| R3 | Crawling an application to map its pages and flows | OQ-5 | Same-origin only, page cap, honours `robots.txt`, writes a JSON site map you can inspect. |
| R4 | Recording browser sessions into tests (browser extension) | OQ-6 | Local headed-browser recorder from the CLI, no extension, no cloud. |
| R5 | Parallel runs across Chrome, Firefox, Safari and Edge | OQ-7 | Uses Playwright's Chromium, Firefox and WebKit engines locally. No device cloud. |
| R6 | Automatic repair of broken locators and steps when the UI changes | OQ-8 | Every heal is logged with old and new locator, the signals used and a confidence score. Heals are never written back to test files silently; a human must accept them. |
| R7 | Visual regression testing | OQ-9 | Local baseline images in the repo, pixel diff with a configurable threshold. |
| R8 | REST and GraphQL API testing | OQ-10 | REST in v1 via declarative API case files; GraphQL is a later story. |
| R9 | Root cause explanation for failed runs | OQ-12 | Rule-based classifier first (deterministic, offline), optional AI summary on top. |
| R10 | Stability metrics and flaky test insight | OQ-13 | Retry-based flaky flag plus flip rate from local run history. |
| R11 | Run logs, replay, video, traces, screenshots, dashboards and release quality reports | OQ-11 | Self-contained static HTML report and JUnit XML. No hosted dashboard in v1. |
| R12 | CI/CD integration (for example GitHub Actions, Jenkins) | OQ-14 | Documented exit codes and a ready-to-copy GitHub Actions workflow. |
| R13 | Sending bugs and results to issue trackers and chat tools | OQ-15, OQ-16 | Pluggable exporter interface. v1 ships a generic JSON file and webhook exporter. An adapter for Team 2's tracker comes later. |
| R14 | Controlling tests from IDEs and AI coding tools over MCP | OQ-18 | Could-have; a minimal local MCP server exposing run and report. |
| R15 | Pull request review with targeted regression tests | OQ-19 | Could-have; tag-based selection driven by changed file paths. |
| R16 | Accessibility, performance, security and database testing | OQ-17 (accessibility only) | Accessibility scan is a Could. Performance, security scanning and database testing are out of scope. |
| R17 | Mobile real-device testing, enterprise packaged apps (ERP, CRM), AI agent testing, production session monitoring, self-hosted enterprise deployment | None | Out of scope for v1 (see section 6). |

## 3. Personas

- **CTO / Reviewer (Sakshi):** Owns the quality bar and approves specs and merges. Wants proof that AI output and healed locators were reviewed by a human, and that CI is reproducible without secrets.
- **QA Engineer:** Writes and maintains plain-English cases, asks the AI to draft new ones, reviews drafts and heals, reads reports and triages failures. Uses the tool locally on Windows, macOS or Linux.
- **Developer adding tests to CI:** Not a testing specialist. Wants to drop a config file and a workflow into their repo, get a clear pass/fail exit code, and read a report link when something breaks.
- **CI Pipeline (GitHub Actions):** Non-interactive actor. Runs headless with the mock provider and no network beyond the app under test, relies on exit codes and machine-readable outputs (JUnit XML, JSON), and uploads the report as an artifact.

## 4. Epics and user stories

Priority key: **Must** = required for v1, **Should** = expected unless time runs out, **Could** = nice to have.

CLI name used below is `oqa` (placeholder, see open question Q3). "Run directory" means `runs/<run_id>/`, where `run_id` is a sortable timestamp plus short random suffix.

Exit code contract used across stories (defined fully in OQ-14):
`0` all selected tests passed, `1` one or more tests failed, `2` usage or configuration error, `3` infrastructure error (browser could not launch, app under test unreachable).

### Epic A: Foundation

**OQ-1 Project init and configuration** (Must)
As a developer adding tests to CI, I want one command that scaffolds a working Open QA Agent project with a validated config file, so that I can start testing my app in minutes.
- OQ-1.AC1: Given an empty directory, When I run `oqa init`, Then it creates `oqa.yaml`, `qa/cases/example.case.yaml`, `qa/api/` and `qa/baselines/` directories, and appends `runs/` and `.env` to `.gitignore` (creating it if missing), and exits 0.
- OQ-1.AC2: Given `oqa.yaml` already exists, When I run `oqa init` without `--force`, Then no file is changed and it exits 2 with a message naming the existing file.
- OQ-1.AC3: Given a valid `oqa.yaml` with `base_url`, `browsers`, `workers`, `timeout_ms`, `provider` and `heal` keys, When I run `oqa config validate`, Then it exits 0 and prints the resolved config.
- OQ-1.AC4: Given an `oqa.yaml` with an unknown key, a wrong type, or a missing `base_url`, When I run `oqa config validate`, Then it exits 2 and prints the key path and the reason for each error.
- OQ-1.AC5: Given a config value written as `${NAME}`, When the config is loaded, Then it is replaced by the environment variable `NAME`; if `NAME` is unset, Then validation exits 2 naming the variable.
- OQ-1.AC6: Given any config value whose key contains `key`, `token`, `secret` or `password` and whose value is a literal (not `${...}`), When I run `oqa config validate`, Then it exits 2 with a message telling the user to move the value to an environment variable.
- OQ-1.AC7: Given the installed tool, When I run `oqa --help`, Then every subcommand in this document that has been implemented is listed with a one-line description, and `oqa --version` prints the package version.

**OQ-2 Bundled demo target app** (Must)
As a QA engineer, I want a small bundled web app with switchable regressions and UI variants, so that I can demo and test every feature offline against a known target.
- OQ-2.AC1: Given the repo, When I run `oqa demo-app` (default port 5055, overridable with `--port`), Then a local app serves at least: a login page, a product list, a cart with add/remove and a total, and a JSON REST API under `/api/` for products and cart.
- OQ-2.AC2: Given `OQA_DEMO_BUG=<name>` set to one of at least 4 documented regressions (for example `login_accepts_wrong_password`, `cart_total_off_by_one`, `remove_item_noop`, `api_returns_500_on_cart`), When the app starts, Then exactly that defect is active and `GET /__demo/state` returns its name as JSON.
- OQ-2.AC3: Given `OQA_DEMO_UI_VARIANT=renamed_ids`, When the app starts, Then element ids and test ids change but visible labels and behaviour stay the same (used by OQ-8).
- OQ-2.AC4: Given `OQA_DEMO_UI_VARIANT=restyled`, When the app starts, Then the layout and colours visibly change without behaviour change (used by OQ-9).
- OQ-2.AC5: Given an unknown value for `OQA_DEMO_BUG` or `OQA_DEMO_UI_VARIANT`, When the app starts, Then it exits non-zero and lists the valid values.
- OQ-2.AC6: Given the repo, When I look in `examples/demo/`, Then a ready `oqa.yaml`, at least 5 plain-English cases, 2 API cases and 2 markdown user stories for the demo app exist, and running `oqa run` there against the clean app exits 0.

### Epic B: Test authoring

**OQ-3 Plain-English test cases** (Must)
As a QA engineer, I want to write tests as plain-English steps in a YAML case file, so that tests are readable by non-programmers and reviewable in a pull request.
- OQ-3.AC1: Given a case file with `name`, optional `tags`, and a `steps` list, When it is parsed, Then each step must match one of the documented step forms, at minimum: `go to "<path or url>"`, `click "<target>"`, `type "<text>" into "<target>"`, `select "<option>" in "<target>"`, `press "<key>"`, `wait for "<target>"`, `expect "<target>" to be visible`, `expect "<target>" to contain "<text>"`, `expect url to contain "<text>"`, `expect title to be "<text>"`, and `take screenshot "<name>"`.
- OQ-3.AC2: Given a `<target>`, When it is resolved, Then the resolver tries, in order: accessible role and name, label text, placeholder, visible text, test id, then a raw CSS selector if the target is prefixed with `css=`; the strategy that matched is recorded in the step result.
- OQ-3.AC3: Given a case file with an unrecognised step, When I run `oqa validate qa/cases`, Then it exits 2 and prints the file path, line number and the closest valid step form.
- OQ-3.AC4: Given all case files are valid, When I run `oqa validate qa/cases`, Then it exits 0 and prints the number of cases and steps.
- OQ-3.AC5: Given `${NAME}` inside a step string, When the case runs, Then it is replaced from the environment, and the value is masked as `***` in logs and reports if `NAME` matches the secret pattern from OQ-1.AC6.
- OQ-3.AC6: Given the docs, When I open `docs/step-reference.md`, Then every supported step form is listed with one example, and a unit test asserts the documented list equals the parser's list.

**OQ-4 AI test generation from a user story or URL** (Must)
As a QA engineer, I want the tool to draft plain-English cases from a user story or a page URL, so that I get a useful starting suite quickly without writing every step by hand.
- OQ-4.AC1: Given a markdown story with acceptance criteria IDs, When I run `oqa generate --from-story <file>`, Then one or more case files are written to `qa/generated/`, each containing `status: draft`, `source` (file path), `criterion_id`, `provider`, `model` and a one-sentence `rationale`.
- OQ-4.AC2: Given a reachable URL, When I run `oqa generate --from-url <url>`, Then the tool loads the page in a headless browser, extracts a summary of forms, links, buttons and headings, and writes draft cases to `qa/generated/` with the same metadata (with `source` set to the URL).
- OQ-4.AC3: Given `ANTHROPIC_API_KEY` is unset, When I generate, Then the deterministic mock provider is used, and running the same command twice on the same input produces byte-identical files.
- OQ-4.AC4: Given `ANTHROPIC_API_KEY` is set, When I generate without `--provider`, Then the Claude provider with model `claude-sonnet-5-5` is used; `--provider mock|claude` always overrides auto-detection.
- OQ-4.AC5: Given any provider output, When it is saved, Then it must pass the OQ-3 validator; any draft that does not is discarded, the reason is logged, and the command exits 1 if zero valid drafts remain.
- OQ-4.AC6: Given the Claude provider returns an error or times out (default 60 s), When I generate, Then the command exits 3 with a clear message and writes no partial files.
- OQ-4.AC7: Given draft cases, When I run `oqa run` without `--include-drafts`, Then drafts are not executed; When I run `oqa accept <case-file>`, Then the file moves to `qa/cases/`, `status` becomes `accepted`, and `accepted_by` (from `--reviewer` or git user name) and `accepted_at` are added.
- OQ-4.AC8: Given generation runs, When it completes, Then the prompt template version, provider, model, input hash and output file names are written to `runs/<run_id>/generation.json` (the API key is never written anywhere).

**OQ-5 Crawler that discovers pages and flows** (Should)
As a QA engineer, I want to crawl my app and get a map of its pages and forms, so that I know what to cover and can feed it into generation.
- OQ-5.AC1: Given a base URL, When I run `oqa crawl <url> --max-pages 20`, Then a breadth-first, same-origin crawl visits at most 20 pages and writes `runs/<run_id>/sitemap.json` listing for each page: URL, title, HTTP status, links found, and forms with their fields.
- OQ-5.AC2: Given links to other origins, When crawling, Then they are recorded but never visited.
- OQ-5.AC3: Given a `robots.txt` that disallows a path, When crawling, Then that path is not visited and is listed under `skipped` with reason `robots`.
- OQ-5.AC4: Given the demo app, When I run `oqa crawl http://localhost:5055 --generate`, Then the crawl output is passed to OQ-4 and at least one draft case is created per discovered form.
- OQ-5.AC5: Given `--max-depth N`, When crawling, Then no page deeper than N links from the start URL is visited.

**OQ-6 Local browser recorder** (Could)
As a QA engineer, I want to record a flow by clicking through my app, so that I can capture a case without typing every step.
- OQ-6.AC1: Given `oqa record <url> --out qa/cases/<name>.case.yaml`, When I interact with the headed browser and close it, Then a valid OQ-3 case file is written with one step per navigation, click, typed input and select.
- OQ-6.AC2: Given recorded targets, When saved, Then each target uses the most stable available strategy from OQ-3.AC2 (role and name before CSS).
- OQ-6.AC3: Given a scripted recording session in the test suite (events driven by Playwright against the demo app), When the recorder runs, Then the output file matches a committed expected file.

### Epic C: Execution

**OQ-7 Cross-browser parallel execution with Playwright** (Must)
As a QA engineer, I want to run my cases headless across Chromium, Firefox and WebKit in parallel, so that I get fast, broad coverage from one command.
- OQ-7.AC1: Given valid accepted cases, When I run `oqa run`, Then every case in `qa/cases/` runs in each browser listed in `oqa.yaml` and the command exits 0 if all pass and 1 if any fail.
- OQ-7.AC2: Given `--browser chromium|firefox|webkit` (repeatable), When I run, Then only those browsers are used, overriding config.
- OQ-7.AC3: Given `--workers N`, When I run, Then at most N cases run at once, each in an isolated browser context, and results do not depend on order (a test runs the shipped demo suite with `--workers 1` and `--workers 4` and compares pass/fail per case).
- OQ-7.AC4: Given `--tag <t>` or `--grep <text>`, When I run, Then only cases with that tag or with names containing that text are run; if none match, Then it exits 2.
- OQ-7.AC5: Given a step exceeds `timeout_ms` (default 10000), When it runs, Then the step fails with a `timeout` error naming the step and target, and the case continues to teardown.
- OQ-7.AC6: Given the base URL is unreachable, When I run, Then it exits 3 before running any case, with a message naming the URL.
- OQ-7.AC7: Given `--headed`, When I run locally, Then browsers are visible; default is headless.

**OQ-8 Self-healing locators with a reviewable heal record** (Must)
As a QA engineer, I want broken targets to be recovered when the intended element is still clearly present, with every recovery logged for my review, so that small UI changes do not break my suite but nothing is changed behind my back.
- OQ-8.AC1: Given a step whose target no longer matches, When `heal: report` is set (default), Then the healer scores candidate elements using visible text, accessible role and name, label, attributes and position relative to the last known neighbours, and uses the best candidate only if its confidence is at or above `heal_threshold` (default 0.8).
- OQ-8.AC2: Given a heal is used, When the step finishes, Then one entry is appended to `runs/<run_id>/heals.json` with: heal id, case file, line number, browser, original target, chosen locator, confidence, the signals that matched, and a screenshot path with the element highlighted.
- OQ-8.AC3: Given a case passed only because of a heal, When the run reports, Then the case status is `passed_healed` (not `passed`), it is shown as such in HTML and as a JUnit `<property name="healed" value="true">`, and the console summary prints the heal count.
- OQ-8.AC4: Given no candidate reaches the threshold, When the step runs, Then the step fails as `locator_not_found` and the top 3 candidates with scores are included in the failure details.
- OQ-8.AC5: Given `heal: off`, When a target breaks, Then no healing is attempted. Given `--fail-on-heal`, When any heal occurs, Then the run exits 1.
- OQ-8.AC6: Given any heal, When the run ends, Then no case file has been modified (verified by file hash before and after).
- OQ-8.AC7: Given heal records, When I run `oqa heal list`, Then pending heals are shown; When I run `oqa heal accept <heal_id> --reviewer <name>`, Then only that case line is rewritten with the new target and the decision is appended to `qa/heal-log.jsonl`; `oqa heal reject <heal_id>` records the rejection and changes no case file.
- OQ-8.AC8: Given the demo app with `OQA_DEMO_UI_VARIANT=renamed_ids` and cases that target by test id, When I run `oqa run`, Then at least one case is `passed_healed`, and with `OQA_DEMO_BUG=remove_item_noop` the related case still fails (healing never masks a real functional bug).

**OQ-9 Visual comparison** (Should)
As a QA engineer, I want to compare screenshots against approved baselines, so that unintended visual changes are caught.
- OQ-9.AC1: Given a `take screenshot "<name>"` step and no baseline, When I run `oqa run --update-baselines`, Then the image is saved to `qa/baselines/<case>/<name>-<browser>.png`.
- OQ-9.AC2: Given a baseline exists, When the case runs, Then the new screenshot is compared pixel by pixel and the step fails if the differing pixel ratio exceeds `visual_threshold` (default 0.01).
- OQ-9.AC3: Given a visual failure, When the report is written, Then baseline, actual and a diff image highlighting changed pixels are saved in the run directory and shown side by side in the HTML report.
- OQ-9.AC4: Given a screenshot step with `mask: ["<target>", ...]`, When compared, Then masked regions are ignored.
- OQ-9.AC5: Given the demo app with `OQA_DEMO_UI_VARIANT=restyled`, When the shipped visual case runs against clean baselines, Then it fails; against the clean app it passes.
- OQ-9.AC6: Given no baseline and no `--update-baselines`, When the case runs, Then the step fails with `baseline_missing` (never silently creates one).

**OQ-10 API testing** (Should)
As a QA engineer, I want to write declarative REST API checks next to my UI cases, so that I can test the backend in the same run and report.
- OQ-10.AC1: Given an API case file in `qa/api/` with `request` (method, path, headers, query, json body) and `expect` (status, headers, JSON path assertions with `equals`, `contains`, `exists`, `type`), When I run `oqa run`, Then it executes and reports alongside UI cases.
- OQ-10.AC2: Given `expect.schema: <path to JSON Schema>`, When the response arrives, Then it is validated and each schema error is listed in the failure.
- OQ-10.AC3: Given `save: {name: <json path>}` in one request, When a later request in the same case uses `${name}`, Then the saved value is substituted.
- OQ-10.AC4: Given the demo app with `OQA_DEMO_BUG=api_returns_500_on_cart`, When the shipped API cases run, Then at least one fails with expected and actual status in the report.
- OQ-10.AC5: Given request and response logging, When headers named `Authorization`, `Cookie` or matching the secret pattern are logged, Then their values are masked as `***`.

### Epic D: Analysis and reporting

**OQ-11 HTML and JUnit reports with evidence** (Must)
As a developer adding tests to CI, I want a readable HTML report and a JUnit XML file with screenshots and traces for every failure, so that I can see what broke without rerunning anything.
- OQ-11.AC1: Given any completed run, When it ends, Then `runs/<run_id>/report.html`, `runs/<run_id>/junit.xml` and `runs/<run_id>/results.json` exist, and `runs/latest` points to (or is a copy of) the newest run.
- OQ-11.AC2: Given `junit.xml`, When validated against the common JUnit XML schema committed in `docs/schemas/junit.xsd`, Then it is valid, with one `<testcase>` per case per browser, failures carrying the error message, and timing in seconds.
- OQ-11.AC3: Given a failed UI step, When the report is written, Then a full-page screenshot and a Playwright trace archive for that case are saved in the run directory and linked from the HTML report and from the JUnit `<system-out>`.
- OQ-11.AC4: Given `report.html`, When opened from disk with no network, Then it renders fully (all CSS, JS and images are inline or relative files in the run directory).
- OQ-11.AC5: Given `report.html`, When the CI job runs an automated accessibility scan (axe-core) on it, Then there are zero violations of impact `serious` or `critical`.
- OQ-11.AC6: Given `results.json`, When validated against `docs/schemas/results.schema.json`, Then it is valid and includes per case: id, browser, status (`passed`, `passed_healed`, `failed`, `skipped`, `flaky`), duration, steps with resolver strategy, and evidence paths.
- OQ-11.AC7: Given a run, When the console summary prints, Then it shows counts per status, total duration and the path to `report.html`.

**OQ-12 Failure root-cause classification** (Should)
As a QA engineer, I want each failure tagged with a likely cause and a short explanation, so that I can triage a red run quickly.
- OQ-12.AC1: Given a failed case, When the run ends, Then a rule-based classifier assigns exactly one category from: `locator_not_found`, `assertion_mismatch`, `timeout`, `navigation_error`, `http_error`, `visual_diff`, `infrastructure`, `unknown`, and stores it with the evidence used in `results.json`.
- OQ-12.AC2: Given each shipped demo regression from OQ-2.AC2, When the matching case fails, Then the category matches the expected category in a committed fixture table (for example `cart_total_off_by_one` gives `assertion_mismatch`, `api_returns_500_on_cart` gives `http_error`).
- OQ-12.AC3: Given `--explain` and an available provider, When the run ends, Then a plain-English summary of at most 3 sentences per failure is added under the category, labelled with provider and model; with the mock provider the summary is deterministic.
- OQ-12.AC4: Given failures across a run, When the HTML report renders, Then failures are grouped by category with counts.

**OQ-13 Flaky test detection** (Should)
As a QA engineer, I want tests that pass only on retry, or flip between runs, flagged as flaky, so that I stop trusting unstable tests and fix them.
- OQ-13.AC1: Given `--retries N` (default 0), When a case fails then passes on a retry, Then its status is `flaky`, all attempts are kept in `results.json`, and the run exits 0 unless `--fail-on-flaky` is set (then 1).
- OQ-13.AC2: Given each run, When it ends, Then one line per case result is appended to `runs/history.jsonl`.
- OQ-13.AC3: Given at least 5 runs in history, When I run `oqa flaky`, Then it lists cases whose pass/fail flip rate over the last `--window` runs (default 10) is above `--threshold` (default 0.2), with their flip rate.
- OQ-13.AC4: Given the demo app with a documented test-only flag `OQA_DEMO_FLAKY=1` that makes one element appear after a random delay with a fixed seed sequence, When the related case runs with `--retries 2`, Then it is reported as `flaky`.

### Epic E: Integration

**OQ-14 CI integration and exit codes** (Must)
As the CI pipeline, I want stable exit codes, machine-readable outputs and a copy-ready GitHub Actions workflow, so that Open QA Agent can gate merges in any repo without an API key.
- OQ-14.AC1: Given the exit code contract (0 pass, 1 test failure, 2 usage or config error, 3 infrastructure error), When each condition is triggered in an integration test, Then the documented code is returned, and the contract is printed by `oqa run --help`.
- OQ-14.AC2: Given `examples/ci/github-actions.yml`, When copied into a repo with an `oqa.yaml`, Then it installs the tool and browsers, runs `oqa run`, and uploads the run directory as an artifact even when tests fail.
- OQ-14.AC3: Given this repo's own CI on push and pull request, When it runs on `ubuntu-latest`, Then it executes lint, unit tests, and an end-to-end job that starts the demo app and runs the demo suite with the mock provider and no secrets, and fails if any of these fail.
- OQ-14.AC4: Given the end-to-end job, When it runs, Then it also asserts the expected failures: the suite exits 1 under at least two `OQA_DEMO_BUG` values and reports `passed_healed` under `OQA_DEMO_UI_VARIANT=renamed_ids`.
- OQ-14.AC5: Given the `CI` environment variable is set, When `oqa run` executes, Then output has no colour codes or interactive prompts, and `--headed` is ignored with a warning.
- OQ-14.AC6: Given the unit test suite, When it runs, Then line coverage of the core package is at least 80% and the CI job fails below that.

**OQ-15 Bug export through a pluggable exporter (JSON file and webhook)** (Must)
As a QA engineer, I want failed cases exported as structured bug reports to a file or a webhook, so that they can flow into any tracker, including Team 2's tracker later.
- OQ-15.AC1: Given a run with failures, When I run `oqa export bugs --run <run_id|latest> --to json --out bugs.json`, Then the file is valid against `docs/schemas/bug.schema.json` and has one bug per failed case per browser with: title, case id, browser, root-cause category (if OQ-12 is present), steps to reproduce (the case steps), expected and actual, environment (base URL, tool version, OS), evidence file paths, and a stable `fingerprint`.
- OQ-15.AC2: Given `--to webhook --url <url>`, When exporting, Then each bug is sent as an HTTP POST with JSON body matching the same schema; a non-2xx response is retried up to 3 times with backoff, and the command exits 1 if any bug could not be delivered, listing which.
- OQ-15.AC3: Given `--header "Name: ${ENV}"`, When exporting to a webhook, Then the header value comes from the environment and is never logged.
- OQ-15.AC4: Given the same failure exported twice, When the fingerprint is computed, Then it is identical (based on case id, browser, failing step and category, not on timestamps), so receivers can de-duplicate.
- OQ-15.AC5: Given the exporter interface documented in `docs/exporters.md`, When a new exporter class is registered under a name, Then `oqa export bugs --to <name>` uses it without changes to core code, proven by a test-only exporter in the unit tests.
- OQ-15.AC6: Given a run with no failures, When exporting, Then nothing is sent, the command prints `0 bugs` and exits 0.
- OQ-15.AC7: Given the CI end-to-end job, When it exports to a local stub webhook server, Then the stub receives the expected number of bugs.

**OQ-16 Adapter for Team 2's bug tracker** (Could)
As a QA engineer, I want failures pushed straight into the bug tracker Team 2 is building, so that our two portfolio projects work together.
- OQ-16.AC1: Given Team 2 publishes a documented create-bug API, When I run `oqa export bugs --to team2 --url <base>`, Then one bug is created per failure using an adapter built on the OQ-15 interface, with the token read only from an environment variable.
- OQ-16.AC2: Given a bug with the same fingerprint already exists in the tracker, When exporting, Then no duplicate is created.
- OQ-16.AC3: Given CI, When the adapter is tested, Then it runs against a local contract stub, not a live service.

**OQ-17 Accessibility scan step** (Could)
As a QA engineer, I want an accessibility check step in my cases, so that obvious accessibility regressions in my app fail the run.
- OQ-17.AC1: Given a step `expect page to have no accessibility violations of impact "<serious|critical>"`, When it runs, Then an axe-core scan runs on the current page and the step fails listing each violation's rule id, impact and target.

**OQ-18 Local MCP server for IDE and AI assistant control** (Could)
As a developer, I want to run cases and read results from my AI coding assistant, so that I can test without leaving the editor.
- OQ-18.AC1: Given `oqa mcp`, When an MCP client connects over stdio, Then tools `list_cases`, `run_cases` (with tag filter) and `get_latest_results` are available and return the same data as the CLI.
- OQ-18.AC2: Given the MCP server, When it starts, Then it exposes no tool that edits case files or accepts heals or drafts.

**OQ-19 Changed-files test selection** (Could)
As a developer adding tests to CI, I want only the cases related to files I changed in a pull request to run, so that PR feedback is faster.
- OQ-19.AC1: Given a mapping in `oqa.yaml` from path globs to tags, When I run `oqa run --changed-since <git ref>`, Then only cases whose tags map to changed files run; if no mapping matches, Then all cases run and a notice is printed.

### Story summary

| ID | Title | Priority |
|---|---|---|
| OQ-1 | Project init and configuration | Must |
| OQ-2 | Bundled demo target app | Must |
| OQ-3 | Plain-English test cases | Must |
| OQ-4 | AI test generation from a user story or URL | Must |
| OQ-5 | Crawler that discovers pages and flows | Should |
| OQ-6 | Local browser recorder | Could |
| OQ-7 | Cross-browser parallel execution | Must |
| OQ-8 | Self-healing locators with a reviewable heal record | Must |
| OQ-9 | Visual comparison | Should |
| OQ-10 | API testing | Should |
| OQ-11 | HTML and JUnit reports with evidence | Must |
| OQ-12 | Failure root-cause classification | Should |
| OQ-13 | Flaky test detection | Should |
| OQ-14 | CI integration and exit codes | Must |
| OQ-15 | Bug export through a pluggable exporter | Must |
| OQ-16 | Adapter for Team 2's bug tracker | Could |
| OQ-17 | Accessibility scan step | Could |
| OQ-18 | Local MCP server | Could |
| OQ-19 | Changed-files test selection | Could |

Suggested build order for Must stories: OQ-1, OQ-2, OQ-3, OQ-7, OQ-11, OQ-14, OQ-8, OQ-4, OQ-15.

## 5. Non-functional requirements

- **NFR-1 Offline by default:** All Must stories, the demo and CI run with no API key and no network access beyond localhost (package and browser installation excepted). The mock provider is the default whenever `ANTHROPIC_API_KEY` is unset.
- **NFR-2 Determinism:** The mock provider, the rule-based root-cause classifier, and the flaky demo flag are deterministic. The same inputs produce the same `results.json` apart from timestamps, durations and run ids, which a test verifies by normalising those fields and diffing two runs.
- **NFR-3 No secrets in repo:** Keys and tokens are read only from environment variables. `.env` is gitignored. Config validation rejects literal secrets (OQ-1.AC6). Secrets are masked in logs, reports and exports. The default CI job uses no repository secrets. A secret scanner (for example gitleaks) runs in CI.
- **NFR-4 AI output safety and review:** AI providers only ever produce declarative case files that pass the OQ-3 validator. The tool never executes AI-generated code. Generated drafts do not run in the main suite until a human accepts them (OQ-4.AC7). Heals are never applied to case files without a human decision (OQ-8.AC6, OQ-8.AC7). Prompts and provider settings are versioned in the repo and recorded per generation run.
- **NFR-5 Data sent to AI providers:** Only the story text or the extracted page summary is sent. No cookies, credentials, environment values or screenshots are sent in v1. This is documented in the README.
- **NFR-6 License:** MIT. All code, prompts, docs and demo content are original work. Third-party dependencies must have MIT, BSD, Apache-2.0 or similarly permissive licenses, checked in CI.
- **NFR-7 Cross-platform:** The CLI works on Windows 11, macOS and Ubuntu (Python 3.12 if the recommended stack is approved). CI runs unit tests on all three operating systems and the end-to-end job on Ubuntu. File paths in outputs use forward slashes in JSON and native separators on disk.
- **NFR-8 Performance:** The shipped demo suite (at least 5 UI cases and 2 API cases) completes on Chromium in under 60 seconds with `--workers 4` on a GitHub Actions `ubuntu-latest` runner. The full CI pipeline finishes in under 10 minutes. Tool overhead per step (excluding browser time) stays under 50 ms on average.
- **NFR-9 Accessibility of our report:** `report.html` meets WCAG 2.1 AA for colour contrast, uses semantic headings and tables, works with keyboard only, and never uses colour alone to show status (text labels like `FAILED` always appear). Checked by OQ-11.AC5.
- **NFR-10 Respectful crawling:** The crawler and URL generator stay on the configured origin, honour `robots.txt`, send a generic user agent naming the tool, and default to at most 2 requests per second.
- **NFR-11 Docs:** README with quickstart (under 5 commands from clone to report), architecture diagram, exit code table, config reference, step reference and exporter guide. CLI `--help` is kept in sync with the README.
- **NFR-12 Clean room:** No code, text, prompts, branding, logos, screenshots or data from the reference product. The developer works only from this document.

## 6. Out of scope (v1)

- Native mobile app testing and real-device or device-cloud execution (browser mobile viewport emulation may be added later as a Could).
- Load, performance and stress testing; security or penetration scanning; database testing.
- Testing of packaged enterprise apps (ERP, CRM) and testing of AI agents or chatbots.
- Production session monitoring and turning user sessions into tests.
- A hosted service, multi-user accounts, roles, or a live web dashboard. Reports are static files.
- GraphQL API testing (candidate for v2).
- A browser extension recorder (the Could recorder in OQ-6 is CLI-driven only).
- Direct integrations with commercial trackers and chat tools (Jira, Slack and similar). v1 offers JSON and webhook export only.
- AI providers other than the mock and Claude.
- Automatic code fixes or pull requests generated by AI.
- Production-grade sandboxing (containers or VMs) for executing tests; not needed because AI output is declarative only.

## 7. Open questions for the CTO

Each question has the PM's recommended answer. Please confirm or change.

1. **Tech stack.** Options: (a) Python 3.12 + Playwright for Python + pytest (unit and integration tests) + Typer (CLI) + Jinja2 (HTML report) + Flask (demo app); (b) TypeScript + Playwright Test + Node 22.
   **Recommendation: (a) Python 3.12.** It matches the sibling TrustGate project so skills and patterns carry over, Python is the most common language in QA job postings alongside Java, the Anthropic Python SDK is first-class, and the test DSL means users never need to write Python themselves. Trade-off: Playwright's built-in HTML reporter and trace viewer integrate more tightly in TypeScript, but we only need trace files, which Python Playwright produces the same way.
2. **v1 scope cut.** **Recommendation:** v1 = the 9 Must stories (OQ-1, 2, 3, 4, 7, 8, 11, 14, 15). Should stories (OQ-5, 9, 10, 12, 13) follow in v1.1 in that order of value: OQ-10, OQ-12, OQ-13, OQ-9, OQ-5. Could stories only if time remains.
3. **Project name and branding.** It must be our own and must not resemble the reference product's name or style. **Recommendation:** keep "Open QA Agent" as the repo name and use `oqa` as the CLI and package name, with a plain text logo. Check PyPI and GitHub for name clashes before first release.
4. **Demo target app.** **Recommendation:** a bundled tiny shop app (login, products, cart, REST API) with switchable regressions and UI variants, as in OQ-2. It keeps CI offline and lets us prove each feature. Optionally also show a public practice site in the README, but never in CI.
5. **Integration with Team 2's tracker in v1.** **Recommendation:** no direct integration in v1. Ship the generic JSON and webhook exporter (OQ-15) and agree the bug JSON schema with Team 2 now, so their tracker can accept our webhook as-is. A dedicated adapter (OQ-16) follows once their API is stable.
6. **LLM provider policy.** **Recommendation:** mock provider is the default and the only one used in CI; Claude (`claude-sonnet-5-5`) is opt-in via `ANTHROPIC_API_KEY` locally. CI never uses a repository API key in v1. Only story text or page summaries are sent (NFR-5). No other providers in v1, but the provider interface is pluggable.
7. **Heal policy default.** **Recommendation:** `heal: report` with threshold 0.8 by default (heal during the run, mark the case `passed_healed`, require human acceptance to persist), and recommend `--fail-on-heal` for release branches.
8. **Browser matrix in CI.** **Recommendation:** Chromium only in the per-push end-to-end job to stay fast, with a nightly or manually triggered job running Chromium, Firefox and WebKit.

## 8. Definition of done

A story is done when:
- Every AC is covered by at least one automated check (unit, integration or end-to-end test), and the test name references the AC ID.
- The tester agent has verified each AC ID with evidence (command output, test name, report or screenshot) and posted a verification table on the PR.
- The PR covers one story, lists its AC IDs, and is merged by the CTO with CI green (lint, unit tests on all three OSes, offline end-to-end job, secret scan, license check).
- README, config reference, step reference and CLI `--help` are updated for any new command, step or config key.
- No secrets, no AI-generated code execution, and no silent heals were introduced.

v1 is done when all Must stories are done, a fresh clone on Windows, macOS and Linux can go from `pip install` to a generated HTML report against the demo app with no API key, the CI pipeline passes in under 10 minutes, and the CTO has signed off on a recorded demo walkthrough.

## Appendix: Public sources consulted

All accessed 2026-12-16 without logging in. Only public marketing pages were read; content was summarised in our own words and nothing was copied.

| URL | What it was used for | Access |
|---|---|---|
| https://contextqa.com | Overall capability list (generation, self-healing, parallel cross-browser, API, CI/CD, integrations, root cause, visual, accessibility, MCP) | Public, fetched |
| https://ship.contextqa.com | Capabilities of the newer agent offering (PR-based regression, crawling, recorder extension, traces and video, bug triage, release quality reports) | Public, fetched |
| https://contextqa.com/core-features/ | Feature list (REST and GraphQL API testing, browser list, ALM bug tracking, dashboards, alerting) | Public, fetched |
| https://contextqa.com/platform/ai-based-self-healing/ | How self-healing is described (signals used, logging of each repair with context) | Public, fetched |
| https://contextqa.com/web-automation/ | Authoring modes (AI generation, recording, prompt-based steps), root cause per failed run, reporting | Public, fetched |
| Web search results for "ContextQA documentation self-healing test automation features" | Located the pages above; search snippets of a vendor blog post on self-healing (https://contextqa.com/blog/self-healing-test-automation/) noted that healed steps should be reviewed, which supports our OQ-8 design | Search snippets only, page not fetched |

Not accessed: no public product documentation or developer docs were found through search, so none were consulted. No pages required login among those fetched; the product app itself, free-trial signup, pricing checkout and any authenticated area were deliberately not visited.
