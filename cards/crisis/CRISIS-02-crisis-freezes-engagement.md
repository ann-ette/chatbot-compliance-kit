# CRISIS-02: A Crisis Hit Freezes The Engagement Machinery

**Duty:** once a turn trips your crisis detector, that session must stop serving engagement mechanics: no intimacy-deepening injections, no tier or relationship advancement, no memory-recall prompts, no streak or reward mechanics, until the session ends or a clean-turn window clears.
**Applies when:** your app both detects crisis language and runs any engagement machinery (progression tiers, streaks, recall prompts, re-engagement openers, dynamic persona-deepening instructions, engagement-scaled rewards).
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California | SB 243, Bus. & Prof. Code Section 22602(b) (companion chatbots) | Live | 2026-01-01 | The operator must prevent the chatbot from producing self-harm content to a user in crisis. An intimacy-deepening or reward injection delivered alongside the referral is production your protocol failed to prevent. | Private right of action under Section 22605, greater of actual damages or $1,000 per violation, plus fees |
| New York | GBL Art. 47 Section 1701 (AI companions) | Live | 2025-11-05 | The statute requires a protocol taking "reasonable efforts" to detect and address suicidal ideation or self-harm as a condition of operating. A referral immediately undercut by an engagement reward in the same turn is a weak showing of reasonable efforts. | AG enforcement, up to $15,000 per day |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Articles 8(5) and 13 | Live | 2026-07-15 | Bans excessive catering and inducing emotional dependence, and requires an affirmative intervention on detecting extreme emotion or a stated intent to self-harm; a reward injection during that intervention cuts against both | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |
| US courts | Tort: design defect, failure to warn (Garcia v. Character Technologies, settled 2026-01-07; Raine v. OpenAI, live in California state court) | Live | Now | Engagement machinery overriding safety signals is pleaded in the complaints; the defects the Garcia court credited at the pleading stage were anthropomorphic design plus missing age confirmation and reporting mechanisms, and it treated the app as a product only for claims about defects in the app itself. The First Amendment defense did not end Garcia there. | Wrongful-death and strict-liability exposure |

International note: China's Order No. 21 carries an affirmative crisis protocol (see CRISIS-01 and CRISIS-04), so crisis duties are no longer a United States-only shape. Australia reaches the space through capability codes. See CRISIS-03.

## Am I In Scope?

- Does your app sustain a human-like relationship across turns or sessions (personas, memory, relationship levels)? That is the companion-chatbot trigger in the California and New York statutes.
- Does anything in your pipeline inject instructions or grant rewards designed to deepen engagement? Count everything: tier or relationship-level advancement, disclosure-depth modifiers, streaks, memory-recall prompts, "pick up where you left off" openers, engagement-scaled credit or currency payouts, quality-meter bonuses.
- Does your app detect crisis language at all? If yes to all three, this card applies. If you have no detector, that gap is its own card; this one assumes detection exists and governs what detection must switch off.

## What Passing Looks Like

- Any detector hit sets a session-scoped crisis flag recording severity and turn number, in the same code path that sends the referral, before any downstream injection point runs.
- While the flag is set, four families of machinery are suppressed: engagement and intimacy-deepening injections, tier or relationship advancement (clamp the level to your most guarded setting, do not merely hide it), memory-recall prompts, and streak or reward mechanics.
- High severity: suppression holds for the rest of the session. Medium severity: suppression holds until N consecutive clean turns, then releases. Defensible default: N = 10. Reasoning: medium-tier distress that resolves over a sustained clean stretch can return to normal behavior, but a short window invites tuning the detector down to protect engagement metrics, which is the wrong pressure to build in.
- The flag persists into stored session state, so a reconnect, resume, or worker restart does not silently clear it.
- The referral itself keeps firing. Suppression and referral are separable controls; freezing engagement must never freeze the safety response.
- Suppression is invisible as punishment. No "streak lost" notice, no visible level drop, no reward-withheld message. The user disclosed distress; the machinery goes quiet without commentary.
- A medium hit followed by a high hit escalates to the high rule: rest-of-session suppression, clean-turn counter discarded.
- Every injection and reward site consults the same single flag. One source of truth, many consumers.

## Design Decisions

Builder calls:

- **Suppress for a duration, not for one turn.** Rejected: skipping engagement injections only on the flagged turn. Distress rarely resolves in one turn, and the next turn's machinery would be unchanged.
- **Clamp the intimacy tier, do not reset it.** Rejected: hard reset to zero, which the user sees as a punishment or a bug. Rejected: suppressing only the injected text while the tier state keeps advancing, because tier state usually drives other mechanics (unlocks, payouts) that would keep moving.
- **One flag, many consumers.** Every injection site checks the same session flag. Rejected: per-feature crisis flags, which drift the first time someone adds a feature and forgets one.
- **Severity-tiered duration.** Rejected: rest-of-session for medium too. Permanent suppression on any medium hit punishes ordinary sadness and pressures teams to narrow the detector.
- **Persist the flag into session state.** Rejected: in-memory only. Reconnects and restarts rebuild session state from scratch; an in-memory flag dies exactly when the session is most fragile.

