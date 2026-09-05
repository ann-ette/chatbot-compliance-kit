# DATA-08: Minor-Privacy Statutes And Analytics Hygiene

**Duty:** once you can tell a user is 13 to 17, stop non-essential processing of their data unless they gave informed consent, and keep your analytics and marketing language from silently expanding what the law thinks your product is.
**Applies when:** teens can use your app (a worldwide store listing means they can), and you process anything beyond what the service strictly needs: engagement analytics, affect or telemetry retention, personalization. The website half applies whenever EU visitors can reach a page that loads analytics.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| New York (US) | Child Data Protection Act | Live | 2025-06-20 | No processing of 13-17s' personal data without informed consent, unless strictly necessary for the service | AG, $5,000 per violation |
| Maryland (US) | MODPA. Applicability: 35,000 consumers, or 10,000 consumers and more than 20 percent of gross revenue from selling personal data | Live | In force; a 60-day cure applies only to violations on or before 2027-04-01 | The strictest minimization standard in any United States state privacy law, at Section 14-4707(b)(1)(i). The second applicability prong catches small, high-monetization companies | AG; Section 14-4713(b) preserves other remedies |
| Maryland (US) | Kids Code | Live | DPIAs due 2026-04-01 for products offered on or before that date and still offered after 2026-07-01; products first offered after 2026-04-01 need a DPIA at launch | Best-interests duty, data protection impact assessments, and a "should have known" standard for minor status. Section 14-4810 says nothing in the subtitle requires age-gating. Under direct attack in NetChoice v. Brown (D. Md.): motion to dismiss denied 2025-11-24, a dormant Commerce Clause claim allowed 2026-07-07, and Count V challenges the DPIA mandate on First Amendment grounds. Nothing is enjoined | AG; a 90-day cure conditioned on completing the DPIA and adopting Division-approved measures; no private right of action |
| Connecticut (US) | SB 1295 (PA 25-113) CTDPA amendments | Live | 2026-07-01 | Minor-profiling impact assessments from 2026-08-01; sits beside the design-feature duties covered in MANIP-01 and AGE-04 | AG exclusive enforcement under CUTPA, up to $5,000 per violation |
| Washington (US) | My Health My Data Act | Live | In force | Consumer health data expressly reaches "past, present, or future physical or mental health status" and data "derived or extrapolated from nonhealth information (such as proxy, derivative, inferred, or emergent data by any means, including algorithms or machine learning)". A conversational product that infers mental-health state from chat content is squarely in scope. **Confidence: medium-high**; the enforcement section was not read | Consumer Protection Act |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Article 16 | Live | 2026-07-15 | No provision of interaction data to third parties without a legal basis or explicit consent; users get copy and delete options over chat history; separate consent before interaction data that constitutes sensitive personal information is used for model training | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |
| EU | GDPR plus ePrivacy Directive Article 5(3) | Live | Long-standing | Consent before analytics cookies or equivalent identifiers are set for EU visitors | DPA fines; GDPR ceiling EUR 20M or 4% worldwide turnover |

## Am I In Scope?

- Can 13 to 17 year olds use your product? If your store rating admits teens, or your marketing addresses students, classrooms, or skill-building for young people, assume yes.
- Do you process anything a teen's session does not strictly require? Engagement analytics, retained affect or telemetry signals, cross-session personalization for engagement, and marketing attribution all count. Serving the conversation itself is the strict-necessity core; measuring it is usually outside that core.
- Several of these statutes gate on numeric thresholds or audience prongs: MODPA has a Maryland consumer count threshold, and the New York act has a "primarily directed to minors" prong. You cannot answer scope questions from vibes. Pull real per-state user counts from your database before the counsel conversation (this is OPS-01 question five), and refresh them; a threshold you were under last quarter is a fact with a date on it.
- The Maryland "should have known" standard means you do not get to wait for certainty. Teen-facing marketing plus a teen-skewing user base can constitute knowledge on their own.
- Website analytics: does any page you serve load an analytics script before the visitor consents? If EU visitors can reach it, that is in scope regardless of what the app does.

## What Passing Looks Like

