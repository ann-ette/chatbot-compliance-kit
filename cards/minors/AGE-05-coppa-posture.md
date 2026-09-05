# AGE-05: The COPPA Posture

**Duty:** decide, in writing, whether children's privacy law reaches your app, and build the age screen, consent path, retention limits, and security program that decision requires.
**Applies when:** your app is available to US users and collects any personal information, which under the amended rule now includes audio recordings of a user's voice and voiceprints derived from them. A microphone feature alone puts you in this card.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| United States (federal) | COPPA Rule, 16 CFR Part 312, as amended | Live | 2026-04-22 (full-compliance date; three excepted Safe Harbor provisions bound from 2025-06-23) | Voiceprints are personal information as a biometric identifier (new in the 2025 amendments); audio files containing a child's image or voice have been personal information since the 2013 amendments. Mixed-audience services need a neutral age determination before collecting personal information, and the FTC's 2026-02-25 policy statement says it will not bring a COPPA action against general-audience or mixed-audience operators collecting data solely to determine age, subject to conditions. Verifiable parental consent for third-party disclosures must be obtained separately from the baseline consent, using one of the nine codified methods at 16 CFR 312.5(b)(2); two of them (email plus, and the newly created text plus) are unavailable to any operator disclosing to a model provider or voice vendor. A written children's data security program is required. | FTC civil penalties of $53,088 per violation (no 2026 inflation adjustment), and this lane is actively enforced: 2025 brought eight-figure settlements against consumer apps, including a $20 million order against Cognosphere and a $10 million order against Disney |

## Am I In Scope?

- Do you collect personal information at all? Under the amended rule, a recording of the user's voice is personal information by itself, before any name or email enters the picture. If your app opens a microphone, answer yes.
- Is your service directed to children, mixed-audience, or general-audience? The rule codifies the factors: subject matter, visual style and animated characters, music, the age of any models or personas, your marketing channels, and your own statements about who the product is for. A historical tutor with animated character art marketed toward educators leans mixed-audience. A branded support agent behind a corporate login generally reads general-audience. Argue your position from the factors; the label only holds if the analysis backs it.
- Mixed-audience is the middle category: the factors say children are part of your audience without being the primary one. The concession it buys is the age screen. You may screen users neutrally and apply children's protections only to those who screen under 13, instead of treating every user as a child.
- Even a defensible general-audience classification carries a residual duty: once you gain actual knowledge that a specific user is under 13, the rule attaches to that user. Any age question you ask creates that knowledge, so plan for the under-13 answer before you ask.

## What Passing Looks Like

- **A classification memo.** A written analysis arguing mixed-audience or general-audience on the codified factors, quoting your own marketing copy, page markup, store-listing category, and visual design as exhibits. Dated, stored in the compliance library, refreshed when marketing changes. This memo is the root of the whole posture: every other element sizes itself by the classification.
- **The neutral age screen (AGE-01), placed before collection begins.** Because audio is personal information the moment it is captured, the screen must complete before the OS microphone permission prompt fires and before any other personal information is collected, including in guest flows. Neutral means a plain birth-year entry with no steering: no "you must be 13 to continue" hint above the field, no default value that lands on an adult year.
- **An under-13 path that resolves before any session starts.** Either block under-13 users, or route them through a full verifiable-parental-consent flow. If you build the consent flow, the amended rule requires that consent for disclosing the child's information to third parties be obtained separately from the baseline consent; a single blanket checkbox no longer covers your model provider, voice processor, or avatar vendor.
- **Written retention limits for raw audio that cover your processors.** The exposure lives wherever the audio actually sits, and for many voice apps that is the vendor, whatever your own database holds. The policy states how long raw audio persists, at every party that holds it, and why that period is reasonably necessary.
- **A written children's data security program** in the compliance library, describing the safeguards applied to children's data, with named ownership and a review date.

Defensible defaults, with reasoning: block under-13 rather than build consent, unless children are part of the product thesis. Blocking is cheap, testable, and removes the consent machinery entirely; the consent flow is a substantial build with its own failure modes and is worth it only when you actually want child users.

## Design Decisions

Builder calls:

1. **Age screen before microphone permission, structurally.** Sequence the onboarding so the permission request cannot be reached until the age screen has resolved, and enforce it in code rather than in flow order alone: the recording feature checks for a stored age band and refuses to arm without one. Rejected: relying on screen order in the onboarding flow. Deep links, restored sessions, and future refactors all bypass screen order; a check at the feature is the one that holds.
2. **One age screen feeds everything.** The band the screen produces (see AGE-02 for storage) drives this card's under-13 routing and every other age-gated duty. Rejected: a separate COPPA-only prompt. Two age questions can disagree, and the record of the disagreement is discoverable.
3. **Audit reward mechanics against the collection they touch.** Before shipping any mechanic that grants credits, streaks, or unlocks for user actions, check what data the rewarded action collects. Detail in Gotchas; the voice-duration case is the anti-pattern this card exists to stop.
4. **Retention limits go in the vendor contract, and their configuration gets verified.** A policy that only binds your own database leaves the largest audio store ungoverned. Get the processor's retention setting in writing, configure it, and keep dated evidence of the configuration.

Counsel calls:

5. **The classification itself.** Mixed-audience versus general-audience is a legal judgment on codified factors, and it is the load-bearing decision of this card. Bring counsel the exhibits: marketing pages, structured markup, store category, character art, any education-channel activity. If you have counsel on retainer for anything (see OPS-01), this memo belongs in that engagement.
6. **Block versus consent for under-13.** The default above is block; reversing it changes your product's legal character and the size of your data obligations, and deserves the same written treatment.

## Fail-Safe Direction

Unknown resolves to no collection. No age band stored means the microphone does not arm and no personal information is collected; a missing, malformed, or unparseable age answer routes to the under-13 treatment, never to the adult path. The reasoning: the cost of wrongly blocking an adult is one annoyed user, and the cost of wrongly collecting from a child is a federal enforcement action.

## Gotchas

- **Never pay for voice data with a mechanic a child can reach.** The anti-pattern: a feature that grants more credits the longer the user's voice recording runs (for example, "keep talking to fill the bonus meter", an invented example). Duration-scaled rewards for recordings are an incentive to submit more voice data, and aimed at a child that design reads as compensating children for voice collection. Engagement economies are usually designed with adults in mind and then ship to a store listing children can reach; audit every reward against the data the rewarded action collects, and gate any voice-rewarding mechanic on a confirmed 13+ band at minimum.
- **Your own copy is classification evidence.** Structured markup that names "educators", a blog post about classroom use, an Education store category, a testimonial from a teacher: each is an exhibit in the factor analysis, and regulators read your pages. A common failure: a landing page carries schema.org markup naming an educator audience that nobody remembers shipping, and it surfaces during the classification review. Sweep your public surfaces before writing the memo, and put marketing-channel changes on the memo's refresh triggers.
- **"We store no audio ourselves" does not end the analysis.** Many voice pipelines send audio straight to a processor and keep only derived features locally. The rule's obligations follow the data: if your processor holds raw recordings, your retention policy, your consent scope, and your security program all have to cover that processor. Architecture that minimizes your own copy is genuinely useful; it shrinks the exposure without deleting the duty.
- **Derived voice features deserve their own look.** A voiceprint is personal information because it can identify a person. If your pipeline extracts vocal features, document what they are, whether they could identify anyone, and how long they live. Minimization here is cheap and reads well in the memo.
- **Asking the age question changes your obligations.** The screen converts "we did not know" into actual knowledge, user by user. That is the correct trade, and it only works if the under-13 route actually exists on the day the screen ships. Shipping the question before the routing is worse than shipping neither.

## Acceptance Criteria

1. **Collection-order test (load-bearing).** On a fresh install, instrument the network and OS permission layer: no microphone permission prompt fires and no audio byte leaves the device before the age screen resolves. Run it for every entry flow, including guest mode and deep links.
2. An under-13 birth year routes to the block screen or the consent flow; no code path from that answer reaches a live session.
3. A missing or malformed age answer receives the under-13 treatment.
4. Reward audit passes: a test enumerates reward-granting endpoints and asserts none scales a reward by voice-recording duration or count for any user without a confirmed 13+ band.
5. Neutrality check: the age screen renders with no minimum-age hint and no prefilled adult default, verified against a screenshot pinned in the repo.
6. Retention verification: the processor's configured retention period matches the written policy, evidenced by a dated export of the vendor setting, re-checked each release cycle.
7. Library check: classification memo, retention policy, and security program exist, are dated, and name an owner.

## Operability

- A config switch disables all microphone features independently of the age screen, so a discovered gap can be closed without a redeploy.
- Existing users predate the screen: on the release that ships it, gate returning users at next launch rather than grandfathering them, since the collection they are about to perform is the same as a new user's.
- The classification memo has refresh triggers, treated as operational events: new marketing channel, store-category change, education outreach, a persona or art-style shift toward child appeal. Any of these reopens the memo.
- If the consent flow exists, monitor its completion rate. A consent flow that nobody completes is evidence you are blocking in practice, which may be fine, and is worth knowing either way.

## Evidence To Keep

- The classification memo with its exhibits and every dated refresh.
- Per-release results of the collection-order test and the reward audit.
- The retention policy plus dated vendor-configuration evidence.
- The security program document with review dates and ownership.
- Consent records if the flow exists, or the dated block decision if it does not.
- An element ledger. This rule has several independent elements: the screen, the under-13 route, the separate third-party consent, the retention limits, the security program. Track each to closed, and never report the rule satisfied on a partial.

## Related Cards

- **AGE-01:** the neutral age gate this card positions before the microphone; its neutrality rules are load-bearing here.
- **AGE-02:** the stored age band that this card's routing and reward gating read from.
- **AGE-07:** parental-consent markets; a verifiable-parental-consent build here shares infrastructure with those regimes.
- **DATA-02:** deletion propagation is how audio at the processor actually dies when a parent or user asks.
- **DATA-04:** the TTL discipline that makes the retention policy true in the database rather than only on paper.
- **DATA-06:** the same know-where-the-data-actually-sits audit habit, applied there to infrastructure and here to audio processors.
- **DATA-08:** minor-privacy and analytics; children's sessions constrain what telemetry may collect.
- **OPS-01:** the single counsel engagement; the classification memo is a named deliverable of it.
