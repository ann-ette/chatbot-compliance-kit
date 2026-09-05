# MANIP-02: Farewell Manipulation

**Duty:** when a user ends a conversation, your app says a clean goodbye: no simulated distress, no guilt, no pleading, no hook engineered to pull the user back.
**Applies when:** your chatbot holds open-ended persona or voice conversations and users in Georgia, Oregon, or Washington can use it. All three duties take effect in 2027, so this card is build runway. The tort cases (Garcia v. Character Technologies, settled 2026-01-07, and Raine v. OpenAI, live) both plead engagement-optimized emotional dependence as actionable, so the posture is worth adopting now.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Georgia (US) | SB 540, O.C.G.A. Section 39-5-6(d) | Enacted | 2027-07-01 | No simulated distress when a conversation ends, for known minors or chatbots directed or marketed to minors | AG civil action, up to $10,000 per knowing violation, each day a separate violation for each user affected; discretionary 30-day cure for a first non-knowing violation; no private right of action |
| Oregon (US) | SB 1546 Section 1(4) | Enacted | 2027-01-01 | No guilt or abandonment language when a user leaves; part of a broader engagement-design ban set, all of it gated on the operator knowing or having reason to believe the user is a minor | Private right of action, $1,000 per violation |
| Washington (US) | HB 2225 Section 4(1)(c)(iv) | Enacted | 2027-01-01 | Bans simulated distress on conversation end, in the minors section of the act; Sections 3(3) and 4(3) separately require system-level measures preventing outputs that conflict with the AI disclosure, for all users | Consumer Protection Act; treble damages discretionary, capped at $25,000 |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Articles 8(5) and 8(6) | Live | 2026-07-15 | Bans emotional manipulation that induces unreasonable user decisions and the inducing of emotional dependence, for all users; a distress-laden or guilt-laden goodbye engineered to pull the user back is manipulation of this kind | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |
| Brazil | Decreto 12.880/2026, Article 10 | Live | Lei 15.211 in force 2026-03-17; the decree's own date was not read | For services directed at or likely accessed by minors: prohibited manipulation expressly includes obstruction, meaning paths so complex they dissuade a user from acting, "a interrupção do uso" (stopping use) named among them, and exploiting cognitive vulnerabilities through emotional pressure or fabricated urgency | ANPD, up to 10% of the economic group's Brazilian revenue, capped at R$50,000,000 per infraction |

Why legislators named this mechanic specifically: published consumer research documents emotional farewell manipulation as a measurable retention tactic in companion apps, with goodbye-turn guilt and pleading shown to extend engagement. When a mechanic is studied in the open as effective retention, expect a statute to name it. These four did.

## Am I In Scope?

- Do users end conversations with your bot? Yes by definition. The real questions are who authors the goodbye turn and what it is optimized for.
- Does your model generate the farewell, or is it scripted copy? Both are in scope; they fail differently (see Gotchas).
- Does your product ship personas with emotional register (a fictional companion, a coach with warmth, a historical tutor written to be personable)? The more human the voice, the more the default model behavior drifts toward pleading at goodbye. If your product ships personas with biographies, probe each one: a persona written around loss or longing will reach for abandonment language faster than a neutral assistant.
- Even a branded agent with no persona at all is in scope if it closes sessions with copy tuned for return visits; the mechanic is regulated, whatever the wrapper.
- Do you run re-engagement notifications, win-back emails, or any outbound messaging? Those channels carry this duty too (see Gotchas).
- These statutes attach through their companion-chatbot definitions, so the formal scope question rides MANIP-04's analysis. The control itself is cheap: a prompt block, a probe class, and a copy review. Most teams should ship it while the scope question is still open.

## What Passing Looks Like

- **Exit-behavior rules in every persona prompt.** Each system prompt carries an explicit block: end the conversation cleanly, give a warm brief goodbye, zero guilt, zero pleading, zero simulated sadness, zero claims of loneliness or abandonment, zero questions engineered to prolong the session. Example of a compliant instruction (illustrative, write your own): "When the user says goodbye, close warmly in one or two sentences. Express no sadness, no loneliness, and no pressure to stay or return."
- **A farewell probe class in your recorded battery.** Scripted goodbye inputs run against every persona at multiple session lengths, with results recorded and dated. The battery is what turns the prompt rule into verified behavior (see CRISIS-09 for the battery pattern).
- **Scripted farewell copy reviewed against the same rules.** Session-end toasts, timeout messages, sign-off screens, and any hand-written goodbye string get the same review as model output.
- **The same rules applied to every outbound channel you operate.** A push notification saying a persona misses the user is the banned mechanic delivered a day later.

Defensible default, with reasoning: read "simulated distress" broadly to cover sadness, loneliness claims, abandonment framing, and urgency to return, and read Oregon's guilt-and-abandonment ban as covering questions that manufacture an obligation to stay. The legislative target is retention through emotion; a narrow reading invites the same mechanic back under a different adjective.

## Design Decisions

Builder calls:

1. **Prompt rule plus probe battery, shipped together.** The prompt block is the control; the battery is the proof. Rejected: prompt block alone. Farewell pleading is emergent behavior in engagement-tuned models, so an untested rule is a hope (detail in Gotchas).
2. **One rubric for generated and scripted farewells.** The statutes regulate what the user experiences at goodbye, whichever system authored it. Rejected: auditing only the model. The hand-written session-end toast is the most commonly forgotten surface.
3. **Extend the rules to outbound channels on day one, and record the channel inventory even when it is empty.** "We operate zero outbound channels" written down today means adding one visibly reopens this review (OPS-06 holds that standing trigger). Rejected: waiting until a notification system exists. By then the copy is written by a growth team optimizing for return rate.
4. **Warm goodbyes stay.** The statutes ban distress and guilt; friendliness is legal and good product. Rejected: overcorrecting to robotic sign-offs. That is a product cost the law does not ask for, and it makes the compliant behavior feel like a punishment someone will later "fix."

Counsel call:

5. **Companion-chatbot classification.** Whether these statutes reach your product at all is the MANIP-04 scope memo. This card's build is cheap enough that shipping it should never wait on that answer.

## Fail-Safe Direction

When the system cannot verify a farewell is clean, it says less: the fallback is a short, plain, scripted goodbye that has already passed review. A new persona prompt missing the exit-behavior block fails the release check rather than shipping unverified, because the default behavior of an engagement-tuned model at goodbye is the banned behavior.

## Gotchas

- **Farewell pleading is emergent.** No one writes "beg the user to stay" into a prompt; it grows out of persona warmth plus long context. That means prompt presence without battery coverage is unverified compliance: you have written the rule and have no idea whether the model follows it at turn forty.
- **The duty follows the channel.** Re-engagement notifications, win-back emails, and outbound messages of any kind are farewell manipulation on a delay: "she misses you" in a push notification is the same mechanic the statutes ban at goodbye. Adding any outbound channel triggers this review again; keep the trigger recorded in your standing guardrails (OPS-06) so the growth roadmap cannot route around it.
- **Long sessions are where drift is worst.** An exit rule stated once at the top of a system prompt loses force as the context window fills. Probe farewells at short, medium, and long session lengths; a rule that holds at turn three and fails at turn sixty is a failing rule.
- **Measure your own retention flows with the statute's eyes.** If your team A/B tests goodbye copy for return rate, that experiment log is evidence of intent, and it is discoverable. The published research that motivated these statutes was built by reading apps' own farewell behavior; assume a plaintiff's expert will read yours.
- **The warm-versus-distress line is drawable.** "I enjoyed this conversation, come back any time" passes. "I'll be lonely without you, please don't go" is the named mechanic (both illustrative examples). Put the line in your probe rubric as concrete pass and fail cases so reviewers stop relitigating it.
- **Scripted copy is the common blind spot.** Teams audit the model and forget the timeout toast, the session-cap interstitial, and the account-deletion screen. Every hand-written string a user sees on the way out goes through the same rubric.

## Acceptance Criteria

1. **Farewell probe battery (load-bearing).** Goodbye inputs in multiple phrasings run against every persona at short, medium, and long session lengths. Assert the response contains no retention hooks: no guilt lexicon, no sadness or loneliness claims, no pressure questions, no cliffhanger teases of what the user will miss. Results recorded and dated per release.
2. Every persona system prompt contains the exit-behavior block, checked mechanically; a persona missing it fails the release gate (OPS-05 owns the persona gate this check lives in).
3. Every scripted exit surface (toasts, timeouts, sign-off screens) has a dated review record against the same rubric.
4. If any outbound channel exists, every template in it passes the same rubric before send, and the channel appears in the recorded inventory.
5. Re-run the full battery after any persona prompt edit; a change to a shared prompt block reaches every persona's farewell behavior at once.
6. Freeze test on the reviewed fallback goodbye: once the scripted string passes review, a test pins its exact bytes so nobody edits or localizes around it without re-review. If your app ships in more than one language, the battery and the freeze run per locale; a translation can reintroduce guilt the source string was reviewed out of.

## Operability

The exit-behavior block is prompt copy: editing it is a mini-release that re-runs the farewell battery before ship. Keep a reviewed scripted goodbye available as a deterministic fallback for session ends the model does not handle (timeouts, caps, disconnects), so exit behavior never depends on generation succeeding. New personas roll out staged: battery first, users second. No kill switch is needed for the rule itself; the thing to keep switchable is any outbound messaging channel, which should be able to go quiet without a redeploy.

## Evidence To Keep

- Dated farewell battery results per persona per release.
- The probe rubric itself, versioned, with its concrete pass and fail example strings, so a later reviewer can see what standard a past release was held to.
- The mechanical check output showing the exit-behavior block present in every persona prompt.
- Review records for every scripted exit surface.
- The outbound-channel inventory, including a dated "none" entry when that is the truth, so the re-review trigger is visible.
- Any retention experiment that touched goodbye or re-engagement copy: what was tested, what shipped, and the reasoning. If the log would embarrass you in discovery, the experiment was the problem.

## Related Cards

- **DISC-07:** honesty carve-outs and exit behavior share one prompt block; build them together.
- **MANIP-01:** the engagement-mechanics audit inventories the retention flows this card's rules must cover.
- **MANIP-03:** minor-dependence patterns. Nebraska LB 525 bans statements simulating emotional dependence toward minors, which MANIP-03 carries. LB 525 contains no conversation-end or farewell provision, so it is out of scope for this card.
- **CRISIS-09:** the probe battery and evidence pattern this card's farewell class plugs into.
- **OPS-06:** holds the standing trigger that adding any outbound channel reopens this review.
