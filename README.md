# Aleksander Bernacki

Self-taught engineer in Örebro, Sweden, building since late 2024. I build AI automation that checks its own work:
the model reads, plain code decides, a gate hands anything uncertain to a person, and every change is measured against
answer keys written before the model runs.

Open to remote AI engineering roles.

## Selected work

| Project | What it shows |
|---|---|
| [**aiproxy**](https://github.com/aleksanderbernacki12-byte/aiproxy) | Go reverse proxy that blocks leaked secrets and prompt injection in LLM traffic, including streamed responses. 85 releases, CI on three operating systems, Homebrew and Scoop. |
| [**contract-tracker**](https://github.com/aleksanderbernacki12-byte/contract-tracker) | An unattended loop that reads contracts from email with Claude, computes deadlines in plain code and holds anything unclear for a person. Blind evals with 0 silent errors, cost logged per call, failure alerts, and a read-only MCP server with an audit log and a kill switch. |
| [**ai-control-plane**](https://github.com/aleksanderbernacki12-byte/ai-control-plane) | Policy, routing and audit layer between companies and AI providers (NestJS + FastAPI + Postgres). Architecture and ADRs first; in progress. |
| [**aegis-agentic-fabric-poc**](https://github.com/aleksanderbernacki12-byte/aegis-agentic-fabric-poc) | Zero-copy shared-memory IPC in Rust, about 11× faster than TCP at 10–500 MB, with 19 documented robustness findings. |
| [**corrected-result-impact-triage**](https://github.com/aleksanderbernacki12-byte/corrected-result-impact-triage) | Deterministic engine that finds which past lab results a correction could have changed (FastAPI + Next.js). |
| [**shield-id**](https://github.com/aleksanderbernacki12-byte/shield-id) | Invoice-fraud detection for Fortnox: webhooks, idempotency, append-only audit trail. |
| [**crypto-bot**](https://github.com/aleksanderbernacki12-byte/crypto-bot) | A trading system killed before it ever traded, by go/no-go criteria fixed in advance. |

## How I work

I use Claude Code and Codex every day, headless as well as interactive, and I own what they help me write: tests and
type checks must pass, decisions are written down, and results are measured against answer keys rather than judged by
eye.

**Languages:** Python · TypeScript · Go · Rust · SQL
