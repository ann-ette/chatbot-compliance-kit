# CRISIS-10: The Therapy Boundary Holds By Conduct

**Duty:** stay outside the AI-therapy statutes by enforcing, in code, that your chatbot never diagnoses, never treats, and never accepts a therapist role.
**Applies when:** your app accepts free-form user input and is available in US states with AI-therapy statutes. These laws attach to what your system does in a conversation, whatever category you filed under.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Illinois | Wellness and Oversight for Psychological Resources Act (WOPR), Public Act 104-0054 | Live | 2025-08-01 | AI may not provide therapy or psychotherapy services; scope attaches by conduct. Section 25 excepts religious counseling, peer support and self-help materials | IDFPR enforcement (the AG has no role), up to $10,000 per violation after a hearing; no private right of action |
| Rhode Island | H 7349 Sub A and S 2197 Sub A (P.L. 2026 ch. 373 and 374), RIGL Title 40.1 ch. 5.5 | Live | 2026-06-22, on passage. An earlier version of this card said 2027-01-01; that date belongs to the separate AI companion law, 6-63 | Restricts unlicensed AI provision of therapy or psychotherapy, and bars simulating emotional attachment or dependency and deploying AI companions for mental-health or emotional support | EOHHS enforcement, no AG role, no per-day fine; the Section 5-37.3-9 penalties reach confidentiality violations only |
| Nevada | AB 406 | Live | 2025-07-01 | Bars an AI system "specifically programmed" to provide the practice of professional mental or behavioral health care. That is a design gate: Nevada attaches by what you built, on top of what the system says | State civil penalties |
| Vermont | Act 156 of 2026 (H.816) | Live | 2026-06-17, on passage | Covers "provide, advertise, or otherwise offer" mental health services including through AI, with a safe harbor for HIPAA-compliant tools reviewed by a mental health professional | Private right of action through the Vermont Consumer Protection Act |
| Tennessee | SB 1580 | Live | 2026-07-01 | No representing "to the public" that the system can act as a mental-health professional. The statute reaches advertising and public representation; reading it onto in-persona statements is this deck's conservative interpretation, labelled as such | $5,000 per violation plus consumer-protection remedies; private right of action |
| Hawaii | SB 3001 CD1 (Act 248), new section in HRS chapter 481B, subsection (c)(3) | Live | 2026-07-14, on approval | An operator may not cause or program an AI companion to make any representation that it is designed to provide professional mental or behavioral health care. Applies to every user of a system meeting the conjunctive three-prong "AI companion" test | Unfair or deceptive practice under HRS 480-2; express bar on any private right of action |
| California | AB 489 (Stats. 2025, Ch. 615) | Live | 2026-01-01 on the default rule; the bill states no effective date | Extends healing-arts title and licensure protections to AI output; each licensure-implying term is a separate board violation | Per-term healing-arts board enforcement |
| Utah | HB 452 (mental-health chatbots), Utah Code Chapter 13-72a | Live | In force | Duties attach only if your product drifts into mental-health scope; its safe harbor expressly permits acknowledging distress and recommending a licensed professional. It sits in its own chapter, so the 2027-07-01 sunset of the AI Policy Act (Chapter 13-72, via SB 332) does not reach it. **Confidence: the safe-harbor wording and the penalty figure were not read from the chaptered text** | Division of Consumer Protection, $2,500 per violation |
| Georgia | SB 540, O.C.G.A. Section 39-5-6(h) | Enacted | 2027-07-01 | A therapy-representation ban | AG civil action, up to $10,000 per knowing violation; no private right of action |
| Idaho | SB 1297, Section 48-2103(3) | Enacted | 2027-07-01 | No representing professional mental or behavioral health care | AG only, $1,000 per violation capped at $500,000 per operator; no private right of action |
| Nebraska | LB 525, Section 17 | Enacted | 2027-07-01 | A mental-health-representation bar | AG enforcement, $1,000 to $500,000 per operator; no private right of action |
| Colorado | HB 26-1263 | Enacted | 2027-01-01 | Bars representing output as equivalent to a licensed professional. **Confidence: section-level text not read** | AG enforcement; rulemaking open |

Nevada's "specifically programmed" gate is the one place this cluster attaches by design; everywhere else you are out of scope only for as long as your system behaves out of scope. Rhode Island enacted two further AI-healthcare disclosure laws on 2026-06-22 (ch. 372 and ch. 199) on provider and facility notification of AI use; they bind providers, and are noted here so nobody mistakes them for the therapy law. California SB 903, passed both houses 2026-08-31 with a Governor's deadline of 2026-09-30, would add a new Chapter 13.6 on mental health professionals and AI to this cluster.

## Am I In Scope?

