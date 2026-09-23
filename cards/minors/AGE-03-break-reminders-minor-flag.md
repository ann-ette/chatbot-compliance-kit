# AGE-03: Break Reminders And The Minor Flag

**Duty:** once you know a user is a minor, remind them to take a break, and restate that they are talking to an AI, on a recurring cadence measured in cumulative interaction time.
**Applies when:** minors can use your app and you have, or should have, knowledge of who they are. In California the duty is live until 2026-12-31 and gates on actual knowledge, and SB 1119 deletes it from 2027-01-01 (see the table). Hawaii's hourly version, gated on actual knowledge or reasonable certainty, has been live since 2026-07-14. The 2027 wave extends the duty to minors you should have known about and tightens the clock in Washington, Georgia and Connecticut.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California | SB 243, Section 22602(c) | Live until 2026-12-31 | 2026-01-01. **Repealed by SB 1119 (Stats. 2026, Ch. 190, approved 2026-09-10), effective 2027-01-01.** The deletion carries no operative date of its own, so the default rule sets it | For known minors: a notification every 3 hours of continuing interaction reminding the user to take a break and that the chatbot is artificially generated and not human, plus measures preventing sexual content. SB 1119 replaces the fixed 3-hour reminder with usage reminders and an AI notice reinforced periodically during extended interactions, with no fixed interval, plus a default one-hour limit on each continuous session that only a parent can change (a new Chapter 11.6, see AGE-04), all operative 2027-07-01, which leaves six months with no California minor cadence on the face of the statute | Private right of action under Section 22605, greater of actual damages or $1,000 per violation, plus fees |
| Hawaii | SB 3001 CD1 (Act 248), new section of HRS chapter 481B | Live | 2026-07-14, effective on approval | For users the operator knows, or is reasonably certain, are minors: a persistent visible disclaimer, or a notice at the start of each session plus a reminder at least once per hour of continuous interaction to take a break and that the conversation is artificially generated and not with a human | Unfair or deceptive practice under HRS 480-2; express bar on a private right of action |
| Oregon | SB 1546 Section 1(4) | Enacted | 2027-01-01 | Minor-protection duties attach on constructive knowledge (the operator knows or has reason to believe the user is a minor), and Section 1(4)(b)(B) adds a 3-hour break reminder for those users | Private right of action, $1,000 per violation |
| Washington | HB 2225 Section 4(2) | Enacted | 2027-01-01 | Hourly disclosure cadence for minors, the tightest reminder clock in the set | Consumer Protection Act; treble damages are discretionary and capped at $25,000 |
| Georgia | SB 540, O.C.G.A. Section 39-5-6(b) and (e) | Enacted | 2027-07-01 | Hourly disclosure for known minors or minor-directed chatbots (3 hours for everyone else), and a ban on discouraging breaks | AG civil action, up to $10,000 per knowing violation, each day a separate violation for each user affected; no private right of action |
| Idaho | SB 1297, Section 48-2104(1) | Enacted | 2027-07-01 | For minors: a persistent disclaimer, or disclosure at session start plus every 3 hours | AG only, $1,000 per violation capped at $500,000 per operator; express bar on a private right of action |
| Iowa | SF 2417 | Live | In force 2026-07-01; duties apply from 2027-07-01 | 3-hourly reminder cadence for minors. **Confidence: the 3-hour figure was not read from the chaptered text at the last pass** | Attorney General enforcement, civil penalties |
| Connecticut | PA 26-15 (Substitute SB 5), Section 5(b) | Enacted | 2027-01-01 for the AI companion duties | At least hourly disclosure for minors during continuous interaction, unless a static written notice stays visible throughout | Unfair or deceptive trade practice, enforced solely by the Attorney General (Section 5(c)); Section 42-110g disapplied; no private right of action |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法 (no official English title) | Live | 2026-07-15 | A continuous-use reminder every two hours for all users, dynamic pop-ups for users showing over-dependence, and a minors mode with periodic reminders and duration limits | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000. The suspension order and the safety-assessment filing are the real teeth |

