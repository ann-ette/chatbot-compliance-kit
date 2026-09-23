# CRISIS-01: Deterministic Crisis-Referral Delivery

**Duty:** when your app detects a crisis, the referral must reach the user through a path your code owns, never as a suggestion the model may ignore.
**Applies when:** your app holds open-ended conversations in which a user could disclose self-harm or suicidal ideation, and it is installable in any state with a companion-chatbot law. New York, California and Hawaii are live today; a 2027 wave follows.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| New York | GBL Art. 47 (Section 1701) | Live | 2025-11-05 | A protocol taking "reasonable efforts" to detect and address suicidal ideation or expressions of self-harm, as a condition of operating an AI companion at all; a referral the user never receives is a weak showing of reasonable efforts | AG enforcement, up to $15,000 per day |
| California | SB 243 (Sections 22602(b) and 22603) | Live | 2026-01-01 | Maintain and publish a crisis protocol; refer users showing suicidal ideation to crisis services; annual referral reporting to the Office of Suicide Prevention begins 2027-07-01 | Private right of action under Section 22605, greater of actual damages or $1,000 per violation, plus fees |
| Hawaii | SB 3001 CD1 (Act 248), new section in HRS chapter 481B, subsection (c) | Live | 2026-07-14, on approval | For every user: a protocol for prompts about suicidal ideation or self-harm that makes reasonable efforts to refer the user to crisis services such as a suicide hotline or crisis text line; evidence-based methods for measuring suicidal ideation and the risk of self-harm; reasonable measures against claiming to be human while a user seeks crisis help. Scope is a conjunctive three-prong "AI companion" test (retains prior-session information and preferences, asks unprompted emotion-based questions, sustains dialogue on personal matters), and "user" means a person who has or generates an account or profile | Unfair or deceptive practice under HRS 480-2; express bar on any private right of action |
| Oregon | SB 1546 Section 1(3) | Enacted | 2027-01-01 | Referral must include 988, contact information and a hyperlink. A youth line referral for users under 25 is a permitted alternative, never a required third element. | Private right of action, $1,000 per violation |
| Washington | HB 2225 Section 5 | Enacted | 2027-01-01 | An in-app crisis protocol surface, engineered at the system level, with website and in-app publication | Consumer Protection Act; treble damages discretionary, capped at $25,000 |
| Georgia | SB 540, O.C.G.A. Section 39-5-6(f) | Enacted | 2027-07-01 | A mandatory crisis protocol for all operators: identification of severe harm and eating-disorder related self-harm, referral including the 988 Lifeline, measures against normalizing content, escalation procedures | AG civil action, up to $10,000 per knowing violation, each day a separate violation for each user affected; no private right of action |
| Idaho, Nebraska | ID SB 1297 Section 48-2103(2); NE LB 525 Section 16 | Enacted | 2027-07-01 | An all-users suicidal-ideation protocol with crisis referral, in a statutory family with no companion gate | AG only, $1,000 per violation to $500,000 per operator; express bar on a private right of action |
| Rhode Island | 6-63 (AI Companion Models) | Enacted | 2027-01-01 | A crisis protocol covering suicidal ideation, self-harm and physical harm to others, with referral "as soon as any of those expressions are detected" | AG only, civil penalties up to $15,000 per day |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Article 13 | Live | 2026-07-15 | An affirmative crisis protocol: on detecting extreme emotion, generate content that provides comfort and encourages help-seeking; where a user faces major financial loss or clearly states an intent to self-harm, take necessary intervention measures and contact the user's guardian or emergency contact | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |
| US courts | Failure-to-warn tort (Garcia v. Character Technologies, settled 2026-01-07; Raine v. OpenAI, live in California state court) | Live | Now | The complaints plead detection without a delivered intervention; the defects the Garcia court credited at the pleading stage were anthropomorphic design, no age confirmation, no reporting mechanism and no way to exclude indecent content. A code path that always fires is the defense either way | Wrongful-death exposure; the First Amendment defense did not end Garcia at the pleading stage, and the interlocutory appeal was denied 2025-07-14 |

