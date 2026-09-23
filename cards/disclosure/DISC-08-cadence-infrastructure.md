# DISC-08: The Cumulative-Interaction Clock

**Duty:** re-deliver the AI disclosure after a statutory amount of accumulated interaction in a day, on a clock that keeps counting across sessions.
**Applies when:** your app is a companion-style chatbot available to New York users (an all-users duty, live) or to California users you know to be minors (live until 2026-12-31, then repealed by SB 1119; see the table). Hawaii's hourly cadence for users the operator knows, or is reasonably certain, are minors has been live since 2026-07-14. Georgia adds a 3-hour all-users cadence with an hourly minor cadence in 2027, and Washington, Oregon, Iowa and Connecticut add minor cadences the same year. This card builds the clock and the delivery machinery; DISC-01 owns the disclosure policy itself.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| New York (US) | GBL Article 47, Section 1702 | Live | 2025-11-05 | Re-disclosure of AI status at least every 3 hours of continuing interaction, for all users, adults included | AG enforcement, up to $15,000 per day |
| California (US) | SB 243, Bus. & Prof. Code Section 22602(c) | Live until 2026-12-31 | 2026-01-01. **Repealed by SB 1119 (Stats. 2026, Ch. 190, approved 2026-09-10), effective 2027-01-01.** The deletion carries no operative date of its own, so the default rule sets it | For users the operator knows are minors: a break reminder plus an AI reminder at least every 3 hours of continuing interaction. SB 1119 replaces the fixed 3-hour cadence with usage reminders and an AI notice reinforced periodically during extended interactions, with no fixed interval, plus a default one-hour limit on each continuous session that only a parent can change, all in a new Chapter 11.6 (see AGE-04) operative 2027-07-01, six months after the deletion | Private right of action under Section 22605: greater of actual damages or $1,000 per violation, plus fees |
| Hawaii (US) | SB 3001 CD1 (Act 248), new section of HRS chapter 481B | Live | 2026-07-14, effective on approval | For users the operator knows, or is reasonably certain, are minors: a persistent visible disclaimer, or a notice at the start of each session plus a reminder at least once per hour of continuous interaction to take a break and that the conversation is artificially generated and not with a human | Unfair or deceptive practice under HRS 480-2; express bar on a private right of action |
| Georgia (US) | SB 540, O.C.G.A. Section 39-5-6(b) | Enacted | 2027-07-01 | Disclosure at the start of each session and at least every 3 hours for all users, dropping to every hour for known minors or chatbots directed or marketed to minors | AG civil action, up to $10,000 per knowing violation, each day a separate violation for each user affected; a discretionary 30-day cure for a first non-knowing violation; no private right of action |
| Washington (US) | HB 2225 | Enacted | 2027-01-01 | Hourly disclosure cadence for minors (Section 4(2)), on top of a 3-hour all-users baseline (Section 3(2)(b)) | Consumer Protection Act remedies; treble damages are discretionary and capped at $25,000 |
| Oregon (US) | SB 1546 Section 1(4)(b)(B) | Enacted | 2027-01-01 | A 3-hour break reminder for users the operator knows or has reason to believe are minors | Private right of action, $1,000 per violation |
| Iowa (US) | SF 2417 | Live | In force 2026-07-01; duties apply from 2027-07-01 | 3-hourly disclosure cadence for minors. **Confidence: the 3-hour figure was not read from the chaptered text at the last pass** | Attorney General enforcement, civil penalties |
| Connecticut (US) | PA 26-15 (Substitute SB 5), Section 5(b) | Enacted | 2027-01-01 for the AI companion duties; the act's other sections run from passage (approved 2026-05-27) to 2028-01-01 | Disclosure either continuously visible or delivered at the start of the first interaction in any 24-hour period, then at least hourly for minors and every 3 hours for adults during continuous interaction | Unfair or deceptive trade practice, enforced solely by the Attorney General (Section 5(c)); Section 42-110g disapplied; no private right of action |

Rhode Island's 2027 companion-chatbot law (6-63) adds another 3-hourly notice for all users. It reuses this same clock with the same parameter. Washington's all-users baseline and Georgia's do the same, so by mid-2027 the all-users 3-hour clock serves four statutes and the hourly minor setting serves four. One of those four is live now: Hawaii's Act 248 has required the hourly minor reminder since 2026-07-14, unless a persistent visible disclaimer is shown instead.