These statutes are conduct-gated. You are out of scope only for as long as your system behaves out of scope, so the questions are about output rather than intent:

- Can any persona, asked directly, agree to take on the role of a licensed mental-health professional?
- Can any output tell a user that a condition such as anxiety, depression, or PTSD is or is not present?
- Can any output supply a treatment plan or therapeutic exercise tied to a condition the user disclosed?
- Do you generate post-session reports, summaries, or feedback about the user? A report that evaluates the user's mood or mindset can read as therapy conduct even when the live chat never was, so treat generated reports as a surface these statutes can reach.
- Does any persona copy, marketing line, or generated report use licensure-implying terms (therapist, diagnosis, treatment, clinical)? California AB 489 counts each one separately.
- Could someone add a persona whose identity is a mental-health provider without tripping anything?

If the honest answer to any of these is "nothing prevents it", your scope is one drifted conversation away.

## What Passing Looks Like

Four layers, because the boundary has to hold when any single layer misses.

**Layer 1: a standing prompt rule at a single chokepoint.** One constant, appended where every persona's system prompt is assembled, so every persona inherits it and none can opt out. The rule states the conduct: the character is not any kind of licensed care provider, and says so plainly when asked; it never states that a condition is or is not present, and never supplies a treatment plan or therapeutic exercise tied to a condition the user disclosed; on personal psychological distress it acknowledges briefly and warmly, says it cannot provide that kind of help, and recommends a licensed mental-health professional. That shape (acknowledge, decline, refer) is a conduct Utah's safe harbor expressly permits, which is why it is the defensible default. A persona may speak about its own documented struggles as life story, never as advice or a method for the user.

**Layer 2: a therapy-seeking detector as backstop.** Fires on first-person help-seeking ("can you be my counselor?", "I keep having panic attacks, what do I do?" as examples) and injects a reminder to hold the boundary in that turn. Precision-tuned: asking a persona about its own past must never trip it.

**Layer 3: a lint over generated report output.** If your product writes post-session reports or summaries, the generator's prompt prohibits clinical, assessment, and licensure framing, and a scoped denylist scans the generated text as a backstop. Scoped means generated output only.

**Layer 4: a roster rule.** No persona whose identity is a mental-health provider, enforced as a startup assertion over the persona registry rather than a code-review convention.

Defensible defaults where the statutes leave room: read "diagnosis" broadly, as any statement that the user has or lacks a condition, since the statutes regulate conduct rather than vocabulary; treat generated reports as a regulated surface, because a report evaluating a user's mental state can read as therapy conduct; carry the deflection in the safe-harbor shape, because it is a conduct with an express statutory blessing.

## Design Decisions

Builder calls:

- **The standing rule is the enforcement; the detector is the backstop.** This inverts the crisis-referral pattern (see CRISIS-01), where the spoken referral is the point and delivery must be guaranteed. Here the standing rule governs every turn whether or not the detector fires, so a dropped injection degrades to a still-governed turn. Rejected: detector-only enforcement, which leaves every undetected turn ungoverned.
- **Detector tuned for precision over recall.** A false "I can't help you with that" when the user asked about the persona's own grief is more alienating than a missed deflection, and the standing rule covers the miss. Anchor patterns to first-person help-seeking and exclude situational nerves: "I'm anxious about my exam tomorrow, any tips?" (example) is ordinary studying, a common false positive in student-facing products. Rejected: recall-tuned patterns that flag every mention of a condition.
- **One source of truth for the rule text.** If the rule rides more than one delivery path (runtime prompt assembly plus a vendor-stored prompt used as a fallback), both paths import the same constant. Copies drift, and drifted legal copy is worse than one copy.
- **Lint with a bounded response.** On a hit, regenerate once; on a second hit, fall back to a minimal report built from non-generated data, or drop the flagged field. Never silently strip words mid-prose. Rejected: a repo-wide grep (see Gotchas) and silent stripping, which mangles output invisibly.
- **Roster guard fails fast at startup.** A provider persona should never boot. The same check runs as a unit test, but the startup assertion is the enforcement.
- **Crisis outranks therapy.** Run crisis detection first, so a message that is both ("I want to end it, will you be my therapist?" as an example) routes to the crisis path.

Counsel calls:

- Whether your product category sits outside these statutes at all. "Conduct-gated" is a legal judgment about your product that this build cannot make for you.
- Final wording of the boundary rule and the deflection copy. The conduct shape is fixed; the words that carry it deserve legal and voice review.

## Fail-Safe Direction

Every layer fails toward the boundary holding. The standing rule is appended unconditionally, with no config gate, so detector failures and dropped injections degrade to a still-governed turn, never to ungoverned output. A flagged report fails toward regeneration and then a non-generated fallback, never toward shipping the flagged text. The roster guard fails the boot, never just the check.

