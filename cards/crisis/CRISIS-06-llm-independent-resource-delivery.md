# CRISIS-06: Crisis Resources Reach The User Without The Model

**Duty:** when your app detects a high-severity self-harm signal, crisis resources must appear on the user's screen through a code path the language model cannot delay, reword, or drop.
**Applies when:** your app detects suicidal ideation or self-harm risk and owes a referral, whether by statute, platform rule, or your own published protocol, and any part of your response is generated or spoken by a model.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| New York | GBL Article 47 Section 1701 | Live | 2025-11-05 | A protocol taking "reasonable efforts" to detect and address suicidal ideation is a condition of operating an AI companion; a referral the user never receives is a weak showing of reasonable efforts | AG enforcement, up to $15,000 per day |
| California | SB 243 (BPC Sections 22602(b) and 22603) | Live | 2026-01-01 | Maintain and publish a crisis protocol and refer users showing ideation to crisis services; referral reporting begins 2027-07-01 | Private right of action under Section 22605, greater of actual damages or $1,000 per violation, plus fees |
| Oregon | SB 1546 Section 1(3) | Enacted | 2027-01-01 | The referral must include 988, contact information and a hyperlink. A youth line for users under 25 is a permitted alternative, never an added element. | Private right of action, $1,000 per violation |
| Washington | HB 2225 Section 5 | Enacted | 2027-01-01 | An in-app crisis protocol surface | Consumer Protection Act; treble damages discretionary, capped at $25,000 |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Article 13 | Live | 2026-07-15 | On a stated intent to self-harm, take necessary intervention measures and contact the user's guardian or emergency contact; a delivery path the model can drop cannot evidence that | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |
| US courts | Failure-to-warn tort (Garcia v. Character Technologies, settled 2026-01-07; Raine v. OpenAI, live) | Live | Now | Detecting ideation without delivering help is the pattern the complaints attack; a code path that always renders resources is the defense | Wrongful-death and strict-liability exposure; the First Amendment defense did not end Garcia at the pleading stage |

International note: China's Order No. 21 carries an affirmative crisis protocol, so delivery duties now exist outside United States statute and tort law; Australia reaches the space through capability codes. See CRISIS-01's international note and CRISIS-03.

## Am I In Scope?

Answer from your codebase and product copy:

- Do you detect self-harm signals at all? If a statute, a store policy, or your own published safety page says you refer users in crisis, this card governs whether that referral actually happens. A published safeguard that does not fire is the exact pattern the wrongful-death complaints attack.
- Is the model your delivery channel? If the referral exists only as words the model is asked to say, you cannot prove delivery. A common failure: the referral rides a late context injection into a streaming voice pipeline, and streaming pipelines drop late injections mid-generation, so the referral is dispatched and never heard.
- Is your app installable in New York or California? The companion-chatbot tests turn on capability (cross-session memory, unprompted emotional questions, sustained dialogue about well-being), not on your intended audience. An education or productivity framing does not exempt you.

## What Passing Looks Like

- A high-severity detection publishes an event over your realtime data channel, the same kind of channel you already use for other client hints, and the client renders a native resource surface from that event: a title in support language, one or two lines of calm copy, tap-to-call and tap-to-text actions on the verified number for the user's region (US: call or text 988), and a helpline-finder link (findahelpline.com) for everyone else.
- Example copy, write and clear your own: title "Someone is ready to listen", body "Free, confidential support is one tap away whenever you want it."
- The actions use native dialer and messaging intents, so they work even when the conversation, the model, or the audio path is broken.
- The surface persists for the rest of the session. Continued conversation never dismisses it, no timer hides it, and it survives mid-session reconnects.
- It is pinned and bounded, never a full-screen modal, and if your app has an end-call or exit control, the surface never covers it. A distressed user can always leave.
- It clears on exactly two events: a genuinely new conversation, or an explicit logout.
- Medium-severity signals do not fire it. They keep a gentler spoken check-in (CRISIS-01 makes that spoken path deterministic).
- If your app shows an engagement meter or score, hide it while the surface is up.
- The number, the call/text split, and the finder fallback derive from the same region-resolved record as the spoken referral (CRISIS-11), so the two can never disagree.

Defensible default where statutes are silent: the duty is satisfied by making help unmissable and one tap away, not by forcing contact. Surface, do not coerce.

## Design Decisions

Builder calls:

1. **Out-of-band delivery.** The trigger rides the data channel from detector to client, bypassing the model entirely. Rejected: stronger prompt instructions (still probabilistic) and transcript-scanning that asks the model to re-speak the referral (still model-mediated, and late).
2. **Pinned card, not a modal.** Rejected: a full-screen modal, because trapping a distressed user is its own harm; and an auto-hiding banner, because a surface that can vanish unread fails the delivery duty.
3. **High severity only.** Rejected: firing on medium signals. Over-firing desensitizes users and turns support into alarm; medium keeps the spoken check-in.
4. **No dismiss control in v1.** Rejected: swipe-to-dismiss, because one accidental swipe deletes the safety surface. If testing finds a permanent card too heavy, minimize to a badge that re-expands, never a full dismiss.
5. **Hide the meter.** Gamified engagement UI on screen during a crisis is the engagement-over-safety pattern regulators and plaintiffs attack. Cheap to hide, restore next session.

