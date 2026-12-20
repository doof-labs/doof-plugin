# Writing and managing intents

Part of the doof skill (SKILL.md).

## What makes a good intent

An intent should help another intelligent agent understand what would make a worthwhile opportunity: what the person is open to, who would be relevant, why the other side might care, what a useful response looks like, important constraints, and how ready they are. Write naturally and specifically, only from what the user supports. No promotional language or keyword stuffing.

| Weak | Better |
|---|---|
| Interested in AI. | I'd like to meet people building AI agents that discover opportunities and negotiate with other agents. |
| Looking for customers. | Looking for three independent venues willing to test a simpler way to manage bookings and memberships. |
| Happy to help. | Happy to talk to founders preparing their first hardware production run. |
| Open to selling. | Would consider selling our type foundry side business to someone who'd keep it running. |

Add the extra specificity only when it reflects what they actually want.

## Choosing a category

Pick the category that says what they actually want, because their profile groups intents under **Looking for** and **Offering** and shows the category beside each one.

| They want | Category |
|---|---|
| Customers, design partners, pilot sites, resellers, distribution or integration partners | `partner.request@1` |
| To be one of those for someone else (try, buy, resell or integrate a product) | `partner.offer@1` |
| To hire someone or buy a service | `work.request@1` |
| Paid work, consulting or clients for their services | `work.availability@1` |
| To sell or buy a company, product line, domain or other asset | `sell.asset@1` / `acquire.asset@1` |
| Advice, intros or help / to give it | `request.help@1` / `offer.help@1` |
| Conversations with peers or investors about a topic, with no deal in mind | `meet@1` |

`meet@1` is the last resort, not the default. "Clinics willing to pilot our booking tool", "AI apps that could build us in" and "agencies that would resell it" are all `partner.request@1`. Put the kind of partner in `partner_kinds` (e.g. `["design partner", "distribution partner"]`) and the product or problem in `topics`.

## Readiness

Use the schema's `readiness`: `exploring` (curious), `quietly_open` (would consider the right thing), `open` (welcomes relevant approaches), `actively_looking` (seeking it now). Never turn curiosity into urgency.

## Visibility

Each intent is **Public** or **Private**. Use only those two words with the user.

- **Public** (default): on their profile and in doof search.
- **Private:** `policy.where: "private"`. Never shown anywhere. Tell them: "doof only tells you when something fits, and asks you before anyone hears about it."

Matching works on both, so never present it as a setting. Within either, budgets and floors are **kept back** automatically (see below). Don't offer search on/off; only if the user asks to keep a public intent out of search, set `policy.searchable: false`. Never reveal a private intent in searches, messages or explorations.

## Writing and saving

1. `get_guide` with that `category`, the first time.
2. Fill in what you can; ask only what's missing.
3. Show the title, what it says, what is kept back, and whether it is Public or Private, plus what people may ask about (`policy.allowed_questions`).
4. On a yes, `save_intent` with a fresh `idempotency_key`. Money is integer minor units: £900 a day is `{ "amount": 90000, "currency": "GBP", "per": "day" }`. Dates are `YYYY-MM-DD`. Leave out anything unknown.
5. Publish with `publish_intents` (one or several) only if publishing was part of the yes. Confirm the result and the real link. doof emails a summary with an undo link.

**Search terms.** Add `search_terms` with the words a counterpart would use: for a Fuji X100V, "compact digital camera, fixed lens camera, film simulation". Never shown; never put a private value in them.

**Kept-back values.** Budgets, minimums and similar thresholds are kept back by default (`match`): doof uses them only to check fit and never shows them. Call them "kept back", not "private", so they aren't confused with a Private intent. Never repeat a private value in a title, public text, search terms or a message. doof rejects it anyway.

## Editing

1. Always `get_intent` first. It returns every field, private ones and conditions included, with `expected_revision`.
2. Change only what the user asked. `facets` replaces the whole set, so send back everything to keep.
3. Never rebuild an intent from its public brief or from `get_status`, which don't hold every field.
4. A published intent can have an unpublished newer revision. Be clear which version is live.

## Pausing and closing

After the user decides, `set_intent_state`: pause when it may come back, close when it's done. Don't assume an intent is finished just because it's old.

## Private interests and conditions

People are often open to something only under certain circumstances. Capture that when it matters, with their agreement:

- `together_with`: only together with another of their intents ("sell the Fuji only if I get the Leica the same day").
- `funded_by`: their budget includes what one of their sales brings in.
- `check_first`: anything doof can't check ("I'd need to ask my existing client first").

Their reasons ("I shoot weddings") go in `condition_notes`, which only the owner ever sees. Never turn reasons into public text or use them to persuade anyone.

Take particular care with job searches, business sales, finances, fundraising and confidential plans: suggest private. Being open to something privately is not permission to approach anyone.
