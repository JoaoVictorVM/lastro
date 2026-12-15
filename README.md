# Lastro

Lastro is an open-source Python harness that lets an AI agent perform supervised exploratory testing of web applications, where every reported conclusion is backed by evidence.

[![CI](https://github.com/JoaoVictorVM/lastro/actions/workflows/ci.yml/badge.svg)](https://github.com/JoaoVictorVM/lastro/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-3776AB.svg)](https://www.python.org/)
[![uv](https://img.shields.io/badge/packaging-uv-DE5FE9.svg)](https://docs.astral.sh/uv/)
[![Ruff](https://img.shields.io/badge/lint-ruff-D7FF64.svg)](https://docs.astral.sh/ruff/)

**English** · [Português (Brasil)](README.pt-BR.md)

![Lastro demo: starting the bundled demo, signing in as a fictitious user, searching, creating an employee and stopping the demo](docs/assets/demo.gif)

> **Project status: feature complete, not released yet (v0.1.0, unreleased).** Every capability on the [roadmap](#roadmap) is implemented on `main` except knowledge cards inferred from code. No package has been published and no evaluation results have been reviewed yet.

## Contents

- [Why Lastro](#why-lastro)
- [Features](#features)
- [What Lastro guarantees / does not guarantee](#what-lastro-guarantees--does-not-guarantee)
- [Quickstart](#quickstart)
- [First mission](#first-mission)
- [Architecture](#architecture)
- [Evaluation results](#evaluation-results)
- [Supported executors](#supported-executors)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [Contributing and security](#contributing-and-security)
- [License](#license)

## Why Lastro

An AI agent with a browser can find real defects, but it can also change data it was not asked to touch, act on the wrong tenant, follow instructions hidden in a page or report a bug it never actually saw. Lastro puts a harness around the agent so a tester can trust the result:

- **The agent acts only through Lastro.** Browser actions go through a policy-enforcing MCP tool server. Writes need an explicit binding, sensitive actions wait for a human, and every call is audited before it runs.
- **Conclusions need evidence.** Findings cite observations, screenshots and network events from the same run, and a suspected defect only becomes `confirmed` after an independent replay.
- **The history is the source of truth.** Reports are built from a local SQLite history, never from what the model says, and can be verified byte by byte later.

## Features

| Area | What you get |
|---|---|
| Missions | Free text or Markdown missions, a canonical exploratory charter, QA heuristics shipped as an executor-neutral skill bundle, and runs started from GitHub issues or local issue files. |
| Policy and approvals | Write bindings per route and request, tenant checks, network guards, a write lock, human approval gates decided outside the model and per-profile limits on time, actions and attempts. |
| Evidence and reports | Structured findings with provenance, criteria that need positive evidence, a Markdown report and bug drafts per run, `lastro report verify` and a sanitized public export. |
| Independent verification | Each suspected finding is replayed in fresh child runs that never see the explorer's reasoning, optionally with a different executor. |
| Persistent memory | Typed facts with provenance, staleness and contested values, reused by later runs within a fixed budget and reviewed with `lastro knowledge`. |
| Change context | A frozen, allowlisted view of the code under change (`--source`, `--compare`), where denied paths are never read and files with a possible secret are excluded. |
| Knowledge sources | Local Markdown, text, HTML and PDF documentation indexed with a local embedding model and returned as cited passages. |
| Observability | Opt-in OpenTelemetry traces exported to Langfuse, with allowlisted and redacted attributes. |
| Evaluation | A reproducible harness that compares the full harness against a bare-agent baseline and one-at-a-time ablations on the bundled demo. |
| Autonomous mode | Daily schedules, post-deploy triggers from GitHub Actions and headless runs, with run-to-run comparison and Slack, Teams or SMTP summaries. |

## What Lastro guarantees / does not guarantee

Lastro only lists guarantees that an automated test in this repository demonstrates. The full list, with a link to each test, lives in [SECURITY.md](SECURITY.md).

**Guaranteed:**

- `lastro init` writes configuration templates and never writes secret values.
- `lastro doctor` fails when the private data root is inside a Git working tree or when `.env` is not git-ignored.
- Writes are denied until the tenant is verified and while the write lock is held, and a write started after a run hits a limit never reaches the target.
- An approved write runs exactly once, even with concurrent retries, and a forged or tampered approval proof is rejected.
- `lastro report verify` exits with an error when a report artifact changed after the run.
- The repository ignores secrets, browser session material, private evidence and local databases, and the pre-commit hook blocks commits that contain detectable secrets.
- The bundled demo listens on `127.0.0.1` only and its seeded defect catalog is never shipped in the package or served by the app.

**Not guaranteed:**

- Lastro cannot prevent an executor configured without the provided permission rules from reaching the target system by other means.
- Executor settings and policies are controls, not operating system isolation.
- Secret scanning catches known secret formats only; it does not detect every possible credential.

## Quickstart

Requirements: [uv](https://docs.astral.sh/uv/) and Git. uv installs Python 3.12 when needed.

```bash
git clone https://github.com/JoaoVictorVM/lastro.git
cd lastro
uv tool install .
lastro demo up
lastro demo down
```

`lastro demo up` starts the demo at `http://127.0.0.1:8765` and prints the names of the environment variables that hold the test logins. The fictitious default values live in [`src/lastro_demo/.env.example`](src/lastro_demo/.env.example). The demo UI is in Brazilian Portuguese on purpose, to mirror a real Brazilian back-office system. Run `lastro demo down` when you are done.

To point an agent at the demo or at your own system, continue with the [first mission](#first-mission).

## First mission

Optional features come as extras: `native` (native executor), `obs` (observability), `eval` (evaluation), `sources` (knowledge sources) and `retrieval-eval`. Install them with, for example, `uv tool install ".[native,sources]"`.

1. In a new, empty folder, run `lastro init`. It asks for the profile name, target URL, login URL and tenant, and writes `lastro.toml`, `.env.example`, the executor settings, the skill bundle in `skills/lastro/` and `missions/example.md`. Use `--executor codex` or `--executor native` to pick another executor.
2. Copy `.env.example` to `.env`, fill in the test credentials and run `playwright install chromium` once.
3. Check the setup with `lastro doctor` and the login with `lastro auth check --profile <name>`.
4. Start the run with `lastro --profile <name> run start --mission-file missions/example.md`, then:
   - **Claude Code:** open `claude` in the project folder. The generated `.mcp.json` and `CLAUDE.md` connect it to the run's tool server and skill bundle.
   - **Codex:** run the `lastro run launch --run-id <id>` command printed by `run start`.
   - **Native:** the run starts right away in the terminal, with approval prompts inline.
5. Follow the run with `lastro tail`, decide approvals with `lastro approve <id>` and read `runs/<run id>/report.md` when it ends.

The mission format, the tool contracts and the configuration are documented in [docs/browser-tools.md](docs/browser-tools.md).

## Architecture

```mermaid
graph TD
    classDef implemented fill:#d7f0e3,stroke:#0b634a,color:#0b2a20
    classDef planned fill:#f2f2f2,stroke:#8a8a8a,color:#555555,stroke-dasharray: 5 5

    Tester[Tester] --> CLI[lastro CLI]
    Scheduler[Schedules and post-deploy triggers] --> CLI
    CLI --> Config[lastro.toml profiles and .env references]
    CLI --> Demo[Bundled demo app with seeded defects]
    CLI --> Executor[Agent executor: Claude Code, Codex, native]
    Executor --> Tools[Policy-enforced MCP browser tool server]
    Gates[Human approval gates] --> Tools
    Tools --> Target[System under test]
    Tools --> Registry[Run registry and event log]
    Memory[Persistent memory] --> Tools
    Sources[Documentation sources] --> Tools
    CodeCards[Code-inferred knowledge cards] -.-> Sources
    Change[Change context from issues and Git] --> Registry
    Registry --> Report[Evidence and reports]
    Registry --> Repro[Independent reproduction]
    Registry --> Obs[OpenTelemetry traces to Langfuse]
    Eval[Evaluation harness] --> Demo
    Registry --> Root[Private data root outside the repository]

    class CLI,Scheduler,Config,Demo,Executor,Tools,Gates,Target,Registry,Memory,Sources,Change,Report,Repro,Obs,Eval,Root implemented
    class CodeCards planned
```

Solid green nodes are implemented. Dashed grey nodes are planned.

## Evaluation results

| Metric | Latest result |
|---|---|
| Seeded defects detected | Not measured yet |
| False positives | Not measured yet |
| Mission criteria met | Not measured yet |

No evaluation has been run yet with human review, so this table intentionally shows no numbers. The evaluation harness is available: `lastro eval run demo-core` compares the full harness against a bare-agent baseline and one-at-a-time ablations, and writes a sanitized results file. See [docs/evaluation.md](docs/evaluation.md) for the method, isolation limits and how to read the metrics. Results will be published here, with a link to the full sanitized results, after real runs with human review.

## Supported executors

| Executor | Status |
|---|---|
| Claude Code | Available with your own Claude Code login: `lastro init` writes `.mcp.json`, `CLAUDE.md` and settings that allow only the Lastro tools, and approvals go through the Claude Code permission prompt or `lastro approve`. Autonomous and reproduction runs use `claude -p`. |
| Codex | Available for your own Codex CLI and ChatGPT login: `lastro run start --executor codex` creates the run and `lastro run launch` opens the supervised session over the same MCP tool server and skill bundle. Verified without inference on Windows; a full mission with real inference is not verified yet. See [docs/codex-executor.md](docs/codex-executor.md). |
| Native LangGraph executor | Available with the `native` extra: `lastro run start --executor native` runs the mission with Lastro's own agent loop over the same MCP tool server, with approval prompts in the terminal and a per-run cost cap. See [docs/native-executor.md](docs/native-executor.md). |

## Documentation

| Topic | Guide |
|---|---|
| Browser tools, policies, missions, memory and findings | [docs/browser-tools.md](docs/browser-tools.md) |
| Scripted login and tenant check | [docs/authentication.md](docs/authentication.md) |
| Run history, control, backup and restore | [docs/run-history.md](docs/run-history.md) |
| Execution limits | [docs/execution-limits.md](docs/execution-limits.md) |
| Independent reproduction | [docs/reproduction.md](docs/reproduction.md) |
| Change context from issues and Git | [docs/change-context.md](docs/change-context.md) |
| Knowledge sources | [docs/knowledge-sources.md](docs/knowledge-sources.md) |
| Observability | [docs/observability.md](docs/observability.md) |
| Evaluation | [docs/evaluation.md](docs/evaluation.md) |
| Codex executor | [docs/codex-executor.md](docs/codex-executor.md) |
| Native executor | [docs/native-executor.md](docs/native-executor.md) |
| Autonomous mode | [docs/autonomous-mode.md](docs/autonomous-mode.md) |

## Roadmap

Each release adds one capability and ends with a measurable result. Every scope below is implemented on `main` and waits for its release; the changes are listed under `Unreleased` in [CHANGELOG.md](CHANGELOG.md).

| Release | Contents | Status |
|---|---|---|
| v0.1 | Walking skeleton: CLI, bundled demo, repository safeguards, agent runtime | Implemented, unreleased |
| v0.2 | Human approval gates | Implemented, unreleased |
| v0.3 | Evaluation and reproduction | Implemented, unreleased |
| v0.4 | Persistent memory | Implemented, unreleased |
| v0.5 | Codex executor | Implemented, unreleased |
| v0.6 | Native executor and observability | Implemented, unreleased |
| v0.7 | Change context from issues and Git | Implemented, unreleased |
| v0.8 | Knowledge sources | Documentation sources implemented; code-inferred knowledge cards planned |
| v0.9 | Independent verification | Implemented, unreleased |
| v1.0 | Autonomous mode | Implemented, unreleased |

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, quality checks and commit conventions, and [SECURITY.md](SECURITY.md) to report a vulnerability privately. Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md). Release notes live in [CHANGELOG.md](CHANGELOG.md).

## License

Lastro is licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attributions.