- **App side.** Once an age band exists (AGE-01 collects it, AGE-02 corroborates it), non-essential processing for users in the 13-17 band is off by default and turns on only with informed consent:
  - engagement analytics events are not emitted for the unconsented teen,
  - affect, sentiment, or telemetry signals are not retained beyond the live session,
  - personalization is limited to what the service strictly needs to function, and anything tuned for engagement waits for consent.
- The consent that unlocks these is informed and specific: it names the processing, in plain words, on its own surface (DATA-01 owns the surface pattern). A pre-checked box or a bundled one-tap "agree to everything" modal is a common failure and does not meet the standard.
- **Counts side.** A dated, repeatable query produces per-state user counts, and the counsel memo on thresholds and audience prongs cites those numbers, whatever they turn out to be.
- **Marketing side.** If your compliance posture depends on your product being education, coaching, or entertainment rather than a health or wellness product, a marketing-claims lint enforces that: no wellbeing, anxiety, therapy, mental-health, or healing language in store keywords, store copy, marketing pages, and, if your product ships personas, persona descriptions. The lint runs as a release-checklist step and blocks on a hit.
- **Website side.** For EU visitors, analytics load only after consent. For a low-traffic marketing site, removing analytics entirely is usually cheaper and cleaner than building and maintaining a compliant consent banner; either path passes, and the decision gets written down.

Defensible defaults, with reasoning: the statutes do not enumerate which processing is "strictly necessary," so partition your purposes yourself and be conservative: anything you could switch off tonight without breaking a teen's session is non-essential. That partition, written down, is also the honest input to the impact assessments below.

## Design Decisions

Builder calls:

1. **Partition processing purposes into essential and non-essential, in code.** Every analytics emit, retention write, and personalization read checks one gate: is this purpose essential, and if it is non-essential, does this user's band-plus-consent state allow it. Rejected: scattering per-feature age checks through the codebase. Scattered checks drift, and a new feature added without one fails silently in the unlawful direction.
2. **Default-off for the teen band, consent turns it on.** Rejected: default-on with an opt-out. The New York act is a consent-or-necessity statute; opt-out does not satisfy it.
3. **Remove site analytics rather than gate them, when traffic is low.** A consent banner is a small product of its own: geo-detection, consent storage, script sequencing, and a regression surface. If the analytics were not driving decisions, deleting one script tag ends the exposure. Rejected: keeping ungated analytics while a banner is "on the roadmap," which is the worst of both.
4. **Make the marketing lint a wordlist in the repo, run at release.** Store keywords, store descriptions, marketing-page copy, and, if your product ships personas, persona descriptions all pass through it. Rejected: relying on whoever writes copy to remember the boundary. Scope drift by marketing is a real mechanism: an architecture that is lawful as an education product can become presumptively unlawful as a wellness product with zero code change, because mental-health chatbot statutes attach on how the product is held out. OPS-06 owns the standing wordlist; this card is one of its consumers.

Counsel calls:

5. **The thresholds and prongs.** Whether MODPA's consumer count reaches you, whether your product is "primarily directed to minors" under the New York act, and what the Maryland "should have known" standard means on your specific marketing facts are lawyer questions. Your job is arriving with real numbers and an honest description of who the product addresses.
6. **What lands in the impact assessments.** The Maryland DPIA duty and the Connecticut minor-profiling assessment need a scoping conversation: which processing activities, which risks, what mitigations count.

## Fail-Safe Direction

Unknown resolves to protected: a user with no age band, a malformed band value, or a missing consent record is treated as an unconsented 13-17 user, and non-essential processing stays off. The failure cost is asymmetric, lost analytics against unlawful processing of a minor's data.

## Gotchas

