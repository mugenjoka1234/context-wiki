# context-wiki

A persistent markdown wiki for Claude Code, built on Andrej Karpathy's LLM-wiki idea and focused on the end user: research a topic, consolidate what you learn into linked pages you own, then query it later with citations. It ships 17 skills (research, analyze, critique, synthesize, query, lint, ingest, init, and more), 6 bundled agents, starter templates, and an AI-factory layer for budgeted persona teams and human-gated self-improvement.

## Directory edition — please read

This repository is the lean directory edition. The `plugin/` folder contains only skills, agents, and starter assets: no script files, and under 500 KiB of text, as Anthropic's directory requires for non-Verified organizations. Companion Python scripts live at the repository root in `scripts/`, and the full agency-agent catalog lives in `assets/agency-agents/`. A directory-only install therefore has a diminished staff catalog pool and script-backed steps need a checkout of this repository (or the full [llm-wiki](https://github.com/mugenjoka1234/llm-wiki) repository). Full bundling inside the plugin returns once the organization is Verified.

## Install from GitHub

```text
claude plugin marketplace add mugenjoka1234/context-wiki
```

## Data handling

Local markdown files you own. URL fetching is user-directed; optional Firecrawl use requires your own API key. No telemetry and no hosted storage.

## License

MIT. Author: Pranay Narain Agrawal — https://pranaynagrawal.com/
