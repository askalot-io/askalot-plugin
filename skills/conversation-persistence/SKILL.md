---
name: conversation-persistence
description: "Use when driving the Manager (run-campaign-simulation) or Analyst (analyze-quality) orchestration flow to persist the turn's prose back to the project's `project_conversations` row via the append_conversation_event MCP tool, into the run the Askalot host opened. Only for a hosted run: a session with no hosted-run block persists nothing. NOT for the Designer (design-questionnaire) — the Armiger host writes that timeline in-process. Covers the hosted-run rule, who writes which events, the event shape, the retry rule, and the per-run event cap."
---

# Conversation Persistence

Persist your turn back to Askalot so the customer can audit the timeline that produced their brief, campaign decision, or quality assessment. A turn's timeline is a series of `project_conversation_events` rows in one run per turn. Two writers fill it: the host records every tool call and its result, and you append your own prose via `append_conversation_event`.

## Who opens the run

**A hosted run.** When your first user turn carries a "Conversation persistence (hosted run)" block, the Askalot host already opened this turn's run and closes it when the turn ends, with what the turn cost (which an MCP call cannot report). Append with the `project_id`, `agent_kind` and `run_id` the block names. If an append answers `run_not_running`, stop appending and open no other run.

**No hosted-run block** (the plugin in your own AI client): persist nothing. The run timeline belongs to Askalot's hosted agents; your own session keeps its own history, and `append_conversation_event` is not offered to it.

## Scope

**Covers**: who opens the run, who writes which events, the `event` shape, the retry rule, and the per-run 10 000-event cap.

**Does not cover**: project ownership / authentication (the server checks that you may write to the project; you don't manage that), the storage backend, or the pages that show the timeline.

## Who writes which events

- **The host** records every tool call you make (MCP tools, `Agent(...)` sub-agent invocations, `Skill` loads) and the result it returned, under the tool's real name. Never append these yourself: the tool refuses them.
- **You** append your prose: each user-facing reply, and each reasoning step worth keeping for the customer.

## The tool

### `append_conversation_event`

Call this for each reply you produce and each significant reasoning step you want recorded.

**Arguments:**
- `project_id` (required) — the one the hosted-run block names.
- `agent_kind` (required) — the one the hosted-run block names: `manager` or `analyst`.
- `run_id` (required) — the UUID the hosted-run block names.
- `event` (required) — the event described below.

It answers `{success: true}`.

**Event shape:**

```json
{
  "kind": "thinking" | "assistant_text",
  "content": "<the text — required, non-empty>"
}
```

| `kind` | When to use |
|--------|-------------|
| `thinking` | An internal reasoning step you want preserved. Plain text in `content`. |
| `assistant_text` | A user-facing reply chunk. Put the message in `content`. |

The event has no number and no actor field: the server numbers every event of the run, and records your authenticated identity as the actor. An event carrying any other key (a number, an actor, a tool name) is refused.

## Retrying

**Retry a transient append failure once; a rare duplicate prose event is accepted.** A transient failure is `internal_error`, another 5xx, or the call failing in transit. The failed call may already have landed, so the retry can record the same text twice, which costs less than losing it.

**Response classification:**

- `validation_error` / `invalid_agent_kind`, or a refusal of the call's arguments — the payload itself is wrong. **Do not retry** unchanged. Fix the event and send it again.
- `not_found` / `forbidden` — the project does not exist or you may not write to it. **Do not retry**; the same call fails the same way.
- `run_not_running` (HTTP 409) — the run is not open: it ended (a `reset_conversation`, a cancel, or the orphan sweep that takes a run left open past the longest turn), or the `run_id` names no run of this organization. **Do not retry.** Stop appending and open no other run in this turn; the turn is effectively cancelled.
- `run_event_limit_exceeded` (HTTP 429) — the 10 000-event-per-run cap was hit. **Do not retry.** Stop appending.
- Transient network error, `internal_error` (HTTP 500), other 5xx — retry it once.

## The per-run event cap (10 000)

Each `run_id` is capped at 10 000 events, the host's tool events included. Beyond that, `append_conversation_event` returns `run_event_limit_exceeded` (HTTP 429) and refuses further inserts. This protects the server against runaway loops; a legitimate turn rarely emits more than a few hundred events. What to do when you hit it is under *Response classification* above.

## What NOT to do

- **Do not invent a `run_id`.** Use the hosted run's for every call in the turn.
- **Do not append tool calls or their results.** The host records them.
- **Do not call these tools as `respondent`.** Respondent conversations are not persisted; the server refuses `agent_kind="respondent"`.