- **Ad-free and SDK-clean is a strong position, and it decays.** No ad SDKs means the sale and targeted-advertising prongs of these statutes mostly do not reach you. That fact is only true until someone adds a crash reporter, an attribution SDK, or an analytics upgrade that phones home. Verify the SDK manifest at every release; the claim is a regression surface, and a compliance posture built on it fails silently the day a dependency changes.
- **The impact assessments are riders, and forgetting them leaves a statute half-closed.** The MODPA DPIA duty and the Connecticut minor-profiling assessment are documentation work that rides the DPIA you already wrote for DATA-06: same pipeline map, same risk framing, extended with the minor-specific analysis. A common failure is closing the GDPR DPIA and reporting the whole assessment family done while the state-specific addenda were never written.
- **Marketing can reclassify your architecture.** The mental-health statute family attaches on representations. One store keyword ("anxiety relief"), one persona bio ("a calming companion for hard days"), one landing-page headline about healing, and a product whose data flows were lawful yesterday is presumptively a health product today, with the same code. The people most likely to cause this are the ones optimizing store search terms, which is why the lint runs as a release gate.
- **"Should have known" defeats deliberate blindness.** Skipping the age gate does not keep you out of the Maryland standard; teen-directed marketing plus teen-skewing signals can establish constructive knowledge with no age data at all. The age band (AGE-01) helps you comply; its absence does not protect you.
- **The consent that unlocks processing is per purpose, per user, revocable.** Revocation has to actually stop the emits and start the retention clock on already-collected signals, which is a DATA-02 propagation problem, and a consent flag nobody downstream reads is a common failure.

## Acceptance Criteria

1. **Unconsented-teen gate (load-bearing).** With a test user in the 13-17 band and no consent record: zero analytics events leave the client or server, no affect or telemetry rows persist after session end, and personalization reads return the strict-necessity baseline. Run the same assertions for a user with a missing band and a user with a malformed band; results must be identical.
2. Consent flip: granting informed consent enables the gated processing; revoking it stops new emits within one session and triggers the retention path for stored signals.
3. Marketing lint: seed a banned term into store-keyword fixtures and marketing copy, and, if your product ships personas, one persona description; the release check fails on each. The clean run passes.
4. SDK manifest check: a dependency diff at release lists any new SDK with network egress, and the release notes record the review of each.
5. Website: an EU-geolocated fresh visit sets no analytics cookie or identifier before consent. If you chose removal, the check is simpler: no analytics script loads at all, on any page.
6. Per-state counts: the count query runs, its output is dated, and the numbers land in the evidence folder each quarter.
7. Impact-assessment presence: the DPIA (DATA-06) carries the Maryland addendum and the Connecticut minor-profiling section, each dated after the processing they describe.

## Operability

The purpose gate needs a no-redeploy switch that forces the protected posture globally: one flag that treats every user as an unconsented minor, for the day a consent-storage bug or a band-corruption incident makes individual state untrustworthy. The wordlist for the marketing lint is a data file, editable without a release, with changes reviewed the same way legal copy is. The per-state count query is a saved, versioned query so each quarter's run is comparable to the last. Site analytics removal is a one-line change either direction, so if you later add consent-gated analytics, stage it behind the consent banner from the first deploy rather than shipping the script first and the banner later.

## Evidence To Keep

- The purpose partition: the written list of essential and non-essential processing, versioned, with the reasoning.
- Dated per-state user counts, each quarter, plus the query that produced them.
- The counsel memo on thresholds and audience prongs, with the counts it relied on.
- Consent records for gated processing: who, what purpose, when, and revocations (DATA-01 owns the record format).
- Lint results per release, including the clean runs, and the wordlist version each ran against.
- The SDK manifest diff per release, with the review note for anything new.
- The DPIA addenda (Maryland, Connecticut minor profiling), dated.
- The website analytics decision, removal or consent-gating, written down with the date and the reasoning.
- A per-statute ledger: these laws have multiple elements each; track which elements are closed and which remain owed, and never call a statute closed on a partial.

## Related Cards

- **AGE-01 / AGE-02:** the age band this card's gate reads comes from the neutral age gate and the store age signals; without a band, the fail-safe posture applies to everyone.
- **DATA-06:** the impact-assessment duties here are addenda riding the DPIA that card builds.
- **DATA-01:** the informed-consent surface and record format for the processing this card gates.
- **DATA-02:** consent revocation ends in that card's deletion-propagation machinery.
- **OPS-01:** the thresholds and audience prongs are question five of the single counsel engagement; bring the per-state counts.
- **OPS-06:** the marketing-claims wordlist lives in the standing vocabulary-hygiene guardrails; this card is one of its release-gate consumers.