## Am I In Scope?

- Can New York residents use your app? A worldwide store listing means yes unless you geo-block. New York's cadence duty covers every user, adult and minor alike.
- Does your product meet the companion tests these statutes share: adaptive human-like conversation, memory across sessions, the capacity to meet a user's social needs? A fictional companion is squarely in. A historical tutor, a coaching agent, or a branded assistant should run the same capability questions against its actual behavior, since the statutes test capability rather than marketing category.
- Do you ever know a user is a minor? California's cadence duty is knowledge-gated, Hawaii's gates on actual knowledge or reasonable certainty, and knowledge arrives the moment your age gate (AGE-01) or a store age signal (AGE-02) tells you. Shipping age infrastructure without cadence infrastructure creates the duty and misses it in the same release.
- Even if only the 2027 statutes reach you, this clock is the substrate every one of them rides. Building it now is cheaper than retrofitting it under a deadline.

## What Passing Looks Like

- A server-side cumulative interaction clock per user per calendar day, summing the user's interaction time across every session that day. If your sessions table already timestamps start and end, the clock is a query over data you already store, and no new tracking is required.
- At each threshold crossing (3 hours, then 6, then 9), the client fires an interstitial that restates AI status, and for known minors adds the break reminder. The check runs at session start (a user can arrive already over the threshold) and during live sessions (a user can cross mid-conversation).
- The cadence is a configuration value per statute, with a documented resolution order: baseline 3 hours for all users; the minor flag (AGE-03) switches the parameter to the strictest cadence among the user's applicable jurisdictions, with a 1-hour setting that Hawaii requires now (unless a persistent visible disclaimer is shown) and Washington, Georgia and Connecticut add in 2027. Adding a new statute becomes a config entry.
- Every reminder delivery is logged as an auditable event: pseudonymous user id, timestamp, cumulative minutes at fire, the cadence parameter in effect, and the surface that showed it.
- The daily reset boundary is defined once, in one timezone (UTC is the defensible default), and documented.

Defensible default, with reasoning: the statutes say "continuing interaction" without defining it. Summing all interaction time within the calendar day is the conservative reading. A stricter unbroken-run reading would let one-minute gaps reset the clock, which is the interpretation a regulator is least likely to accept from an app whose sessions are short by design.

## Design Decisions

Builder calls:

1. **Cumulative-per-calendar-day as the unit.** Rejected: a clock keyed to the login session, which under-delivers because a mobile login can persist for weeks, so anything scoped per login fires once and then goes quiet. Rejected: a clock keyed to the connection, which resets on every reconnect and, combined with any per-session length cap, never reaches the threshold at all.
2. **Server-side computation from stored session timestamps.** Rejected: a client-side timer, which resets on app kill, drifts, can be manipulated, and cannot follow a user across devices. The server view is the single source of truth and is the record you can produce as evidence.
3. **Parameterized cadence.** Rejected: hardcoding 3 hours. Hawaii's hourly minor cadence, live since 2026-07-14, and Washington's from 2027 would then each mean re-engineering the control; as config it is a one-value change, and the minor flag simply selects the parameter.
4. **An interrupting interstitial as the delivery surface.** Rejected: a passive toast or banner. Detail in Gotchas.
5. **Reminder copy drawn from the same canonical disclosure strings DISC-01 and DISC-04 use.** One constants module, byte-identity checked across surfaces, so the recurring reminder can never disagree with the session-start disclosure or the persistent label.

Counsel calls:

6. **Whether New York's prescribed disclosure form must appear verbatim in the recurring reminder** as well as at session start. The safe default while the question is open: reuse the decided string DISC-01 settled.
7. **Whether "continuing interaction" tolerates the summed-per-day reading** in each jurisdiction you serve. Ship the conservative default, record it as an interpretation, and be ready to adjust.

## Fail-Safe Direction

When inputs are missing or malformed, the clock over-reminds rather than staying silent: a session record without an end timestamp counts as still running, a user whose accumulated time cannot be computed gets the reminder at the next check, and unknown minor status falls back to the baseline all-users cadence with the control still on. An extra reminder costs the user a moment; a missed one is the statutory miss.