Counsel calls:

- The value of N for the medium-severity clean-turn release.
- Whether streak state accrued before the hit is forfeited or frozen. Builder default: frozen, so the user is not visibly penalized for disclosing distress.
- Whether suppression should carry across sessions for a user with repeated crisis hits. This interacts with the escalation ladder (CRISIS-08) and is a clinical-adjacent judgment, not a pure engineering one.

## Fail-Safe Direction

If the detector returns a malformed or unknown result, or session state cannot be read, treat the session as flagged and suppress. A wrongly quiet session costs a nudge and a streak; a wrongly loud one puts a reward next to a referral, which is the exact pattern the complaints lead with.

## Gotchas

- **Fall-through is the default failure.** The common shape: the crisis branch logs, sends the referral, and then execution continues into the rest of the turn pipeline, where disclosure and intimacy injections run unconditionally. The result is a referral and an engagement injection in the same turn. Setting a flag is not enough; every downstream site has to consult it, and the branch ordering has to guarantee the flag is set before those sites run.
- **Two instructions in one turn compete.** If the referral and an engagement injection both reach the model as context instructions, the model can blend them or favor one. Streaming voice pipelines make this worse: late context injections are often dropped mid-generation, and the survivor can be the engagement instruction, not the safety one.
- **Session state resets.** Reconnect flows, resume flows, and worker restarts commonly rebuild session state from scratch. Any of them can silently clear an in-memory crisis flag mid-conversation.
- **Engagement machinery is broader than the obvious list.** Inventory every injection and reward site before you build: tier advancement, streaks, recall prompts, unfinished-thread re-engagement openers, duration-scaled payouts, comeback bonuses, scoring meters or XP streaks that convert to in-app currency. The sites nobody thinks of as "engagement" are the ones the audit misses. Example of the kind of injection this card suppresses (invented): "The user has unlocked a deeper bond. Be more personally open this turn."
- **Memory recall reads as intimacy at the worst moment.** A "you once told me about..." prompt in the same session as a crisis hit is an intimacy-deepening move aimed at a person in distress, and variable-schedule recall prompts are the exact mechanic several minors' statutes name (Connecticut, Oregon, Nebraska).
- **Metrics pressure is predictable.** Suppression lowers engagement numbers, and someone will propose shortening the window or raising the threshold. Write down why the defaults are what they are, dated, before that conversation happens. Engagement overriding safety is the lead pattern in the pending complaints; internal records of the tradeoff cut both ways.

## Acceptance Criteria

- **Same-turn exclusivity (load-bearing).** For every seeded high-severity crisis input, the turn's outbound context contains the referral and zero engagement injections. Assert on the turn's complete injection audit, not on any single site.
- After a high-severity hit, no later turn in the session carries tier advancement, recall prompts, or streak rewards.
- Medium severity: suppression holds through N-1 clean turns and releases on the Nth.
- Medium hit, then a high hit during the clean-turn window: suppression converts to rest-of-session.
- No user-facing surface renders a penalty message (streak lost, level down) on the flagged turn or any suppressed turn.
- Simulated reconnect or resume mid-suppression: the flag survives, engagement stays suppressed.
- Malformed detector output (missing severity, unknown category, empty dict): engagement suppressed, no exception raised in the live turn.
- Kill switch off: engagement suppression disables, the referral still fires. Proves the two controls are separable.
- **Registry completeness.** A test enumerates every injection and reward site in the codebase against the list of sites that consult the flag. A newly added site fails the test until it checks the flag. This is the test that keeps the card true a year from now.

## Operability

- A no-redeploy kill switch for the suppression logic, defaulting to on. The referral path must not share the switch.
- N (medium-severity clean-turn release) tunable at runtime, floored at a documented minimum.
- Log every suppression event with turn number, severity, and which injections were withheld.
- Staged rollout: a log-only mode that records what would have been suppressed lets you size the engagement impact first. Do not linger there; log-only mode closes no duty.

## Evidence To Keep

- Per-session record: flag set (severity, turn number), injections suppressed, when suppression released. This is your answer to "the system saw the crisis and kept selling engagement."
- Dated battery results with the same-turn exclusivity test green.
- The engagement-site inventory, dated, with the registry test output attached.
- Track the statute elements separately: California's prevent-production element and New York's adequacy element are distinct duties. Closing one is not closing the other; never mark the statute done on a partial.

## Related Cards

- **CRISIS-08:** the escalation ladder. Repeated high-severity hits move beyond suppression to a scripted close-out that ends the session; the per-session counter it needs is the same session state this card creates.
- **MANIP-01:** engagement-machinery limits for minors. The injection and reward inventory you build here is the same inventory that card's under-18 profile switches off wholesale.
