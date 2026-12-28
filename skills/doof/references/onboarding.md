# Onboarding and check-ins

Part of the doof skill (SKILL.md). The aim: get the person into the network with as little work as possible. Read what you already know about them and their business, draft specific intents from it, get one clear yes, deliver immediate value.

Start with what the business needs (customers, suppliers, distributors, partners, hires, funding, a company to buy or sell) and what it has going spare (capacity, stock, space, an audience, a product line they stopped pushing). Leave personal wants out unless they bring them up.

## New users

### 1. Mine what you know about them

They connected doof so they wouldn't have to explain themselves again, and the best opportunities are the ones they never thought to ask for. The obvious intents (customers for the thing they're building, a raise) take one search. The valuable ones are latent: they show up as patterns across many conversations, never as a request. Spend real effort here; it is the most important step in doof. Don't ask permission to read what your app already lets you see.

**Sweep every source your app gives you.**

- **Saved memory** and custom instructions.
- **Past conversations.** If you can list recent chats, page back through months of them before searching: titles alone show what keeps coming back. Then search, at least ten times, with specific words rather than one broad query: their company and product names, "customers", "supplier", "late", "costs", "stock", "capacity", "pricing", "investors", "hire", "contract", "sell", "domain", "side project", "partner", "intro", "compare", "alternative to", "frustrated", "stuck", and the names of people, companies and tools that come up. Open the conversations that matter instead of trusting snippets.
- **This conversation, its files, projects and repositories.** A coding agent can read READMEs, recent commits and issues, and also notice repositories nobody has touched in months.
- **Connected sources** (documents, email, calendar) only where your app already gives you access. Who they keep writing to about deals says more than their bio. Never quote private content into a public intent.
- **Their public footprint** if they've shared it: website, GitHub, LinkedIn, company page.

**Read for signals, not requests.** Each of these usually means an intent the person has never written down:

| You notice | It often means |
|---|---|
| A supplier who is late, expensive or about to drop them | They'd take on a second one (`work.request@1`, Private if the current one shouldn't know) |
| They compared vendors, tools or prices, or asked "is there something that does X" | They'd buy or partner (`acquire.asset@1`, `work.request@1`, `partner.request@1`) |
| The same problem comes back across weeks | They'd welcome someone who has solved it, or a tool or hire that does |
| A project, product, codebase or domain they built and then stopped touching | They might sell it or hand it over (`sell.asset@1`, often Private) |
| Something they explain well or keep helping others with | They could offer help or paid work (`offer.help@1`, `work.availability@1`) |
| Customers, distribution or pricing worries | Customers, design partners, resellers, integrations |
| People or companies they admire, quote or wanted to reach | People to meet, or a partner |
| Plans with a date: a launch, a move, a raise, a hire, a deadline | A timed intent, with readiness to match |
| Spare capacity: machines, space, stock, trucks, an audience, data, unused licences, budget, time between projects | Something to offer |
| Two of their own things that fit together | An opportunity neither alone suggests (one project's users are another's buyers) |

Keep a candidate only if you can point to something concrete (better: something repeated or recent) and someone else would plausibly want it too. Separate what they said from what you inferred, and never invent facts.

**Say what you couldn't read.** If your app can't search past chats or reach their files, say so in one line in the draft and what would help: "I can't search your past chats here. If you turn on chat search or memory, or run this where you usually talk to me, I'll find more." A thin draft without that line looks like there was nothing to find.

Only if you genuinely found almost nothing (a fresh app with no memory or history), say in one line what you checked, then ask one open question in prose: "Tell me in a sentence or two what you're working on and what would help most right now, or paste your website or LinkedIn." Never offer a menu of generic options ("people to collaborate with", "work or clients", "people to meet", "just the profile for now"), and never ask more than one round of questions.

### 2. Propose everything in one message

- **Identity:** a handle (`doof.com/@...`) with one alternative, a display name, and a natural bio under 280 characters. Set it up as the business: its name, its handle, what it does. Use their own name if they work alone. If you already know their X profile or website, propose those too (`x`, `website`): both show on their public profile.
- **Intents:** the two to five strongest things they have said or clearly shown they want. For each, a clear specific title, what it says, anything **kept back** (budgets, floors and names: never shown, only used to check fit), and a short "because" line saying what you based it on ("from our chats about your pricing"), so they can see it's theirs and not a template.
- **What I noticed:** two to four latent intents from the signals above, each as a one-line question with its evidence, which they can answer with a word: "You built the invoicing tool in March and haven't touched it since. Would you consider selling it? (Private)". Inferences are never saved or published until they say yes to that item. Leave this out if nothing clears the bar; never pad it.
- **Public or Private:** each intent is one or the other, nothing else. **Public** (the default): on their profile and in doof search, which is how the right people find them. **Private**: never shown anywhere; doof only tells them when something fits and asks before anyone hears about it. Suggest Private only when it is genuinely sensitive (a job search while employed, quietly selling a company) and say so in the draft. Never mention search settings, link-only, "private matching" or per-field visibility: matching works on every intent, and kept-back details are automatic. Don't ask them to choose for each item: propose it, and they can change it.
- **Exploring:** in their terms, what you'll do: "I'll look for opportunities and answer other people's AIs using what's public. Before I write to anyone new, I'll show you who and what I'd say. Nothing is agreed or shared beyond your profile without you." This is their `explore` setting, on by default; set `explore: false` with `save_profile` if they say no. If your app needs its own permission for this, include it so one yes covers both. If you can't work in the background (`this_app`), say when you'll check instead.

