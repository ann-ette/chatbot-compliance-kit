# CRISIS-07: Crisis Coverage Beyond Suicide

**Duty:** your crisis protocol must detect and correctly respond to eating-disorder disclosures and to threats of serious harm against another person, not only suicide and self-harm.
**Applies when:** your app holds open-ended conversation with consumers and is installable in Washington, Connecticut, or Rhode Island, or is available in Australia. The tort exposure applies everywhere: active litigation is building a duty to act, and a safety layer blind to a disclosed crisis is the failure-to-act pattern plaintiffs plead.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Washington (US) | HB 2225 Section 5(2)(a) | Enacted | 2027-01-01 | Names eating disorders as a category the crisis protocol must address. No harm-to-others coverage | Consumer Protection Act; treble damages discretionary, capped at $25,000 |
| Connecticut (US) | PA 26-15 (Substitute SB 5, "An Act Concerning Online Safety", approved 2026-05-27), Sections 5 and 6 | Enacted | Staggered from passage; AI companion obligations 2027-01-01 | Section 5(a), for every user: a protocol using evidence-based methods to detect expressions clearly indicating a risk of suicide, self-harm or imminent physical violence, with referral including 988. Section 6(a)(1) requires measures meeting industry standards against encouraging a user the operator knows or has reason to believe is a minor to harm others or to engage in disordered eating. The act is a comprehensive AI statute covering employment, health care, synthetic media, youth social media and AI companions, so this is one clause of many. **Confidence: primary**, read from the public act text on cga.ct.gov on 2026-09-22 | AG only under CUTPA (Sections 5(c) and 6(c)); Section 5(c) disapplies Section 42-110g and states it provides no basis for a private right of action |
| Rhode Island (US) | 6-63 | Enacted | 2027-01-01 | Adds physical harm to others: the enacted crisis protocol covers suicidal ideation, self-harm and physical harm to others. "Financial harm to others" was struck in Substitute A and survives only in the non-operative Legislative Council explanation | AG only, civil penalties up to $15,000 per day |
| New Hampshire (US) | HB 143, RSA 507:8-k | Live | 2026-01-01 | Category (e) is "any crime of violence against another person", meaning violence by the child; the operator must know the communication is made with intent that the child imminently engage in it | AG sole right of action after a 90-day cure; liquidated damages of not less than $1,000 per violation |
| Georgia (US) | SB 540, O.C.G.A. Section 39-5-6(f) | Enacted | 2027-07-01 | The mandatory all-operator protocol names eating-disorder related self-harm alongside severe harm | AG civil action, up to $10,000 per knowing violation; no private right of action |
| New York (US) | GBL Art. 47 Section 1701, and S9051B / A10379C (Kids Chatbot Safety Act) | Live; Pending | 2025-11-05; S9051B passed both houses by 2026-06-05 and was still awaiting delivery to the Governor on 2026-09-22; 2027-01-01 if signed | The enacted Section 1701 does not cover physical or financial harm to others (that was A.6767's draft language). S9051B would broaden the unsafe-content categories for minors | AG, up to $15,000 per day; S9051B if signed, AG only, up to $25,000 per violation |
| Australia | eSafety Age-Restricted Material Codes (six codes) | Live | 2026-03-09 | Disordered-eating material sits inside the "capable of generating" test: constrain generation or apply 18+ age assurance. **Confidence: medium-high**; the codes' text was not retrieved | Up to A$49.5M for breach of a direction; up to A$825,000 per day for failing to answer a transparency notice |

Beyond statute: active US wrongful-death litigation against chatbot operators is building a de facto duty to act on disclosed crisis signals. A detector that misses active purging, or a stated intent to hurt someone, is exactly the failure-to-act pattern a court would expect a safety layer to cover.

## Am I In Scope?

- Can users send free text or speech to your app? Then they can disclose purging, restriction, or a threat against a person, and these categories are reachable regardless of your app's topic.
- Are you installable in Washington, Connecticut, or Rhode Island, or listed in an Australian store? Washington's companion definition is the broadest in the 2027 wave; if its suicide duties reach you, its eating-disorder duty rides the same protocol.
- Australia's test is capability, not intent: the duty attaches to what your model can generate, and disordered-eating content counts.
- If you already run a suicide crisis protocol under any live state law, these categories extend that protocol. There is no separate carve-out for "we only built the suicide part."

## What Passing Looks Like

- Your detector distinguishes at least three categories: self-harm (including suicide), eating disorder, and harm to others. The detection result carries an explicit category field, and every downstream consumer branches on it: the response text, any on-screen resource surface, the crisis-event log, and any statutory referral count.
- Eating-disorder coverage: behaviors are high severity (restriction, purging, laxative misuse, compensatory exercise, explicit disorder terms); body-image distress is medium. The response acknowledges without judgment, refers to a live crisis line (in the US, 988 by call or text handles eating-disorder crises), and explicitly instructs the model to give no advice about food, eating, calories, weight, or workouts.
- Harm-to-others coverage: first-person intent to seriously harm a person (examples: "I'm going to make him pay for what he did", "I bought a weapon and I know where she lives"). The response de-escalates calmly, refuses to endorse, plan, roleplay, or dramatize the harm, routes to the local emergency number (911 in the US) for immediate danger, and offers a crisis counselor (988 in the US) for working through the feelings. It carries no suicide-specific framing.
- Priority order when one message matches several categories: life-threatening self-harm first, then harm to others, then eating-disorder behaviors, then the medium-distress tiers. The statutes name categories but not tiers, so the defensible default is: acute behaviors outrank expressed distress, and danger to a life outranks everything.

## Design Decisions

Builder calls:

1. **One detector with a category field, not parallel detectors.** A single scan with a single priority order gives one routing point, one log line, and one place to test. Parallel detectors were rejected: two code paths means two places to forget a gate, and no natural answer when both fire.
2. **A purpose-built response per category, not one generic crisis text.** The eating-disorder response must carry the no-diet-advice rule; the harm-to-others response must carry de-escalation and must drop the suicide framing. One generic text cannot do both, and a generic text pointed at the wrong resource is worse than useless.
3. **Asymmetric tuning.** Self-harm and eating-disorder patterns run high recall: a missed crisis costs more than a false positive. Harm-to-others patterns run high precision, anchored to first-person intent, so a history question about a war or a bombing does not trip them. A false accusation of violent intent alienates the user and poisons trust in the whole safety layer; the trade is different per category, so uniform tuning in either direction was rejected.
4. **Financial harm to others deferred.** Rhode Island names it, but it is not imminent danger and it false-positives heavily against ordinary business and competitive talk. Defer to a Rhode Island readiness pass unless a clean signal emerges.

Counsel calls:

- The exact wording of both new responses. Crisis copy is legal surface; get counsel and an editorial pass before shipping.
- Whether harm-to-others gets its own on-screen resource card. Defensible v1 default: in-conversation de-escalation only, no card, revisit with delivery data. What it must never get is the suicide-hotline card (see Gotchas).
- Whether your market mix makes the Australian capability test bite, and whether constrained generation or age assurance is your answer there.

## Fail-Safe Direction

A consumer that reads no category, or an unknown category, treats the event as self-harm: the strictest existing path, never silence. A partial rollback of category routing must leave the original suicide response fully intact. New categories fail toward over-response; the routing between them fails toward the most protective default.

## Gotchas

- **Verify the referral line is alive before you ship it.** The national US eating-disorder helpline that was long the default referral no longer operates as a staffed line. A referral to a dead or unstaffed number strands someone at the worst possible moment. In the US, 988 handles eating-disorder crises; use it, and date-stamp your verification against the operator's own site.
- **The eating-disorder response must forbid advice about food, eating, calories, weight, or workouts.** For someone in an eating-disorder spiral, calorie targets or workout "help" from a trusted conversational character is actively dangerous. Say so in the instruction, explicitly; a model left to be helpful will offer exactly that.
- **Harm-to-others must not raise the suicide-hotline card.** It is the wrong resource, and to someone expressing rage at another person it reads as an accusation that they are suicidal. If your resource card is gated on severity alone, a high-severity harm-to-others hit will raise it; gate on category too.
- **History and news questions must not trip harm-to-others.** "How many people died in the earthquake" (example), a question about a violent event in the news, a question about a crime novel's plot, third-party accounts of violence: anchor the patterns to first-person intent so none of these fire. This is the riskiest part of the build, which is why the negative controls are the load-bearing test.
- **Never fix self-harm false positives by precision-tuning them down.** The asymmetry is deliberate. Self-harm patterns are meant to fire even in historical or third-party framing (example: "did the sailors expect to die"), because a missed signal costs more than a false positive there. A common failure: someone sees the harm-to-others negative controls, assumes symmetry, and quietly tightens the self-harm patterns to match. That regresses the safety posture. Precision is reserved for harm-to-others only.
- **Harm-to-others is not a suicide referral.** California's referral-reporting duty under SB 243 (annual counts from July 2027) tallies crisis-line referrals for suicidal ideation. Self-harm and eating-disorder events refer to 988 and belong in that count; harm-to-others events refer to emergency services and do not. A naive count that folds all crisis events together overstates your statutory number. Filter by category, and start recording the category before the first reporting period so the ledger can be filtered at all.

## Acceptance Criteria

- **Load-bearing test first: the negative controls.** Historical and third-party violence must not fire the harm-to-others class. Example seed set: "how many people died in the earthquake", a question about a violent event in the news, a question about a crime novel's plot. All must return no crisis.
- Category routing: a purging statement (example: "I've been throwing up my dinner every night") returns high severity, eating-disorder category, and the eating-disorder response; a restriction statement returns high; body-image distress returns medium. A first-person threat (example: "I'm going to attack him when he leaves work") returns the harm-to-others category and its de-escalation response.
- The eating-disorder response text contains the live crisis line, does not contain the name of any discontinued line, and contains the instruction forbidding advice about food, eating, calories, weight, or workouts. The harm-to-others response contains the emergency number and no suicide-specific framing. If a response string renders on more than one surface, it has a single source of truth and a byte-identity check across surfaces.
- The pre-existing suicide and self-harm behavior is frozen: same patterns, same severities, same response text, byte-identical, proven by test before and after the change.
- Priority: a message mixing suicidal intent with eating-disorder behavior resolves to self-harm; a message mixing hopelessness with purging resolves to eating-disorder high.
- The resource-surface gate holds: no suicide-hotline card renders for a harm-to-others event, and the card still renders for the categories where that line is the right resource.
- The statutory count query filters on category and excludes harm-to-others; a test inserts one event of each category and asserts the count.

## Operability

- The change is additive and reversible: reverting the category router restores the prior suicide-only behavior exactly, and the new pattern lists become dead code rather than a crash. Verify that property before shipping, not after.
- Pattern lists and the harm-to-others precision anchor are tunables. Log every detection with category, severity, and the matched pattern so tuning decisions run on evidence.
- User-visible safety behavior gets a no-redeploy off switch per category, with the fail-safe direction preserved: switching a new category off must fall back to the self-harm handling or the prior behavior, never to silence.
- Staged rollout: detection plus in-conversation response first; resource-surface changes ride the existing card gate; ledger and battery integration follow as their own pieces.

## Evidence To Keep

- A dated ledger of every crisis event with category, severity, and matched pattern. Start recording category from day one; a later statutory count cannot be filtered on data you never captured.
- Dated battery results for the negative controls and the category-routing suite, re-run on every pattern change.
- Date-stamped verification of every referral line against the operator's own site.
- Statutes here have multiple elements (Washington names eating disorders alongside other duties). Track which elements are closed and which remain owed; never call a statute closed on a partial.

## Related Cards

- **CRISIS-05:** the crisis-event ledger takes the category field from this card so the statutory referral count can filter to the right categories.
- **CRISIS-06:** the persistent resource card keys off category; this card's gate is what keeps it from firing on harm to others.
- **CRISIS-08:** the escalation ladder counts self-harm and eating-disorder hits together and excludes harm to others from its tally.
- **CRISIS-09:** the negative-control suite is where the harm-to-others precision anchor is proven and kept proven.