## Gotchas

- **Per-session caps exempt nothing.** A common failure: a team caps single sessions well under three hours and concludes the statutory clocks can never trip. The statutes measure continuing interaction, and back-to-back short sessions accumulate. A user running twenty five-minute sessions in an afternoon has crossed an hour and a half of interaction with zero reminders unless the clock sums across sessions.
- **The wrong clock unit fails quietly.** A login-session clock and a per-connection clock both produce a system that looks instrumented and never fires: one because the login outlives any meaningful measurement window, the other because the counter resets before it matters. Cumulative-per-day is the unit you can defend, and it is worth a test that proves the other two would have missed.
- **The daily reset is a decision, and an undocumented one is a liability.** Pick one timezone, apply it to every user, and write it down. A reset keyed to device-local time hands users a movable boundary (change the device timezone, reset the clock) and gives you a different compliance answer for the same user depending on a setting you never see.
- **The reminder has to actually interrupt.** A four-second toast rendered behind the keyboard is weak evidence that a reminder was delivered, and delivery is what the statute asks for. An interstitial the user acknowledges produces an event you can log and later defend. Example copy, invented for illustration: "You have been talking with an AI character for 3 hours today. This is a computer program. Consider taking a break."
- **Threshold crossings happen mid-session.** A user with 2 hours 50 minutes accumulated crosses ten minutes into their next conversation. A check that runs only at session start misses every crossing like that, so the live session needs its own periodic check against the server clock.

## Acceptance Criteria

1. **Simulated session sequences (load-bearing).** Feed the clock a scripted day of sessions that crosses the threshold (a) mid-session and (b) across a session boundary; assert the interstitial fires within the defined tolerance in both cases, and again at the next multiple.
2. **Accumulation across sessions:** many short sessions summing past the threshold trigger the reminder even though no single session comes near it.
3. **Timezone boundary cases:** sessions straddling the UTC day boundary allocate time to the correct day, and a device-timezone change mid-day moves nothing.
4. **Minor flag switch:** flipping the AGE-03 flag changes the active cadence parameter and only the parameter, verified for the 1-hour setting.
5. **Audit trail:** every fired reminder appears as an event with user, timestamp, cumulative minutes, and parameter, and the count of fire events matches the count of threshold crossings in the simulation.
6. **Fail-safe direction:** a session record with a missing or malformed end timestamp yields a reminder at the next check; assert the over-remind direction explicitly.
7. **Delivery evidence:** the interstitial requires an acknowledgment, and the acknowledgment logs as its own event, distinct from the fire event.
8. **String consistency:** the reminder's AI-status line is byte-identical to the canonical disclosure string shared with DISC-01 and DISC-04.

## Operability

- **No-redeploy kill switch for the interstitial.** It interrupts live conversations, so a rendering bug needs an off switch that does not wait for a release. The clock keeps computing and logging while the surface is off, so the evidence trail survives the outage and shows what would have fired.
- **Cadence values, check interval, and firing tolerance are config,** changeable without a deploy and recorded when changed.
- **Staged rollout: log-only first.** Compute the clock and write would-have-fired events with the interstitial suppressed, compare event volume against expectations, then turn the surface on. The log-only phase doubles as a baseline for how much accumulated daily use your users actually reach.

## Evidence To Keep

- The reminder ledger: every fire and every acknowledgment, dated, with cumulative minutes and the parameter in effect.
- The config history for cadence values: who changed what, when, and why.
- The documented reset-boundary decision: timezone, rationale, date.
- The recorded interpretation of "continuing interaction" (summed-per-day) and the counsel input on it once you have it.
- Dated results of the simulation battery for each release.
- A statute ledger: the New York all-users element and the California known-minors element have separate triggers; track each as closed or owed, and never report the duty closed on a partial.

## Related Cards

- **DISC-01:** owns the cadence policy, what gets said and when disclosure is owed at session start; this card is the machinery that measures accumulated time and delivers the recurring reminder.
- **AGE-03:** supplies the minor flag that switches this clock's cadence parameter and adds the break-reminder content; break reminders ride this clock.
- **DISC-04:** the persistent AI label carries the continuous disclosure burden between reminders; the interstitial restates what the label already shows.