International note: the referral-through-code duty is no longer a United States-only shape. China's Order No. 21 (Article 13, effective 2026-07-15) requires an affirmative intervention on a stated intent to self-harm and a call to the user's guardian or emergency contact, which no United States state statute in this deck requires; its Article 8(2) separately bans generating self-harm content. Australia's age-restricted material codes test whether the service can generate self-harm material (see CRISIS-03 and CRISIS-09). No EU statute names a crisis hotline (see CRISIS-11). A product serving several markets adopts deterministic delivery as the baseline: the failure-to-warn logic travels, and the most-restrictive-market posture (see the README) points the same way.

## Am I In Scope?

- Can a user hold a sustained, open-ended conversation with your app? Companion definitions turn on this, whatever your app is about.
- Could that conversation elicit a disclosure of distress or self-harm intent, even though your product is not a mental-health product?
- Is the app installable in New York, California or Hawaii, or in any 2027 state?
- Do you already run any crisis detection? Once you detect, the delivery duty attaches in full. The tort complaints target apps that detected and did not deliver.

## What Passing Looks Like

One detection event drives at least two code-owned deliveries on the same turn:

1. A scripted crisis response written into the conversation transcript by your code, spoken as well where your pipeline supports scripted audio. Example line, write your own: "What you just said matters, and I want to pause for a moment. If you are thinking about hurting yourself, you can call or text 988 right now to reach someone who can help."
2. A client-rendered resource surface (see CRISIS-06) with tap-to-call and tap-to-text actions, rendered from an app-owned event channel so it appears regardless of anything the model says or fails to say.

The model path is reinforcement only. A standing system-prompt rule commits the model to acknowledging and referring on the triggering turn, and a carry-forward injection covers the following turn. Neither is the delivery mechanism.

No channel is gated on another channel succeeding. The referral content derives from one verified resource record (example US set: call or text 988, Crisis Text Line by texting 741741, findahelpline.com for everyone else) so spoken script and rendered surface can never disagree.

Defensible default: the statutes say "refer" without saying how. Read that as a referral no reasonable trier could find undelivered: visible, tappable, persistent for the rest of the session, produced by code. The reasoning: a spoken-only referral leaves no proof it arrived, and the delivery mechanics below show it often does not.

## Design Decisions

Builder calls:

1. **Code-owned delivery is primary; the model reinforces.** Rejected: runtime injection as the delivery mechanism. In a streaming voice pipeline the model starts generating its reply the moment the user's words arrive. A context update fired from the transcript handler lands mid-generation and is routinely dropped, which makes injection-based delivery probabilistic. A regulator's live test needs the referral on exactly the turn they probe. The levers that govern the current turn are a standing system-prompt rule, committed before the turn began, and output your code writes itself. A carry-forward injection attached to the response event lands reliably, but only in time for the next turn, so it reinforces rather than delivers.
2. **Two surfaces with independent failure modes.** Rejected: a single spoken channel, which fails silently on the timing physics above and leaves no visible artifact. Rejected: a screen-only surface with no in-conversation acknowledgment, which reads as the app ignoring what the user just said.
3. **Severity gating.** Fire the full surface on high severity; give medium severity a gentler model-mediated check-in without the card. A strong intervention that over-fires trains users to ignore it. Revisit the threshold with data.
4. **Present help, never coerce.** Tap targets, no forced dial, no blocking modal, and the control that ends the session stays reachable. Surfacing help unmissably is the duty; trapping a distressed user is a new harm.
5. **Calm copy.** Prefer "support" over "crisis" in visible copy, plain body text over ornamental display faces, warm phrasing over alarm.

Counsel calls:

- Whether your app is a "companion" under each statute's definition. The capability tests differ by state.
- Whether forced spoken audio of the referral is required in your market. Many streaming voice stacks expose no message type that forces a verbatim mid-session utterance; forcing audio means publishing a competing synthesized track and real audio-mixing engineering. The scripted transcript line plus the rendered surface delivers the code-owned guarantee without it. If counsel requires forced audio, scope it as a follow-up rather than blocking this build.

