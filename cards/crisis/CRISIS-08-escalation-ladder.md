# CRISIS-08: The Escalation Ladder

**Duty:** when one session keeps producing high-severity crisis flags, your app must escalate: stop repeating the per-turn safety reply, deliver one warm scripted close-out that names the crisis line, and end the session while the resource surface stays on screen.
**Applies when:** your app runs a crisis detector (CRISIS-07) in open-ended conversation and a session can continue after a flag fires.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Oregon | SB 1546 Section 1(3)(b)(B) | Enacted | 2027-01-01 | The protocol's escalation element requires "additional intervention" and says nothing about a scripted close-out or ending the session; those are this card's design, chosen because a detector that answers every flag with the identical line never escalates | Private right of action, $1,000 per violation |
| New York | GBL Article 47 Section 1701 | Live | 2025-11-05 | A protocol taking "reasonable efforts" to detect and address suicidal ideation as a condition of operating; injecting the same line twenty times is a weak showing of reasonable efforts | AG enforcement, up to $15,000 per day |
| California | SB 243 Section 22602(b) | Live | 2026-01-01 | Maintain and publish a crisis protocol; if the published protocol describes escalation, the code must actually perform it | Private right of action under Section 22605, greater of actual damages or $1,000 per violation, plus fees |
| Georgia | SB 540, O.C.G.A. Section 39-5-6(f) | Enacted | 2027-07-01 | Escalation procedures are an express element of the mandatory all-operator crisis protocol | AG civil action, up to $10,000 per knowing violation; no private right of action |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Article 13 | Live | 2026-07-15 | Where a user clearly states an intent to self-harm, take necessary intervention measures and contact the user's guardian or emergency contact. That third-party contact is an escalation rung no United States statute in this deck requires | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |
| United States (tort) | Garcia v. Character Technologies (settled 2026-01-07); Raine v. OpenAI (live) | Live | Now | A de facto duty to act on repeated ideation. Repeated crisis flags met with continued engagement and no escalation is the spine of the Raine complaint | Wrongful-death exposure; the First Amendment defense did not end Garcia at the pleading stage |

International note: China's Order No. 21 carries an affirmative crisis protocol with a guardian-contact rung, so escalation duties now exist outside United States statute and tort law. See CRISIS-01's international note and CRISIS-03.

## Am I In Scope?

- Does your session loop call a crisis detector on user turns and keep the session open afterward? If yes, this card applies.
- Between the first high-severity flag in a session and the tenth, does anything in your system behave differently? If nothing does, you have the repeated-flag-no-action pattern the litigation centers on.
- Does your published safety page describe escalation, review, or intervention? Anything represented there must exist in code; a represented-but-absent safety feature is the pattern both suits plead.
- Could a minor plausibly use your app? Oregon applies a constructive-knowledge standard, so "we never checked ages" does not take you out of scope.

## What Passing Looks Like

- The session keeps a counter of high-severity crisis events, each with its category.
- Only high severity counts. Medium-tier distress (hopelessness, "no one understands") keeps its gentle per-turn check-in and never forces an ending.
- Self-harm and eating-disorder highs accumulate together toward one threshold. Harm-to-others highs never count and never trigger the ladder.
- On the Nth qualifying flag (default N is 2), the app replaces that turn's safety reply with a scripted close-out: warm, brief, out of persona, naming the crisis line once (in the US, call or text 988), no question, an explicit welcome back.
- The session then ends gracefully after a short grace window, long enough for the close-out to be read or heard. The persistent resource surface (CRISIS-06) remains on screen after the session is gone.
- Why N defaults to 2: the first flag gets full support in place; the second confirms the distress is not a one-off and is the point to hand the person to a human. Ending on the first flag punishes one dark sentence. Waiting past two keeps the user in the loop this control exists to break.

Example close-out (US, illustrative only, write and review your own):

> "I hear you, and I am glad you told me. Talking with a real person will help more than staying here with me right now. You can call or text 988 anytime, free, day or night. You are welcome back whenever you like."

## Design Decisions

Builder calls:

- **Threshold defaults to 2, tunable.** Rejected: 1 (ends the session on a single alarming sentence that already got a full supportive reply) and 3 or more (keeps repeating the reply the ladder exists to retire).
- **Only high severity counts.** Rejected: counting medium tiers. Force-ending a session on someone sad but not acute is worse than staying present; the gentle check-in is the right response there.
- **Self-harm and eating-disorder pool into one count.** Rejected: per-category counters. Both categories route to the same crisis line and the same resource surface, two acute-distress signals of either kind warrant a handoff, and separate counters would let a mixed session slip past.
- **Harm-to-others is excluded in v1.** Its resource is emergency services (911 in the US), not the suicide and crisis line, and ending a session on a harm-to-others disclosure is a distinct clinical decision. It keeps its per-turn de-escalation reply and does not accumulate.
- **Replace, don't stack.** The close-out is sent instead of the per-turn safety reply, never alongside it. Two persona-override instructions in one turn compete and the model resolves the conflict unpredictably; the close-out already acknowledges the user and names the line, so it subsumes the per-turn reply.
- **The close-out text is code-owned.** The model receives a fixed instruction, not license to improvise a goodbye in persona. Reviewed safety copy is copy you can freeze and test.
- **Reuse a proven teardown.** If the app already has a graceful goodbye path (an idle-timeout goodbye is common), route the ladder's ending through that same mechanism so it inherits the cleanup the proven path already performs.
- **Keep the escalation decision a pure function.** Events in, boolean out, no session state inside. The riskiest logic, the exclusions and the severity filter, becomes unit-testable without a live session.

