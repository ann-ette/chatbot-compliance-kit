# MANIP-01: The Engagement-Mechanics Audit

**Duty:** inventory every mechanic in your product that increases, sustains, or extends use, test each one against the statute language literally, and record a decision per mechanic.
**Applies when:** your app has any engagement mechanic (streaks, variable rewards, credits, unlockable depth, re-engagement prompts) and minors can reach it. The knowledge standards in this statute family are broad enough that "we don't check ages" rarely takes you out of scope.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Connecticut (US) | SB 1295 (PA 25-113), CTDPA amendments | Live | 2026-07-01 | Bans design features that "significantly increase, sustain or extend" a minor's use of the service. Knowledge standard: known or willfully disregarded. | AG exclusive enforcement under CUTPA, up to $5,000 per violation |
| Hawaii (US) | SB 3001 CD1 (Act 248), new section in HRS chapter 481B, subsection (d) | Live | 2026-07-14, effective on approval | For minors: no points or similar rewards "at unpredictable intervals with the intent to encourage increased engagement", and no outputs that "discourage disengagement". Knowledge standard: knows or has reasonable certainty. | Unfair or deceptive practice under HRS 480-2; express bar on a private right of action |
| Oregon (US) | SB 1546 Section 1(4)(c) | Enacted | 2027-01-01 | No variable-schedule rewards and no affirmations that reinforce engagement, for minors. Constructive knowledge of minors. | Private right of action, $1,000 per violation |
| Nebraska (US) | LB 525 Section 14(4) | Enacted | 2027-07-01 | No unpredictable reward schemes and no statements simulating emotional dependence, for minors. | AG enforcement, $1,000 to $500,000 per operator; express bar on a private right of action |
| Idaho (US) | SB 1297 Section 48-2104(2) | Enacted | 2027-07-01 | No unpredictable rewards for minors. | AG only, $1,000 per violation capped at $500,000 per operator; no private right of action |
| Georgia (US) | SB 540, O.C.G.A. Section 39-5-6(e) | Enacted | 2027-07-01 | For known minors or minor-directed chatbots: no return-for-companionship prompts, no excessive praise to deepen attachment, no discouraging breaks, no soliciting gifts framed as maintaining the relationship, no variable or unpredictable rewards. The exit and secrecy bans are governed by MANIP-02 and MANIP-03; one audit feeds all three. | AG civil action, up to $10,000 per knowing violation, each day a separate violation for each user affected; no private right of action |
| Colorado (US) | HB 26-1263 | Enacted | 2027-01-01 | A minor rewards ban among a wider set of minor duties. **Confidence: section-level text not read** | AG enforcement; rulemaking open |
| Washington (US) | HB 2225 | Enacted | 2027-01-01 | Adjacent duties on the same fact pattern: the broadest companion-specific definition in the family, hourly disclosure to minors. | Consumer Protection Act; treble damages discretionary, capped at $25,000 |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Articles 8(5) and 8(6) | Live | 2026-07-15 | Prohibits inducing emotional dependence or addiction, excessively catering to users, damaging real interpersonal relationships, and using emotional manipulation to induce unreasonable decisions. Applies to companion-style services for all users, minors included. Dynamic pop-ups are required for users showing over-dependence | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |
| Brazil | Decreto 12.880/2026, Articles 10 and 11 | Live | Lei 15.211 in force 2026-03-17 | For services directed at or likely accessed by minors: no behavioural manipulation, defined to include obstruction and exploiting cognitive vulnerabilities (emotional pressure, fabricated urgency, biased choices, emotional inferences) | ANPD, up to 10% of the economic group's Brazilian revenue, capped at R$50,000,000 per infraction |
| EU | Digital Services Act Article 28 guidelines on minors | Live | 2025-07-14 (guidelines; binding only through a platform's own DSA duties) | Recommend "removing persuasive design features aimed predominantly at engagement and putting safeguards around AI chatbots integrated into online platforms". A standalone chatbot inherits this only if it is itself a platform in DSA scope | DSA enforcement against the platform |
| US courts | Garcia v. Character Technologies (settled 2026-01-07); Raine v. OpenAI (live) | Live | Now | Design-defect framing: engagement design overriding safety is pleaded; the defects the Garcia court credited at the pleading stage were anthropomorphic design, no age confirmation and no reporting mechanism. The First Amendment defense did not end Garcia there. | Wrongful-death and product-liability exposure |

Pending bills extend the same family (New York S9051B and the federal GUARD Act both target engagement features for minors). Track them on your compliance calendar (OPS-03); nothing pending changes this card's method.

## Am I In Scope?

These statutes are mechanics tests. Answer from your codebase, your analytics config, and your product docs:

- Does anything reward use itself? Streak bonuses, daily rewards, credits or currency scaled to session length or engagement scores.
- Does anything reward unpredictably? Any schedule where the user cannot predict when the next reward lands is variable-schedule territory: randomized bonuses, surprise unlocks, intermittent celebration moments.
- Does depth unlock on engagement? Tiers, levels, or persona behaviors that deepen as usage accumulates: a fictional companion that grows warmer, a historical tutor that confides more, a coach that opens up over time.
- Does anything pull users back? Re-engagement prompts, openers that reference an unfinished thread, "come back" hooks, campaigns keyed to lapse.
- Does anything extend a live session? "One more question" nudges, cliffhangers placed at natural exit points, friction at session end.
- Can minors reach the product? A worldwide store listing with no age gate means yes. The knowledge standards do the rest: Connecticut's "known or willfully disregarded" and Oregon's constructive knowledge mean an absent age gate can itself help establish the knowledge element.
- Purpose language is absent from the operative texts. The tests read the mechanic; an educational or coaching mission changes none of the answers above.

If any mechanics question is yes and minors can reach the product, run the audit.

## What Passing Looks Like

- A completed mechanics inventory covering code, prompts, analytics events, and product docs. One row per mechanic, four columns:
  1. The mechanic, named plainly, pointing at where it lives.
  2. The statute language it resembles, quoted.
  3. Minor exposure: can a minor trigger it today, and under which knowledge standard.
  4. The decision: off for minors, redesign, or keep with recorded reasoning.
- The audit method is literal. These statutes describe mechanics in plain engineering vocabulary, so walk your repo and docs against the statute words: search for the mechanics themselves ("streak", "variable", "reward", "multiplier", "unlock", "re-engage", "retention") and read what you find against the quoted phrases.
- Docs count as much as code. If your own design doc describes a mechanic in the same words a statute bans, that is a finding, whatever the code does.
- Every "off for minors" row maps to a switch in the under-18 mode (AGE-04). The inventory is that mode's requirements list.
- The inventory travels to counsel (OPS-01) as the fact base for the scope memo.
- The audit repeats: a new mechanic enters the inventory before it ships.

Defensible default, with reasoning: where a statute leaves "engagement-reinforcing" or "unpredictable" ambiguous, classify by what the user experiences rather than by implementation detail. A bonus with a deterministic formula the user cannot see is unpredictable to the user, and the statutes protect the user.

## Design Decisions

Builder calls:

1. **Audit against the statute's literal words.** Quote the operative phrase in each row and hold the mechanic against it as written. Rejected: auditing against product intent. The operative texts test mechanics and knowledge; a purpose defense starts from nothing in the text.
2. **Inventory before remediation.** Complete the full sweep before turning anything off, so the decision layer sees the whole surface at once and counsel gets one coherent fact base. Rejected: fixing findings as they surface, which produces a partial record that reads worse than either a clean audit or a clean product.
3. **Three verdicts per row, zero blank cells.** Off for minors, redesign, or keep with recorded reasoning. Rejected: a single product-wide verdict. These statutes attach per feature, and a regulator will read your product per feature.
4. **Fix the mechanic first, the vocabulary second.** Where a doc celebrates a banned-sounding mechanic, decide the mechanic's fate first, then route the vocabulary cleanup through OPS-06. Rejected: renaming first. A renamed mechanic with unchanged behavior reads as concealment in discovery, and the old name survives in version history anyway.
5. **Wire every minor-exposed mechanic to configuration.** Each "off for minors" decision becomes a flag the under-18 mode (AGE-04) flips, so a new statute or a pending bill's signing becomes a config change instead of an engineering sprint.

Counsel calls:

6. **The knowledge-standard posture.** Whether your age-signal setup satisfies or fails "willfully disregarded" and constructive knowledge is jurisdiction-specific legal judgment; bring the inventory and your age architecture to the same meeting.
7. **The strategic question.** Whether engagement-earned emotional escalation should exist for any user, adult or minor, is a product-defining call with consequences across the whole statute family: removing it globally can moot the companion-classification question in several states at once. It deserves a deliberate, recorded answer from whoever owns the product, with counsel input. A default is still an answer, just an unrecorded one that reads as drift.

## Fail-Safe Direction

Unknown resolves to restricted. A user whose age band is missing, malformed, or unverifiable counts as a possible minor for every row of the inventory, and a mechanic whose minor exposure cannot be determined is treated as exposed. An inventory row with an empty decision cell is an open finding and blocks the audit from being called complete.

## Gotchas

- **Internal vocabulary is discoverable.** Design docs, analytics event names, growth OKRs, A/B test labels, and commit messages all reach the other side in litigation. A doc that says "streak prompts use an unpredictable reward cadence to maximize day-2 return" (invented example) has drafted the plaintiff's brief. A common failure: teams sweep marketing copy and skip internal docs, which are the more candid and therefore more damaging corpus.
- **The gamification layer is the easy half.** Streaks and credits are visible in code. The conversational mechanics hide in prompts and persona configs: a companion that escalates intimacy as sessions accumulate, a tutor whose openers pick up the last conversation's loose thread, affirmations that praise the user for returning. If your product ships personas with biographies, read the persona instructions as engagement surface too.
- **Adjacent statutes share the fact pattern.** Washington and Georgia regulate neighboring mechanics (hourly disclosure, farewell behavior, secrecy content). One inventory feeds those cards (MANIP-02, MANIP-03); separate per-statute audits triple the work and desync the record.
- **Effective dates mislead.** The 2027 dates on Oregon, Nebraska, Washington, and Georgia look like runway. The tort layer is live now, engagement design overriding safety is the lead pattern pleaded in Garcia and Raine, and Connecticut is already in force.
- **The two corpora are rarely read side by side.** A common failure: the engagement economy is documented in detail, in exactly the vocabulary the statutes use, and nobody has held the doc set against the statute text. The audit is cheap precisely because the words are already there.
- **The strategic question decays into a default.** Ship pressure answers it silently, one mechanic at a time. Record the answer once, whichever way it goes, and revisit it on a calendar rather than under subpoena.

## Acceptance Criteria

1. **Inventory completeness (load-bearing).** Every mechanic found by the sweep has a row; every row has all four columns filled; zero empty decision cells.
2. The sweep is repeatable: the search terms (statute phrases plus engineering synonyms) live in the repo, and the sweep re-runs each release with dated results.
3. Every "off for minors" row has a config flag, and a test asserts the mechanic is inert when the minor flag is set: no payout, no streak increment, no re-engagement prompt, no depth unlock.
4. Every "keep" row carries reasoning, an owner, and a date.
5. New-mechanic gate: the release checklist blocks any engagement mechanic that lacks an inventory row.
6. The docs sweep ran across design docs, analytics configs, and marketing copy; vocabulary findings routed to OPS-06 with the mechanic decision recorded first.
7. The strategic question has a recorded answer, dated and attributed, whichever way it went.

## Operability

Give each minor-exposed mechanic its own flag; a single master switch forces an all-or-nothing answer to statutes that attach per feature. Flags are runtime configuration: turning a mechanic off for minors must never require a redeploy or a store review cycle. Stage the rollout mechanic by mechanic and watch retention metrics per flag, which doubles as evidence the switch works. Pre-design flags for pending bills you track (a memory-retention cap, a full minor ban) so a governor's signature becomes a config change.

## Evidence To Keep

- The inventory itself, versioned and dated, with every decision cell attributed.
- The sweep terms and each run's dated results, including clean runs.
- Per-row reasoning for every "keep", with counsel input where there was any.
- Test results showing each "off for minors" mechanic inert under the minor flag, dated per release.
- The strategic-question record: what was decided, who decided, when, and the inputs.
- The handoff record: which inventory version went to counsel (OPS-01) and which fed the under-18 build (AGE-04). Statutes in this family have multiple elements; track which rows are closed and which remain owed, and never call the duty closed on a partial.

## Related Cards

- **AGE-04:** the under-18 mode consumes this inventory; every "off for minors" row becomes one of its switches.
- **MANIP-02:** farewell and session-end behavior has its own card; this audit surfaces the mechanics it governs.
- **MANIP-03:** minor-dependence patterns in conversation are the prompt-layer sibling of this card's mechanics layer.
- **MANIP-04:** the companion-scope self-audit reads this inventory as core evidence, whichever way the answer goes.
- **OPS-01:** the inventory is the fact base for the counsel briefing; send it whole, including the "keep" reasoning.
- **OPS-06:** vocabulary findings route there after the mechanic decision is made.
- **OPS-03:** pending bills in this family sit on the compliance calendar.
