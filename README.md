# Open QA Agent

Open QA Agent is an open-source, clean-room alternative to commercial AI QA platforms such as ContextQA: AI-assisted test creation, execution and reporting.

**Status:** spec phase. See [REQUIREMENTS.md](REQUIREMENTS.md). No product code until the CTO approves the spec.

## How this repo is built

This repo is built by a small team of Claude Code agents (see [CLAUDE.md](CLAUDE.md)):

- `.claude/agents/pm.md` writes the spec.
- `.claude/agents/developer.md` builds one story per PR.
- `.claude/agents/tester.md` verifies each acceptance criterion with evidence.

The CTO approves the spec and merges every PR.

## License

MIT. See [LICENSE](LICENSE).