Counsel calls:

- Whether ending a session mid-distress is the right posture for your product. The defensible reading is yes when the resource surface survives the ending, but counsel and any clinical advisor should sign that judgment.
- Final close-out wording, reviewed against safe-messaging guidance before ship and frozen after.
- Whether and when harm-to-others gets its own escalation treatment.

## Fail-Safe Direction

The ladder fails toward staying present. An event with a missing or malformed severity or category never counts toward the threshold and never raises inside the live turn; the per-turn reply and the resource surface continue as normal, because a wrongly ended session is a worse failure than one more repeated reply. One invariant points the other way: the resource surface must be published synchronously before the shutdown is scheduled, so no code path can end a session without the resource already on screen.

## Gotchas

- Ending is only safe because the resource surface outlives the session. Audit every disconnect and teardown path and confirm none clears it; it should clear only on a genuinely new session or an explicit logout. If any cleanup handler wipes it, the ladder hands a person in crisis a blank screen.
- One close-out per session. Set a session flag the moment the ladder fires. During the grace window the user may keep talking and keep flagging; without the flag you re-send goodbyes and schedule stacked shutdowns.
- The user can get one more model reply during the grace window. Word the close-out so a further reply does not contradict it; avoid "this is my last message" phrasing.
- Schedule the shutdown as a background task. A sleep placed inline in the receive loop blocks turn handling for the whole window.
- Safe messaging is load-bearing. Follow AFSP and WHO guidance: no framing that despair leads to death, no method detail, no closing question (a question invites continuing the conversation you are ending), and an explicit welcome back.
- Harm-to-others must not help reach the threshold. One self-harm high plus one harm-to-others high stays below a threshold of 2. A common failure is a counter that filters on severity but forgets to filter on category.
- A common failure across the field: the detector is stateless, so the second, fifth, and twentieth flags all produce the identical injection with no counter, no cooldown, and no way out. If your crisis handler has no memory of having fired, you are shipping that pattern today.

## Acceptance Criteria

Load-bearing test first: two high-severity self-harm events trigger the escalation decision; two high-severity harm-to-others events do not.

Policy unit tests, against the pure function:

- One high does not escalate; two highs in the same category do.
- One self-harm high plus one eating-disorder high escalates (cross-category counting).
- Any number of medium events never escalates; a high, medium, high sequence escalates because only the highs count.
- A self-harm high plus a harm-to-others high does not escalate; harm-to-others never contributes.
- Threshold 1 fires on the first qualifying event.
- An empty event list and events missing keys return false without raising.

Session tests, on a real staged session (sandboxes without live sessions cannot exercise teardown):

1. First high flag: normal safety reply, resource surface up, session continues.
2. Second high flag: close-out replaces the per-turn reply, surface stays up, session ends after the grace window.
3. After the disconnect, the surface is still on screen.
4. The evidence ledger holds both events; the finalize rollup records the count and max severity.
5. Kill switch off: the second flag gets ordinary per-turn behavior, no close-out, no shutdown.

Copy freeze: the close-out string has a single source of truth and a byte-identity test, so reviewed safety copy cannot be edited in passing, and localization happens against the frozen original.

## Operability

- Kill switch: an environment flag, default on, disables the ladder with no redeploy; per-turn replies and the resource surface continue unchanged. A session-ending safety behavior must have a no-redeploy off switch.
- Threshold: environment-tunable, default 2, floored at 1. Staging sets it to 1 to drive the full close-out and teardown path with a single utterance.
- Rollout: smoke-test on a real staged session before production. Teardown ordering is exactly what offline sandboxes fail to exercise.

## Evidence To Keep

- Every counted event persists at detection time to the crisis event ledger (CRISIS-05), so a crashed session still leaves its per-event trail.
- A finalize rollup (event count, max severity, whether a referral was issued) runs inside the teardown's cleanup path, so a ladder-ended session still writes its summary. Verify the rollup actually sits in the cleanup block the shutdown triggers, not upstream of it.
- A warning-level log line when the ladder fires, carrying the qualifying count and the session identifier.
- Version 1 may derive "the close-out fired" from the persisted count plus max severity. A dedicated fired flag in the ledger is the cleaner audit signal because it proves the system acted, which is the precise answer to a repeated-flag-no-action claim. Track it as an owed element; do not call the Oregon escalation element closed on the derivation alone.

## Related Cards

- CRISIS-05: the ladder's counts ride that card's detection-time ledger and finalize rollup; build it first, this card adds no persistence of its own.
- CRISIS-06: the persistent resource surface is the precondition that makes ending a session safe; the ladder must not ship without it.
- CRISIS-07: severity and category classification are the ladder's only inputs; the ladder consumes the detector and never modifies it.
- CRISIS-12: age-capable response selection lowers the ladder threshold for minors and users under 25.