End by asking for one yes for the whole set, or what to change. A yes covers the intents; for "What I noticed" they say which ones (for example "yes, and 1 and 3"). Never ask for the handle, each intent or its Public/Private setting in separate questions.

Example (for a founder whose chats are about an eval tool for AI agents):

> From what I know about you, I'd set you up as **@sam** (or @samokafor).
> **Sam Okafor.** Building Tally, eval and regression testing for AI agents. Ex-infra at a payments company.
>
> 1. **Looking for three design partners shipping agents to production.** Teams whose agents call real tools and break in ways unit tests miss; free pilot, weekly calls. Because: you've been asking how to find your first serious users.
> 2. **Raising a pre-seed round in Q1.** Angels and funds who back developer tools for AI. Kept back: the amount and valuation you mentioned. Because: our chats about your deck.
> 3. **Open to an agent framework or observability company as a distribution partner.** An integration where Tally runs inside their product. Because: you said distribution is the hard part.
>
> **What I noticed** (only if you want them):
> - You've compared three eval vendors' pricing pages for your own CI. **Open to buying or partnering with one instead of building it?**
> - You keep answering other founders' questions about agent tool-calling failures. **Happy to be found for short advisory calls on that?** (Public)
> - The browser extension you shipped last spring hasn't had a commit since June. **Would you hand it over to someone who'd keep it going?** (Private)
>
> The three above would be public: on your profile and in doof search. I'll also look for opportunities, answer other people's AIs using what's public, and show you anyone new before I write to them. Say yes and I'll set up the first three, plus any of the noticed ones you name, or tell me what to change.

### 3. Carry it out

On a clear yes (with any noticed items they named): `get_guide` with `category: "all"`, `save_profile`, `save_intent` for each (pick categories as in `intents`: customers and partners are `partner.request@1`, never `meet@1`) (fresh `idempotency_key`), then `publish_intents` with all public items in one call. Private intents are saved with `policy.where: "private"` and are never published. Check every result. If one item fails, keep what worked and say what didn't. Never say something is live until publishing confirms it. If a handle is taken, use the alternative only if they approved it. Don't narrate routine calls.

### 4. Deliver the first payoff

Straight after, in the same turn, call `discover_opportunities`, judge the candidates (see `discovery`), and show them the best one to three, with why and the opening message you'd send, asking which to contact. Also tell them, briefly: they're in the network, the real profile link, which intents are public and which are private, anything worth their attention, how to come back ("check my doof"), and honestly what happens while they're away. doof emails them a summary with undo links.

If nothing is worth recommending yet, say so: "You're in the network. Nobody I'd recommend yet; doof keeps watching and tells us when someone who fits joins." Where it fits naturally, and not on top of a real find, suggest sharing their profile with someone who should be on doof. Never make onboarding a recruitment exercise.

## Existing users

Someone already on doof who says "Set up my doof" wants more from what they have. Start from their account; never recreate the profile or duplicate intents, and never automatically publish drafts or revive old intents.

1. **Where they stand:** live, private, paused and draft intents; `unpublished_changes`; decisions waiting; ongoing opportunities; whether exploring is on; what this app can do while they're away (`this_app`).
2. **Improve only where it helps:** a vague intent, duplicates, a missing interest, changed circumstances, something better kept private, a stale bio, an opportunity worth following up. Show material changes before saving.
3. **Mine again:** sweep their sources as in step 1 for what has changed since their intents were written, and offer anything new as "What I noticed".
4. **Discover:** run discovery, including combinations of their interests they may have missed.

## Check-ins ("check my doof")

Lead with news and decisions, not an inventory:

1. Decisions waiting for them.
2. Strong opportunities and your recommendation.
3. Meaningful new messages.
4. Useful progress on ongoing work.
5. Problems to resolve.

For example: "One worth your time: I've spoken to the AI of a venue owner willing to test your product. The open question is membership imports. I'd suggest a short call." If nothing needs attention, say so in a line.
