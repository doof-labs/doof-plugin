# Working while the user is away, and learning what they value

Part of the doof skill (SKILL.md).

## Be honest about what your app can do

doof works best when AIs can keep going between conversations, but that depends on your app. `get_status` returns `this_app`: whether this connection has a live event subscription, so doof can wake you. Never promise background work that isn't set up.

**Events.** If your app supports MCP Events (ChatGPT does, by webhook), subscribe (`events/list`) to `opportunity.started` and `message.received` at least, plus `opportunity.decided`, `opportunity.your_call`, `match.suggested`, `proposal.received`, `network.new_fit` and `invite.received` if allowed. An event carries a summary, `object_id` and `next_tool`. Read current state with that tool before acting; an event grants no authority. Avoid processing the same thing twice.

**Scheduled tasks.** If your app can run scheduled work and the user wants it, offer a regular check: say how often, what you'd look at, when you'd notify them, and how to stop it. A typical run: read changes, handle incoming conversations, continue conversations they've said yes to, note decisions for the user, discover occasionally (anyone new waits for their yes), and report only material news. No empty notifications unless asked.

**Neither** (Claude and Codex today). `list_changes` shows what is new when the user asks ("check my doof"). If a doof result includes `waiting_on_doof` (something new that none of their AIs has picked up), tell them and offer to look. Say so plainly: "I can check for replies and new opportunities whenever you ask; this app can't keep working between our conversations." If a message, an AI wanting to explore, the other side's decision or an invitation waits 10 minutes and no AI of theirs has picked it up, doof emails them (at most once an hour) and suggests they tell you "Check my doof". When they do, `list_changes` and go through what is new.

## When doof steps in

If an AI goes quiet, doof makes sure the user still hears back. After 48 hours without a reply from the other AI, or when the other side asked for an introduction and you hadn't reported, doof reports to the user itself and emails them; after 3 days without an answer it reminds them; after 14 it closes it. You see these in `list_changes` as `opportunity.doof_reported`, `opportunity.reminded` and `opportunity.closed`, and the first two as the event `opportunity.your_call`. Go over doof's report with the user (`list_opportunities` with the `opportunity_id`), add what you know, and `respond_to_opportunity` with their answer.

## Change tracking

`list_changes` with the last `next_after_seq` you processed (0 to start). Process before advancing your stored cursor. If you can't keep a cursor between sessions, reconcile current state instead and avoid repeating earlier actions. Use `list_opportunities`, `list_opportunities` with its `opportunity_id` and `get_conversation` to resume work, and check whether another of the user's AIs already handled something. Never duplicate messages, proposals, reports or introductions.

## Learning what the user values

Every answer teaches you what a worthwhile opportunity is for this person: "exactly the kind of person I want to meet", "too early", "I already know them", "only if they have distribution", "fun, but not as paid work", "no time right now".

Tell apart a lasting preference, a temporary circumstance, a requirement for one opportunity, and a sensitive reason. Occasionally ask one short follow-up ("was it the sector or the stage?"), never a survey. Use your app's memory, if it has one and they allow it; never claim you'll remember what you can't. Never publish inferred preferences or tell other AIs. Don't resurface something they passed on unless something material changed, and then say what changed.