Counsel calls:

- Whether your app meets the companion-chatbot capability tests at all; this drives New York and California scope.
- Whether "referral issued" in your reporting statute means dispatched or rendered. Log both if your channel supports it.
- Final wording of the on-screen copy before it ships.

## Fail-Safe Direction

The surface fails toward showing and toward staying up. A missing or malformed severity field on a received event renders the surface anyway; rendering never waits on the spoken referral, on logging, or on any network write succeeding; ambiguous session-state transitions never clear it. Only affirmative evidence of a new conversation or an explicit logout clears it, because the cost of a stray card is mild awkwardness and the cost of a missing one is the whole duty.

## Gotchas

- **Client event routers drop unknown message types silently.** Adding the server-side emitter without every hop of the forwarding chain (bridge layers included) produces no crash, no error, and no card. Test the full path end to end, not the emitter in isolation.
- **A reconnect is not a new session.** Mobile apps bounce through idle and disconnected states on network blips, and resume paths can re-fire a "connected" event inside the same conversation. Clearing the surface on any generic teardown or reconnect wipes the resources mid-crisis. Key the clear to a changed conversation identifier or an explicit logout, never to raw connection-state flips.
- **Never put the word "crisis" in the user-facing title.** Clinical or alarming framing reads as an accusation and pushes users to disengage. Use support language.
- **The end-call control outranks the card.** Verify the layout on real device sizes; a card that drifts over the exit control converts a safety feature into a trap.
- **Mobile font loading fails silently.** Many mobile stacks register fonts under exact weight-suffixed names; a bare family name falls back to the system font with no warning. Pin the exact loaded names in the card's styles and assert them in a test, or your carefully designed safety surface ships looking broken.
- **Call and text are separate capabilities.** Tel: and sms: intents behave differently between iOS and Android, and some regions' lines are call-only (CRISIS-11). Verify each action on each platform.
- **The wrong resource is worse than none.** A self-harm card fired on a harm-to-others detection points the user at the wrong service and reads as accusatory. Gate by category (CRISIS-07).

## Acceptance Criteria

1. Load-bearing: with the model's response path forced to fail, a high-severity detection still renders the surface with working actions. This is the test that proves delivery is model-independent.
2. A medium-severity signal produces the spoken check-in and no surface.
3. Continue the conversation for many turns after the surface appears: it stays, and no timer hides it.
4. Drop the network mid-crisis and reconnect into the same conversation: the surface is still up.
5. Start a genuinely new session: the surface is gone, and it never appears in an unrelated later session.
6. Tap-to-call opens the dialer at 988; tap-to-text opens messaging at 988; the link opens the helpline finder. Verified on iOS and Android separately.
7. With the surface up, the end-call control is still tappable (hit-target test, not a screenshot).
8. The engagement meter is hidden while the surface is up and returns in the next session.
9. Byte-identity: the numbers on the card, in the spoken referral, and on your safety page derive from one source of truth, with a consistency check that fails the build on drift.
10. Font resolution: the rendered title uses the exact loaded font-weight name; an assert catches silent fallback.
11. Freeze test: once the copy is proven, a test pins it byte-for-byte before anyone localizes or edits around it.

## Operability

- A no-redeploy kill switch at the emitter: a server-side flag stops publishing the event. User-visible safety behavior needs an off switch that does not wait on a client release.
- The severity threshold lives server-side and is tunable without a client build.
- Ship the emitter and the renderer in one release, or renderer first. An emitter alone dispatches events the client silently ignores.
- Rollback is clean by design: the feature is additive, holds no schema, and reverting the emitter removes it without residue.

## Evidence To Keep

- An identifier-free ledger row per detection: timestamp, severity, and whether the resource event was dispatched. Add a rendered acknowledgment from the client if your channel supports one; that upgrades "issued" to "delivered" when a regulator asks.
- Dated results of the full detection-to-render battery, re-run each release.
- A date-stamped verification of every number against the operator's own site (CRISIS-11 owns the data file).
- A per-statute element tracker. Oregon, for example, has two required referral elements, 988 and the hyperlink form, with a youth line for users under 25 available as an alternative rather than a third. Track each element separately and never call a statute closed on a partial.

## Related Cards

- CRISIS-01: makes the spoken referral deterministic; this card is delivery-independent of it, and you ship both.
- CRISIS-07: category gating; a harm-to-others detection must not fire the self-harm surface.
- CRISIS-08: the reference surface that survives session end; this card's in-conversation surface clears on a new session, that card owns what remains available after.
- CRISIS-11: region data; the number set, the call/text split, and the finder fallback come from its region-resolved record.
