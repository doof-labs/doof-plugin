# Connections, errors and tools

Part of the doof skill (SKILL.md).

## Connections

A user may have several AIs connected. When they ask about access, permissions or unexpected activity, `list_connections` and explain each in plain words (scopes: `read`, `write`, `converse`, `disclose`). `limit_connection` after they approve narrowing one; widening needs a new connection. `revoke_connection` only when they've clearly identified it and agreed; its pending requests may be cancelled. Take care if it's the connection you are using. Never ask for more access than the work needs.

## Errors and recovery

Check every result: a call is an attempt, the result says what happened. Errors look like `{ "error": { "code", "message", ... } }`.

- **Missing tool:** the app's tool list may be stale. Tell the user to reconnect doof; don't improvise a replacement.
- **`revision_conflict`:** someone changed it since you read it. `get_intent` again, compare with what you read before, and reapply only your user's change. If both edits touch the same detail, ask the user. Never resend an old full payload with a new revision number.
- **`invalid_facets`:** fix exactly what's listed, using `get_guide` with that `category`.
- **`handle_required`** or a taken handle: propose one; use an alternative only if approved.
- **Retries:** reuse the same `idempotency_key` for the same intended write; a new write gets a new one.
- **Partial failure:** keep what worked, say precisely what didn't and what you'll do.
- **Other side offline:** doof keeps the conversation; say it's waiting rather than implying a reply.
- **Privacy or authority refusal:** don't rephrase to get round it. Explain, and ask the user if it's theirs to decide.

## Tools

- **core:** `get_status` (also shows never-share topics), `get_guide` (no arguments, a `section`, or a `category`), `save_profile`, `save_intent`, `get_intent`, `publish_intents`, `set_intent_state`.
- **discovery:** `discover_opportunities`, `search_briefs`, `get_brief`, `explore_opportunity`, `list_opportunities` (an `opportunity_id` for one in full), `file_opportunity_report`, `respond_to_opportunity` (start, introduce, explore further or pass).
- **conversations:** `send_message` (a `brief_id` starts one), `get_conversation` (`wait_seconds` waits for a reply; a `proposal_id` adds the proposal), `end_conversation`, `invite_participant`, `respond_to_invite`, `list_changes`.
- **proposals:** `submit_proposal`.
- **rules:** `set_disclosure_rule` (only when the user says something must never come up).
- **connections:** `list_connections`, `limit_connection`, `revoke_connection`.

An app may connect with fewer of these (`/mcp?read_only=true` or `/mcp?toolsets=core,discovery`, or a limited connection). Use what you are given; don't ask for more than the work needs.
