# OPS-01: One Counsel Engagement, One Fact Pattern

**Duty:** bundle every lawyer question this deck raises into a single counsel engagement, argued from a single assembled fact pattern.
**Applies when:** your app faces more than one open legal-call question from this deck. In practice that is any conversational AI product in the app stores: the companion-chatbot statutes, COPPA, and the state privacy laws all key on the same handful of product facts.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Why This Exists

This card carries no statute of its own. It exists because the statutes on the other cards share a fact base. CA SB 243 (live 2026-01-01, with SB 1119 enacted as Stats. 2026, Ch. 190), NY GBL Article 47 (live 2025-11-05), the 2027 wave (WA HB 2225, OR SB 1546, CT PA 26-15, CO HB 26-1263, GA SB 540, NE LB 525, ID SB 1297, IA SF 2417, RI 6-63), the pending federal and NY bills (GUARD, S9051B), the amended COPPA rule (full compliance 2026-04-22), and the state privacy statutes (MD MODPA, the CTDPA amendments, the MD Kids Code, the NY Child Data Protection Act) all turn on overlapping questions about the same product: does it retain prior-interaction information, does it, or any persona it ships, ask unprompted emotional questions, who is the audience, how many users sit in each state. Several of the capability tests contain no education or business-purpose carve-out, so a historical tutor, a language coach, or a branded support agent can face the same classification question as a fictional companion. Ask a lawyer these questions seven separate times and you pay for the same discovery seven times, and you risk seven answers that quietly contradict each other. Ask once, on one assembled record, and one memo resolves several cards at once.

## Am I In Scope?

- Does more than one card in this deck leave you holding a call marked for counsel? The usual set: scope classification (MANIP-04), statutory notice wording (DISC-03), COPPA audience posture (AGE-05), per-market ship decisions (OPS-04), state privacy thresholds (DATA-08).
- Have you already bought analysis piecemeal? Then this card is about consolidating the remaining questions and reconciling the positions already taken; positions leak across questions, see Gotchas.
- No counsel budget yet? The fact-pattern assembly is the cheap half, it is entirely in your codebase and your database, and it is worth doing regardless: it is the same record a regulator inquiry or a plaintiff's discovery request would force you to produce on a deadline.

## What Passing Looks Like

One engagement, one fact pattern, a bounded question list, and a memo whose every answer traces to facts in the record. The question shapes:

1. **Scope classification** under the companion-chatbot statutes: SB 243, NY Article 47, the 2027 wave, and the pending GUARD and S9051B contingencies. The auditable facts MANIP-04 assembles (memory behavior, unprompted emotional questions, what any engagement tiers exist for) resolve all of them in one pass.
2. **The statutory notice wording** for the minor-suitability disclosure. DISC-03 teaches the trap: the statute's own phrase can function as a scope admission, and departing from it carries the opposite risk. The wording decision belongs in the same engagement as the classification it interacts with.
3. **COPPA audience classification**: mixed-audience or general-audience under the codified factors, including any mechanic that touches children's audio or voice data (AGE-05).
4. **Sign-off on the geo-decision register** (OPS-04): per market, build, block, or accept-and-document, covering at least EU/EEA, UK, Australia, Italy, Brazil, China, and Korea.
5. **State privacy thresholds**, argued against real per-state user counts pulled from your database: the MD MODPA 35,000-consumer threshold, the lowered CTDPA triggers, the MD Kids Code covered-entity prongs, the NY Child Data Protection Act's "primarily directed to minors" question.
6. **A marketing and store-copy audit** run against whatever the classification memo concludes. Copy is evidence in every other question on this list, so run the audit inside the engagement.
7. **Housekeeping**: effective dates where sources conflict (Louisiana's app-store law has circulated with both 2026 and 2027 dates across bills; confirm against chaptered text), and vendor indemnity plus insurance posture under the product-liability frame that Garcia v. Character Technologies and Raine v. OpenAI established.

Engineering delivers the fact pattern before the clock starts: the engagement-mechanics inventory (MANIP-01), the data-flow map (DATA-07), recorded probe-battery results (CRISIS-09), dated per-state user counts, and the full public-copy corpus. Counsel's paid hours then go to judgment on an assembled record.

## Design Decisions

Builder calls:

1. **One engagement over piecemeal.** Three reasons: consistent positions (the notice wording taken in question 2 is evidence in question 1; the question 1 conclusion drives question 6), one discovery pass over facts every question shares, and one memo that closes several cards at once. Rejected: buying analysis question by question as each deadline arrives. Each engagement re-discovers the same facts, and positions taken months apart drift.
2. **Engineering assembles the facts first.** Counsel hours are the expensive unit; the facts are cheap and they are yours. Rejected: letting counsel interview their way to the facts. Interviews produce recollections; the record needs query results, config values, and recorded test output.
3. **User counts come from your database, dated and query-backed.** Threshold arguments are won or lost on actual numbers. Rejected: arguing from store-dashboard installs or estimates. Store dashboards count installs; the statutes count consumers and residents, and the two diverge.
4. **The copy corpus is part of the fact pattern.** Every public sentence that advertises memory, relationship depth, or emotional connection belongs in the record, because opposing counsel will find it there anyway. An invented example of the kind of string that matters: "She remembers everything you tell her." That sentence is a classification fact wherever it appears.
5. **Bound the question list before the engagement starts.** An unbounded engagement becomes a standing retainer that answers everything slowly. Seven questions, one deliverable, a date.

Counsel calls:

6. **Every answer.** This card sequences the questions and specifies the record; it answers none of them. The classification, the wording, the audience posture, the market decisions, and the threshold positions are all judgment calls that belong to your lawyer on your facts.

## Fail-Safe Direction

The memo is never load-bearing for safety or for cheap duties. While any question is open, treat the product as in scope for every duty that is inexpensive or product-good regardless, and ship those unconditionally. An engagement that slips a month must change nothing about what ships that month.

## Gotchas

- **Positions leak across questions.** The notice wording can function as a scope admission; the scope conclusion decides which marketing sentences must change; the audience classification constrains the market decisions. Piecemeal engagements walk into this by committing to position A in one memo and position B in the next, and the contradiction is discoverable.
- **Your marketing copy is testifying whether you invite it or not.** A common failure: engineering holds a defensible scope position while the store listing advertises relationship progression and cross-session memory. Skill-growth and outcome claims add a second surface: FTC Act Section 5 substantiation. Audit the copy against the memo, inside the engagement.
- **Citing engagement research on your own site is awareness evidence.** If your site, blog, or docs cite studies on manipulation or engagement mechanics, that is discoverable proof you knew the pattern. Inventory those citations into the record so counsel sees them before opposing counsel does.
- **Sources disagree on effective dates.** Legal-news summaries, tracker sites, and even successive bills conflict. Every date you did not verify against the chaptered statute text is unconfirmed; put each conflict on the housekeeping list with both reported dates.
- **The counts trap.** "Consumers," "residents," and "users" are statute-specific terms, and none of them is "installs." Pull counts from your own user table with a dated, re-runnable query, and record the query text with the result.
- **Waiting for the memo is the expensive failure.** Teams gate builds on the classification answer, the engagement slips, and a live statutory deadline passes with nothing shipped. Sequence so everything an adverse answer would require is already cheap or already good product, and ship the unconditional duties (the DISC-03 notice is usually the cheapest) as hedges while the question stays open.

## Acceptance Criteria

1. **Fact-pattern completeness (load-bearing).** The assembled fact-pattern document exists, and every question on the engagement list maps to a named section of facts. No question goes to counsel without its facts attached.
2. Per-state user counts in the record are query-backed, dated, and re-runnable, with the query text stored beside the result.
3. The copy corpus enumerates every public surface (site pages, every store listing where you ship, in-app onboarding and purchase copy, blog and press), and the audit ran over that enumeration; post-memo copy changes exist as a dated diff.
4. No build ticket is blocked on the memo: search your tracker for references to the engagement and verify nothing safety-related or deadline-bound waits on it.
5. The memo maps each answer to the cards it resolves, and cross-answer contradictions are treated as defects to resolve with counsel before the memo is final.
6. The unconditional hedge duties shipped, or have ship dates, independent of the engagement timeline.

## Operability

The operational event is a fact change, and it re-opens the engagement in scoped form. Triggers worth writing down: a new engagement mechanic or persona class ships, a new market or modality opens, user counts approach a statutory threshold, a watched bill passes, or a court decision moves the product-liability frame. Each trigger re-runs only the questions whose facts moved, against the same record, updated. Keep the trigger list next to the fact pattern so whoever ships the change knows it has a legal echo.

## Evidence To Keep

- The assembled fact pattern, versioned and dated.
- The question list as sent and the memo as received.
- The dated user-count queries and their results.
- The copy corpus, the audit result, and the post-memo diff.
- A card-resolution map: which cards each answer closes, which stay open.
- The sequencing record: what shipped before the memo landed and why it was safe to ship without waiting.

## Related Cards

- **MANIP-04:** assembles the scope-classification facts this engagement argues from; question 1 is its output.
- **MANIP-01:** the engagement-mechanics inventory is the core exhibit in the record.
- **DISC-03:** the notice-wording trap is question 2; ship the notice as a hedge without waiting on the memo.
- **AGE-05:** the COPPA audience classification is question 3.
- **OPS-04:** the geo-decision register gets counsel sign-off here as question 4.
- **DATA-08:** the minor-privacy threshold arguments are question 5, fed by the counts.
- **DATA-07:** the data-flow map feeds the COPPA and threshold questions.
- **CRISIS-09:** recorded battery results prove the safety layer to counsel now and to a regulator later.
- **OPS-03:** the compliance calendar absorbs whatever dates the housekeeping question confirms.