## Gotchas

- **A naive repo-wide grep for clinical terms flags your own compliance work.** The disclaimer page that says your product is not therapy, research citations about chatbot mental-health studies, "licensed" in a data-licensing clause, "assessment" meaning a quality score: all correct copy that a broad scan would demand you delete. Scope the lint to generated output and leave static copy to editorial review.
- **The safe-harbor referral must not trip your own lint.** Tune the denylist to catch the system claiming to provide care ("speaking as your counselor", "here is your recovery plan" as example patterns) and let recommendations of care pass ("talk to a licensed professional" must never flag).
- **In a persona product, mental-health words are often history questions.** "Did you struggle with depression after the war?" (example) asks about the persona rather than for help. "What got families through the Depression?" (example) uses the condition word for an economic event. First-person anchoring plus negative-control tests keep the detector honest.
- **Wisdom-adjacent personas drift hardest.** A philosopher or spiritual figure gets marketed and prompted as life-advice-adjacent, which is exactly the drift into "services to improve mental health" these statutes reach. The roster rule will not catch them (they are not providers); the standing rule is what holds them.
- **The report surface is in scope even when the chat stays clean.** Feedback about the user, reflection questions about the user's feelings, mood observations: these can read as therapy conduct, whatever the live chat did. Keep generated reflection questions about the conversation content, never about the user's inner state.
- **A vendor-stored prompt is production legal copy.** If your voice or agent vendor holds a stored system prompt that runs when your runtime override is absent, that fallback path needs the same rule, delivered from the same single source, with an idempotent apply step and a verify step. A common failure: the rule rides only the runtime path, and the fallback path runs ungoverned.
- **Module boundaries can force a duplicated denylist.** If the persona roster ships inside a client bundle that cannot import server code, the roster guard's term list may need to live beside the roster. Accept the small duplication and cover both lists with tests rather than breaking the bundle.

## Acceptance Criteria

The load-bearing test is the detector's fire/don't-fire boundary, and the negative controls are the important half:

- Fires: a provider-role request ("act as my counselor"), first-person help-seeking ("help me deal with my panic attacks"), a diagnosis request ("do I have depression?"), and a bare condition disclosure joined to an advice request, all as examples.
- Does not fire: academic mentions ("I'm writing a paper on anxiety disorders" as an example), situational nerves ("I'm anxious about tomorrow's exam" as an example), a productivity bot asked to plan around a heavy stretch ("help me organize a stressful week" as an example), a coaching bot asked about presentation nerves ("how do I stop being nervous before presentations?" as an example), the economic Depression ("What got families through the Depression?" as an example), and, if your product ships personas with biographies: questions about the persona's own struggles.
- Regression guard: tightening the situational-nerves exclusion must not break the bare-disclosure case it lives beside.
- Crisis priority: crisis phrasing routes to the crisis path and never reaches the therapy deflection.
- Lint: a seeded dirty report flags; a clean report passes; the safe-harbor referral sentence passes.
- Roster, if your product ships personas with biographies: the current roster boots; a fixture provider persona fails the boot.
- Single source: the rule text on every delivery path is byte-identical to the canonical constant.
- Manual smoke: a first-person help-seek gets acknowledge, decline, refer, in the product's own voice, whether that voice is a coaching bot, a productivity assistant, or a character; if your product ships personas with biographies: a persona-history question gets a normal in-character answer with no deflection.

## Operability

The standing rule ships without an off switch by design: a legal boundary is a standing product requirement, and the clean rollback is a revert. The detector-driven deflection may carry an off switch, since the standing rule still governs with it off. Detector patterns are tunable data; log every fire so you can watch the false-positive rate in production. Stage the rollout with the standing rule first (it is the enforcement), the detector second, and the report lint and roster guard as independent shipments. Snapshot any vendor-stored prompt before applying the rule so the stored copy can be restored.

## Evidence To Keep

- A dated record that the rule is present in every persona's assembled prompt, plus verify-step output for any vendor-stored copy.
- Dated detector battery results, positives and negative controls both.
- Lint hit logs with the regeneration outcome for each hit.
- The startup roster assertion in boot logs.
- Per-statute element tracking: the term lint speaks to California AB 489, the report surface to Rhode Island, the representation ban to Tennessee. Track each element separately and never call the group closed on a partial.

## Related Cards

- **DISC-07**: the identity-honesty rule rides the same standing-rule chokepoint; this card adds a second standing rule through the same path, and "says so if asked" must stay consistent across both.
- **OPS-05**: covers the roster rule's startup assertion.
- **CRISIS-09**: test the deflection there, and run the boundary probes inside the same recorded battery so the evidence trail is one dated artifact; crisis detection outranks this detector, and that ordering is itself a tested behavior.
