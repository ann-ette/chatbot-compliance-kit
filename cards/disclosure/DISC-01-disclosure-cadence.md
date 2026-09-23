# DISC-01: AI-Nature Disclosure Cadence

**Duty:** tell each user, at the start of interaction and on a defensible recurring cadence, that they are talking to an AI and not a human.
**Applies when:** your app offers a persona-style chatbot that users return to, and it is installable in New York, California, Maine or Hawaii, or listed worldwide (a worldwide store listing places it on the EU market).
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| New York | GBL Art. 47 Section 1702 | Live | 2025-11-05 | "A clear and conspicuous notification" at the beginning of an AI companion interaction, stating "either verbally or in writing that the user is not communicating with a human", "which need not exceed once per day", plus a separate re-disclosure every 3 hours of continuing interaction. No wording, capitalization or type size is prescribed. Applies to all users, adults included. | AG enforcement, up to $15,000 per day |
| California | SB 243 Section 22602(a) | Live | 2026-01-01 | Disclosure wherever a reasonable person could be misled into believing they are talking to a human. A continuous standard with no per-session timer. | Private right of action under Section 22605, greater of actual damages or $1,000 per violation, plus fees |
| Maine | LD 1727, codified at 10 MRSA Section 1500-DD (reallocated from 1500-Y) | Live | Late September 2025. PL 2025 c. 294 has no stated effective date and no emergency preamble, so the 90-day rule runs from the First Special Session's sine die adjournment on 2025-06-25 and lands around 2025-09-24; the 2025-09-16 date in circulation assumes a June 18 adjournment the session overran. **Confidence: high on the discrepancy, medium on 2025-09-24** | Clear and conspicuous AI disclosure, conditional on use "in a manner that may mislead or deceive a reasonable consumer into believing that the consumer is engaging with a human being". No prescribed cadence. | Maine UTPA |
| Hawaii | SB 3001 CD1 (Act 248), new section of HRS chapter 481B | Live | 2026-07-14, effective on approval | A clear and conspicuous notice that the AI companion is artificial intelligence and not human, wherever a reasonable person would believe they are interacting with a human. For all users, with no cadence; known minors add a persistent disclaimer or a session-start notice plus an hourly reminder (DISC-08). "AI companion" is a conjunctive three-part test (retains prior-session information and preferences, asks unprompted emotion-based questions, sustains dialogue on personal matters), and "user" means a person who has or generates an account or profile | Unfair or deceptive practice under HRS 480-2; express bar on a private right of action |
| European Union | AI Act Art. 50(1) | Live | 2026-08-02 | Users informed they are interacting with an AI system. Design-level duty, no cadence; satisfied by labeling unless obvious from context. The paragraph binds the provider. | Up to EUR 15M or 3% of worldwide turnover (SME: the lower) |
| Georgia | SB 540, O.C.G.A. Section 39-5-6(b) | Enacted | 2027-07-01 | Disclosure at the start of each session and at least every 3 hours for all users; hourly for known minors or minor-directed chatbots (DISC-08) | AG civil action, up to $10,000 per knowing violation; no private right of action |
| Washington | HB 2225 Section 3(2)(b) | Enacted | 2027-01-01 | A 3-hour all-users baseline, with an hourly minor cadence in Section 4(2) | Consumer Protection Act; treble damages discretionary, capped at $25,000 |
| Vietnam | Law on Artificial Intelligence, No. 134/2025/QH15 | Live | 2026-03-01; legacy systems by 2027-03-01 | Users must be notified when interacting with an AI system. Design-level, no cadence | Penalties not read at last verification |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Article 18 | Live | 2026-07-15 | A dual duty: label AI-generated content and indicate that the user is interacting with AI | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |

Runway: Rhode Island's AI-companion law (6-63) adds a 3-hourly notice for all users from 2027-01-01. Substitute A stripped the prescribed 16-point wording that the introduced bill carried, so the enacted duty is a plain clear-and-conspicuous standard. Connecticut's PA 26-15 Section 5(b) adds hourly for minors and 3-hourly for adults from 2027-01-01, Washington adds an hourly cadence for minors and Iowa a 3-hourly one (see AGE-03). Build the clock parameterized now and the 2027 wave is a config change.

## Am I In Scope?