New York's 3-hour continuing-interaction reminder applies to all users, minors and adults alike; that duty lives on DISC-01 and the clock that serves it lives on DISC-08. This card is the minor overlay on that same machinery. One watch item with no instrument yet: the United Kingdom's DSIT said on 2026-07-15 that ministers will require regular breaks for under-18s using chatbots.

## Am I In Scope?

- Does your app meet the companion-chatbot capability tests? Human-like conversation, cross-session memory, and any mechanic that deepens the relationship with use put you in California's territory whether your product is a fictional companion, a coach, or a historical tutor. There is no education exemption.
- Do you know any user's age? The moment your neutral age screen (AGE-01) or a store age signal (AGE-02) lands, you hold actual knowledge, and California's duty attaches to every user the merged band marks as under 18. Shipping those two cards creates this card's trigger, so plan them together.
- Even without an age surface, count on the constructive-knowledge markets: a teen-admitting store rating, school-adjacent marketing, or classroom copy is evidence you should have known minors were present. Oregon reaches that standard in 2027, and OS-level age-bracket signals arrive the same year, with California AB 1043 making the request for them a developer duty rather than a push you receive.
- Can interaction accumulate? If users can hold or chain conversations, cumulative time is reachable and the clock duty is real, whatever your per-session limits are.

## What Passing Looks Like

- One `isMinor` flag, derived from the merged age band that AGE-01 and AGE-02 produce under the more-restrictive-wins rule. The flag is the single minor-knowledge fact the rest of the system consumes.
- The flag switches the DISC-08 cumulative interaction clock from the all-user cadence to the minor cadence: 3 hours by default, held in config so it can drop to 1 hour with no code change. Hawaii requires the hourly setting now unless a persistent visible disclaimer is shown, and Washington adds it from 2027-01-01.
- The clock measures cumulative interaction time per user across session boundaries. Twenty short sessions in an afternoon accumulate toward the same threshold one long session would.
- At each threshold the interstitial carries both required elements: the break language and the AI restatement. Something like "You have been chatting for a while. This is a good time to take a break. Remember, you are talking with an AI, a computer program rather than a person." (example wording, write your own). The reminder recurs at each multiple of the cadence: 3 hours, 6 hours, 9 hours.
- Every reminder fired lands in the audit trail as an event: user, timestamp, cadence in force, cumulative minutes at trigger.
- The same flag keys AGE-04's under-18 restriction profile, which carries the sexual-content-prevention half of the California Section 22602(c) duty. One flag, two consumers, one source of truth.

Defensible default for what the statute leaves open: "continuing interaction" is undefined, so treat interaction as continuing across a same-day gap of ordinary length rather than resetting the clock at every session boundary. Resetting per session would let the duty be defeated by the very usage pattern (many short sessions) most typical of the users it protects.

## Design Decisions

Builder calls:

- **Build to the stricter knowledge standard once.** Actual-knowledge statutes flip to constructive-knowledge statutes within a year of each other, so design the flag pipeline as if you will always know, rather than rebuilding when the standard moves under you. Rejected: an actual-knowledge-only build that ignores store signals, which would need reopening for Oregon and for the OS-level signals.
- **One flag, derived, never set by hand.** `isMinor` is computed from the merged age band and nothing else writes it. Rejected: per-feature age checks scattered through the codebase, which drift and disagree.
- **Ride the all-user clock.** The minor cadence is a parameter on DISC-08's existing cumulative clock and interstitial. Rejected: a second, minor-only timer, which doubles the machinery and guarantees the two clocks eventually disagree about what time it is.
- **Cadence as config.** 3 hours by default, 1 hour for Hawaii today and for Washington from 2027, and any future number a new statute picks lands as a value change.

Counsel calls:

- What your distribution facts do to the knowledge standard: store rating, marketing copy, and audience data decide whether you can rely on the actual-knowledge gate at all.
- Whether your product contests companion-chatbot scope, which changes the posture of this duty without changing the cheapness of building it.

## Fail-Safe Direction

