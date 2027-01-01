# Local Agent Dashboard — Plan (Episode 2)

Status: planning. No application code yet. This document is the decision
record written before the first real code, published with Episode 2 on
NewsCarpenter.

## The smallest useful version (MVP)

One local web page that answers three questions about agents running on
local models through Ollama:

1. What ran? (run list: agent name, model, start time, status)
2. What happened? (per-run log lines and token counts)
3. What did it cost? (tokens, wall time, and an estimated cost the user
   can price themselves)

Out of scope for the MVP: user accounts, hosted/multi-user mode, alerting,
tracing waterfalls, prompt editing, model management.

## How data gets in: decision

Chosen: agents (or a tiny wrapper) POST one JSON event per run step to a
localhost endpoint, e.g. `POST /api/events`. The dashboard stores events
and derives runs from them.

Rejected alternatives:

- Scraping Ollama or agent log files: formats differ per agent and break
  silently; a dashboard that guesses is worse than one that asks.
- Proxying all Ollama traffic: captures tokens automatically, but forces
  every agent to change its base URL and puts this tool in the hot path
  of every request. Kept as a possible later mode, not the MVP.
- Requiring OpenTelemetry/Langfuse-style tracing: powerful, but heavy for
  a local tool; the MVP records flat events, not spans.

## Run record (data each run must record)

Derived from the event stream; token and timing fields mirror what the
Ollama API already returns in its final response object
(`prompt_eval_count`, `eval_count`, `total_duration`, `load_duration`,
`eval_duration`, all durations in nanoseconds):

- `run_id`, `agent`, `model`
- `started_at`, `finished_at`, `status` (running / ok / error)
- `prompt_tokens`, `output_tokens`
- `total_duration_ns`, `load_duration_ns`
- `log` lines (timestamped, plain text)
- `error` message when status is error

Cost is an estimate, never a bill: tokens x a user-set price per million
tokens (default 0, because local inference has no API invoice), plus
wall time shown separately so electricity and waiting stay visible.

## Storage and shape decisions

- SQLite in a single file next to the binary. Rejected: Postgres (a
  server to install for a localhost tool) and JSON files (no queries,
  painful once logs grow).
- Binds to localhost by default, no auth in the MVP. Rejected: hosted
  SaaS (the whole point is local), Electron (a browser tab is enough).
- One page: run list + run detail. Rejected: multi-page admin UI before
  anyone has used the single page.

## Next step

Episode 3: stack choice and repository layout, then the first code that
accepts an event and shows it on the page.