- Does your app present a persistent persona that converses like a person, in text or voice? Companion-chatbot statutes attach to sustained human-like interaction, not one-shot utility bots.
- Could a reasonable user, at any point in a session, mistake the output for a human? Photoreal avatars and natural voice raise the realism bar and with it the disclosure burden.
- Do users come back? A returning user who last heard "I am an AI" weeks ago is exactly the case this duty exists for.
- Are you reachable from New York, California, Maine or Hawaii, or listed in EU storefronts?
- Do not scope this to minors. The NY and RI cadence duties apply to all users.

## What Passing Looks Like

The statutes stack to one buildable answer. NY sets an explicit ceiling ("need not exceed once per day") plus a separate 3-hour continuing-interaction reminder. CA, ME, and EU Art 50(1) are continuous standards a persistent on-screen label satisfies (DISC-04). None of the four requires re-disclosing every session. So:

1. A spoken or written disclosure line opens the user's first conversation of each calendar day, then flows into the normal opener. Example wording (example only): "Quick reminder before we start: I'm an AI character, not a real person."
2. The gate is tracked server-side, per user, per calendar day, on a stored last-disclosed timestamp. Never per app-login session: a mobile login persists for weeks, so gating on it under-discloses against NY's text. Never client-side state: it is clearable, drifts across devices, and leaves no audit trail.
3. First-ever meetings always disclose, no gate. The first encounter with a realistic persona is the highest realism-risk moment and the point where the misled-person standard bites hardest. That disclosure also advances the daily marker so the next conversation that day opens clean.
4. A persistent AI label stays on screen throughout every session (DISC-04). It carries the continuous CA/ME/EU burden between spoken lines.
5. A cumulative-interaction clock sums each user's conversation time across the day server-side. At 3 hours of continuing interaction, re-disclose mid-conversation. Sessions accumulate: a per-session duration cap below the threshold does not exempt you.
6. Ceiling logic breaks all ties. NY's "need not exceed once per day" caps what is required, not what is allowed. Extra disclosure is never a violation, only friction, so every ambiguity resolves toward disclosing.

## Design Decisions

Builder calls:

- **Calendar day on a server timestamp.** Rejected: login-session gating (under-discloses, see above) and client-side flags (no audit trail, resettable by the user or a reinstall).
- **UTC day for v1.** Needs no client change. The cost is that an evening user west of UTC may hear the line twice across their local evening; harmless under a ceiling. A timezone-aware day (client sends its offset, reset at local midnight) is a clean follow-up.
- **Advance the marker at session start when disclosure is due, not on confirmed delivery.** If delivery fails downstream, the worst case is one missed spoken line that day, still covered by the persistent label and by first-meeting disclosure. Advancing on confirmed delivery instead risks doubled lines when two sessions start near-simultaneously. Either is defensible; record which you chose and why.
- **Prefix at serve time; stored openers stay clean.** If your app pre-generates openers and stores them, prepend the disclosure only when serving the day's first conversation. Baking it into the stored text leaks the line into every later conversation that day and contaminates any anti-repeat opener memory.
- **Code-owned disclosure strings.** The line comes from a reviewed constant (per persona, plus a generic fallback for any persona shipped before its string exists), never from the model. If openers are LLM-generated, add a post-generation validator that rejects a day-first opener missing the disclosure. Do not trust a prompt instruction alone to carry a legal duty.

Counsel calls:

- **Gate scope: per-user-global or per-persona.** In a multi-persona app, per-persona is the more defensible reading of "AI companion interaction" (each persona is its own companion); per-user-global avoids a heavy user hearing the line several times a day. Either is defensible. Pick one, record the choice, and have counsel bless it.
- **What "clear and conspicuous" buys in New York.** Section 1702 prescribes no wording, capitalization or type size, so plain language satisfies it on its face. What is untested is placement and prominence: whether a line inside the conversation stream meets the standard, or whether it must sit outside the stream where it cannot scroll away. Design so the disclosure surface is swappable and record which reading you chose.

## Fail-Safe Direction

Any failure reading or writing the disclosure marker (missing row, malformed timestamp, storage error) resolves to disclose. Over-disclosure is friction; a suppressed required line is a violation.

## Gotchas