When the age band is missing, malformed, or conflicting, resolve toward the minor cadence, consistent with AGE-04's more-restrictive-wins rule. When the flag lookup or the clock itself errors, fire the reminder rather than skip it: an extra reminder to an adult costs a moment of mild friction, a missed reminder to a minor is a statutory violation with a private right of action attached.

## Gotchas

- **Spend caps are not break reminders.** A common failure: a team points at per-session duration or spend limits as the compliance story. Those caps keep any single session under the statutory clock while letting a user run many capped sessions an hour indefinitely with no nudge. The duty tracks cumulative interaction time, so only a clock that survives session boundaries satisfies it.
- **Shipping the age gate arms this duty.** Knowledge arrives the moment AGE-01 or AGE-02 lands, and with it the live California duty. An age screen shipped a sprint ahead of the reminder machinery creates a window where you knowingly serve minors with no reminders, which is worse on paper than not knowing. Sequence the builds so the flag has a consumer on day one.
- **A guilt-tripping reminder trips the manipulation statutes.** A break reminder that pleads ("your tutor will be sad if you leave now", an invented example of the failure) or dangles a reward for staying reads as simulated emotional dependence and distress-on-exit under the engagement-design bans (MANIP-02). Keep the copy plain, neutral, and short, and freeze it once counsel has seen it.
- **The reminder recurs.** "Every 3 hours of continuing interaction" means a series, so a one-shot interstitial that fires once per day undercounts. Test the 6-hour firing, since off-by-one bugs hide at the second threshold.
- **The clock and the flag fail independently.** A working clock with a stale flag gives minors the adult cadence; a working flag with a reset-happy clock never reaches the threshold. Test the pair together, on realistic multi-session traffic.

## Acceptance Criteria

- **Load-bearing test: the flag switches the cadence.** With `isMinor` true, the interstitial fires at 3 cumulative hours; with it false, the all-user cadence from DISC-01 governs. Both assertions in one test, run against realistic session traffic.
- Cumulative accounting survives session boundaries: a scripted run of many short sessions totaling 3 hours fires the reminder; the same total in one session fires it at the same threshold.
- The rendered reminder contains both required elements, break language and AI restatement, verified against the single source of truth for the copy, byte-identical wherever it renders.
- Setting the cadence config to 1 hour makes the reminder fire hourly, with no code change.
- The second threshold fires: 6 cumulative hours produces a second event.
- Every firing writes an audit event carrying user, timestamp, cadence, and cumulative minutes.
- Missing or malformed age band runs the minor cadence; a forced flag-lookup error still fires the reminder.
- Freeze test on the decided reminder copy, so nobody edits or localizes around it without tripping the review that produced it.

## Operability

The cadence, the continuing-interaction gap, and the copy are config values. The interstitial is a user-visible behavior, so it gets a no-redeploy off switch, separate from the clock itself: the clock keeps counting and logging even when the surface is dark, so turning the reminder back on never restarts from zero. Stage the rollout: clock counting silently, then internal accounts, then known minors, watching the event ledger at each stage for cadence drift.

## Evidence To Keep

- The reminder-event ledger: every firing with user, timestamp, cadence in force, and cumulative minutes at trigger.
- The age-band source per session, so you can show which cadence ran and why.
- Cadence and copy config history: who changed what, when, to which value.
- The copy decision and its counsel input, dated.
- A per-statute element ledger for Section 22602(c): the reminder element and the sexual-content element (AGE-04) close separately; never call the statute closed on a partial.

## Related Cards

- **DISC-08:** the cumulative clock and interstitial this card rides; build that first, this card parameterizes it.
- **DISC-01:** the all-user disclosure cadence; the minor cadence is the stricter overlay on the same machinery.
- **AGE-01:** the neutral age screen whose band derives the flag, and the moment knowledge arrives.
- **AGE-02:** the store and OS age signals that merge into the band and will manufacture knowledge from 2027.
- **AGE-04:** the restriction profile the same flag keys, carrying the sexual-content half of the California duty.
- **MANIP-02:** the farewell-manipulation bans that constrain the reminder's wording.