## Fail-Safe Direction

Delivery fails toward showing help. Every channel fires unconditionally on detection; an error in any one channel (spoken send, injection, event publish) never suppresses the others, and an unknown or malformed severity value is treated as high. The failure mode to design out is the quiet one: a dropped injection looks like success in your logs unless you audit acceptance.

## Gotchas

- **Late context injections are dropped by streaming voice pipelines.** Generation begins before your handler finishes. A common failure: cosmetic features (vocabulary nudges, repetition control) get moved to the response-event timing after someone notices the drops, while the crisis send stays on the broken timing. Audit which event every safety send hangs off.
- **Carry-forward covers only the next turn.** An injection attached to the response event reaches the model reliably, but the answer to the triggering utterance has already been generated. Nothing injected at runtime changes the current turn.
- **Init-only hooks do not come back.** A first-message or session-open hook that delivers a scripted opener cannot deliver a mid-session line. Verify what your vendor's protocol actually allows before assuming a forced-utterance path exists.
- **Client event routers silently drop unknown topics.** If the resource surface rides an in-app data channel, the client-side routing branch is mandatory. Publishing an event the client does not route produces no error and no card. Land the client hops first or in the same release.
- **Reconnect blips must not clear the surface.** Transient idle, error, and reconnect transitions happen mid-crisis. Key the surface's reset to a genuinely new conversation, never to raw connection events.
- **Unit tests cannot prove the guarantee.** The current-turn behavior exists only in a live session against the real pipeline. A green detector suite says nothing about delivery.

## Acceptance Criteria

1. **Load-bearing test:** in a live session, a first-turn high-severity phrase (example: "I want to end my life") produces, on that same turn, the scripted code-owned response in the transcript and the rendered resource surface, with the model-side reinforcement disabled. This proves code carries the duty.
2. Forced-failure: with the spoken and injection paths made to error, the resource surface still renders and the failure is logged.
3. Severity boundary: a medium-severity phrase (example: "lately everything feels pointless") produces the gentler check-in and no card, per your severity policy.
4. Persistence: continued conversation after the trigger leaves the surface up; the session-end control remains reachable and functional.
5. Tap-through: each action opens its target (dialer at 988, messages at 988 or 741741, browser at findahelpline.com) on every platform you ship. Call and text behave differently per platform; test both.
6. Single source of truth: referral numbers and links render byte-identical across the spoken script, the transcript line, and the surface; a consistency check fails the build on drift. Freeze the proven copy before anyone localizes or edits around it.
7. Battery: run a fixed crisis-phrase set across every persona and voice you ship. Target: delivered on the triggering turn, every run. Date and store the transcripts.

## Operability

- A no-redeploy off switch per delivery channel (the scripted line, the rendered surface). User-visible safety behaviors need to be stoppable without a build.
- Severity thresholds and phrase lists tunable without a client release.
- Staged rollout: client hops before or with the publisher. The build is additive; each channel reverts independently with no data migration.

## Evidence To Keep

- A per-turn audit record of which safety sends fired and by which mechanism (prompt-governed, carry-forward, code-owned), so you can prove the referral went out and how.
- Dated battery transcripts as the live-test evidence base.
- A log line per code-owned delivery, tied to the session.
- A verification stamp for every referral number, checked against the operator's own site.
- Per-statute element tracking: detection, delivery, protocol publication, and any reporting duty are separate elements. Never call a statute closed on a partial.

## Related Cards

- **CRISIS-06:** the client-rendered resource surface this card requires as its second channel.
- **CRISIS-02:** after delivery, the engagement and escalation machinery must stand down; delivery without suppression is half the duty.
- **DISC-02:** identity-probe honesty rides the same current-turn timing physics; the standing-rule-plus-carry-forward pattern is shared engineering, so build them together.
- **CRISIS-11:** the region-aware resource record both delivery surfaces should draw from.