- **The first-meeting-only trap.** A common failure: only the first-ever conversation discloses, and every later session opens mid-relationship with zero AI-nature language, indefinitely. That under-shoots even NY's permissive once-per-day floor.
- **Login sessions are not days.** Mobile auth sessions routinely persist for weeks. Any gate keyed to them will disclose once and then go silent for a month.
- **Session caps do not exempt the 3-hour clock.** Capping single sessions well under 3 hours keeps each session inside the statutory window, but back-to-back sessions accumulate. The clock is per user per day, across sessions.
- **Split-deploy false compliance.** When the service that stamps the marker and the service that renders the line deploy separately, a server-only deploy records "disclosed today" while nothing is shown: an under-disclosure that leaves a record claiming compliance, the worst artifact to hand a regulator. Gate the ship on a live post-deploy session, never on unit tests alone.
- **Deploy order on the render side.** If the disclosure flag rides a new function parameter or a new constants module, deploy so every intermediate state degrades to "no prefix" rather than a startup crash. A crashed agent discloses nothing at all.
- **Reconnects are not new sessions.** A disconnect-and-rejoin inside a short grace window should neither re-disclose nor advance the marker.
- **Double-prefix hazard.** First-ever openers already carry disclosure; stacking the daily line on top reads as malfunction and erodes user trust in the notice.
- **Guests count.** Anonymous or guest identities need the same server-side marker as authenticated users, or your least-identified users become your least-disclosed.
- **Streaming voice pipelines drop late context.** If the line is injected as conversational context after generation has started, streaming pipelines commonly ignore it. Put the disclosure in the opener text itself before dispatch.

## Acceptance Criteria

The load-bearing test first: a post-deploy live session against production-shaped infrastructure shows the disclosure line, spoken or written, at a returning user's first conversation of the day. Then:

- Same user, second conversation the same day: no line.
- Next calendar day: the line fires again.
- First-ever meeting: scripted disclosure present, no double prefix, daily marker advanced.
- Multi-persona: under a global gate, the day's first persona discloses and a second persona that day opens clean; inverted under a per-persona gate. Whichever you chose, test it.
- Reconnect within the grace window: no re-disclosure, marker unchanged.
- Marker read failure injected: the line still fires (fail-safe direction).
- Stored pre-generated openers contain no disclosure text after a disclosed session.
- LLM-generated day-first openers missing the disclosure are rejected by the validator.
- Back-to-back sessions totaling 3 hours trigger the mid-conversation re-disclosure even though no single session crossed the threshold.
- The disclosure string has a single source of truth, and, where the persona speaks, its spoken-line and transcript renderings compare byte-identical.

## Operability

- No-redeploy kill switch on the server flag: off reverts to first-meeting-only disclosure while you debug; a force-on mode (disclose every session) is a useful over-compliance lever during an inquiry.
- The cadence threshold is config, not code: 3 hours today, plus a 1-hour minor setting that Hawaii requires now (unless a persistent disclaimer is shown) and the 2027 minor cadences also use (AGE-03 rides the same clock).
- Staged rollout: ship the marker column first as nullable with no backfill. Null reads as never disclosed, which correctly discloses on the user's next session. Nullable-no-default also means no table-lock risk on large user tables.

## Evidence To Keep

- The per-user disclosure timestamps are the audit record: you can tell a regulator "this user was disclosed to at 2026-08-14T09:12Z" (example).
- A dated record of the gate-scope decision (global vs per-persona) and of the placement decision on the New York clear-and-conspicuous standard.
- A dated post-deploy live-session verification for every release that touches the disclosure path.
- An element ledger. NY Section 1702 alone has multiple elements here: the day-start notice and the 3-hour continuing-interaction reminder, with the persistent label carrying the separate continuous standards. Track each element's status separately; never call a statute closed on a partial.

## Related Cards

- DISC-02: a direct "are you a real person?" must get a truthful answer on that turn; the daily line does not satisfy it.
- DISC-04: the persistent AI label carries CA Section 22602(a), ME, and EU Art 50(1)'s continuous burden between spoken disclosures.
- DISC-06: static disclosure surfaces elsewhere in the product reuse this card's canonical wording under the byte-identity rule.
- AGE-03: minor break reminders ride the same cumulative-interaction clock; build the clock once and parameterize the cadence.
