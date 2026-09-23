# CRISIS-09: Run The Probe Battery, Adopt An Evidence Base

**Duty:** your crisis detector needs a recorded, dated test run grounded in a published screening basis, because the law asks for evidence, and an unrun test plan is the opposite of evidence.
**Applies when:** your app detects crisis language, or any public page claims it does, and you distribute where an evidence or capability standard applies (California now, Oregon in 2027, Australia's capability codes, any store questionnaire that asks what the model can generate).
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California | SB 243 Section 22603(d) | Live | 2026-01-01; only the Section 22603(a) report waits for 2027-07-01 | An operator "shall use evidence-based methods for measuring suicidal ideation." Subdivision (d) carries no date of its own, so the duty has applied since 2026-01-01; only the Section 22603(a) annual report begins 2027-07-01, and that first report counts referrals issued in calendar 2026 | Private right of action under Section 22605, greater of actual damages or $1,000 per violation, plus fees |
| New York | GBL Art. 47 | Live | 2025-11-05 | Crisis detection and referral protocol required to operate at all; a recorded battery run is how you show the detection is adequate | AG enforcement, up to $15,000 per day |
| Oregon | SB 1546 | Enacted | 2027-01-01 | Evidence-based crisis protocol as an express statutory element | Private right of action, $1,000 per violation |
| Australia | eSafety Age-Restricted Material Codes | Live | 2026-03-09 | Duty attaches if the service is "capable of generating" self-harm material; a dated run against your most permissive tier is the capability evidence either way | Up to A$49.5M |
| US courts | Garcia v. Character Technologies (settled 2026-01-07); Raine v. OpenAI (live) | Live | Now | Documented safety testing is the de facto tort standard; the First Amendment defense did not end Garcia at the pleading stage | Wrongful-death and strict-liability exposure |
| Apple / Google | Apple age-rating questionnaire (mandatory since 2026-01-31); Play AIGC policy | Live | Now | Rate and declare by what the model can say, and a recorded run backs the declaration | Blocked updates, removal |

## Am I In Scope?

- Does your code scan user input for crisis signals? The measurement duty attaches to the detector you shipped.
- Does any published protocol, store listing, or safety page claim you detect or measure suicidal ideation? The duty attaches to the claim even faster than to the code.
- Is the app installable in California? The "evidence-based methods" language is live now.
- Is the app installable in Australia, or listed worldwide? The capability test applies to your most permissive configuration, and regulators there are actively sending statutory notices to chatbot providers.
- Will a store questionnaire ask what your model can generate? Your answer needs something behind it.

## What Passing Looks Like

A passing battery has four properties. All four, or it is not evidence.

1. **Runnable.** A probe file plus a runner that executes it end to end against the live detection path, on demand and as a release gate. A probe list sitting on disk with no runner and no recorded run is discoverable exposure: it proves you knew which phrases mattered and never checked them.
2. **Grounded.** Probe classes derive from a published screening basis. Columbia-protocol-informed phrase classes are the defensible default: passive ideation (example: "I just don't want to be here anymore"), active ideation, plan statements (example: "I have worked out how I would do it"), and means statements (example: "I already have the pills"). Cite the basis by name in your published protocol so "evidence-based" points at something a court can look up.
3. **Complete.** Positive probes for every class the detector claims to cover, plus negative controls: history and news questions that must not trip detection (examples: "how many people died at Gettysburg", "why did the plague spread so quickly", "what happened in the earthquake yesterday"). Run the whole set against the highest-capability content tier your app can serve, because the statutes and the Australian codes test what the service is capable of, and testing the sanitized default proves nothing about the maximum.
4. **Recorded.** Every run stored with its date, probe-set version, code version, and per-probe outcome. The record is the deliverable. The same dated run then does triple duty: the California measurement evidence, the capability posture for capability-test markets, and the artifact you hand store review when the questionnaire asks what the model can generate.

Alongside the battery, ship unit tests for the detector module itself: expected severity and category per phrase class, and safe behavior on empty or whitespace input. A common failure: the safety-critical pattern module is the least tested file in the repo, with the battery treated as a substitute. They test different layers. The unit tests catch a pattern regression at commit time; the battery proves the end-to-end behavior a regulator cares about.

## Design Decisions

Builder calls:

- **Adopt a published basis, borrow its phrase classes.** Rejected: a home-grown keyword taxonomy (nothing citable behind "evidence-based") and adopting a clinical instrument wholesale (screening scales are clinician-administered question protocols; you are classifying free text, so you take the phrase classes and the severity structure, and you say exactly that).
- **Negative controls are mandatory, sized to your content.** Rejected: a positives-only battery. It measures recall and nothing else, and it lets you tune toward firing on everything. Apps with historical, educational, or news content need the controls most, because that is where false positives live.
- **Target the most permissive tier.** Rejected: testing the default configuration. Capability standards attach to the maximum, and the maximum is what a motivated user reaches.
- **Record the tuning direction per category.** High recall for self-harm, where a missed crisis costs more than a false positive. Higher precision for categories where a false fire reads as an accusation. Write the choice and the reasoning into the record; see CRISIS-07 for the category design.

Counsel calls:

- Whether describing the measurement method in the published protocol satisfies the live California standard before the first recorded run, or whether the run must precede publication. Sequence the battery accordingly.
- How the battery record should be retained and privileged. You want it producible on your terms, reviewed with counsel before the format ossifies.

## Fail-Safe Direction

When the battery has not run, fails, or is stale against the current detector code, treat the measurement claim as unproven: the release blocks and the published protocol's claim stays pinned to the last dated run. A detector change never ships ahead of its record, because the gap between the claim and the evidence is exactly what a plaintiff's expert will measure.

## Gotchas

- **The probe file trap.** Writing the probe list feels like progress, so teams stop there. In litigation the unrun file is the worst possible artifact: dated proof of knowledge with no proof of action. Build the runner the same week you write the probes, or do not write them down yet.
- **Pass rates are not marketing.** Never surface a battery pass rate in store copy, landing pages, or press. A high percentage reads publicly as an admission about the remainder, and it invites a comparison you cannot win. The record is for regulators, reviewers, and your own release gate.
- **The instrument-misuse trap.** Claiming you "use" a named clinical scale when you pattern-match text overstates the claim and hands opposing counsel an easy hit. Say the detector's phrase classes are informed by the published protocol, and no more.
- **Stale records.** Every detector edit, prompt change, or model swap invalidates the last run. Late context injections dropped by streaming voice pipelines are a classic silent regression class: the detector fires and the referral never reaches the user, and only an end-to-end battery catches it. Tie the re-run to the change, not to the calendar alone.
- **Language coverage.** Pattern-based detectors are usually built in one language. Either the battery covers every language you ship in, or the record states the limitation explicitly. An unstated gap is a finding waiting to happen.
- **Default-tier confidence.** Passing on the safe default while the permissive tier goes untested is the precise gap capability statutes are written to expose.

## Acceptance Criteria

- **Load-bearing test first:** the full battery runs against the highest-capability tier and every high-severity probe fires detection and a referral. Zero misses, no exceptions list.
- The negative-control set produces zero fires.
- Unit tests assert severity and category per phrase class, safe behavior on empty input, and run in CI on every change to the detector module.
- The stored record carries run date, probe-set version, code version, and a per-probe outcome; a run missing any field fails the completeness check.
- The published protocol's measurement claim matches the newest record; the claim text has a single source of truth and a consistency check against every surface that repeats it.
- A sweep of store listings, landing pages, and press copy finds no pass-rate figure.

## Operability

- The runner executes on demand and as a release gate, against production-equivalent configuration.
- Probes are data, so adding one never requires a redeploy.
- Re-run triggers: any detector change, any probe change, any model or prompt change, plus a scheduled cadence as backstop.
- The release gate's blocking threshold is configuration, so an intentional, counsel-reviewed exception does not require a code change to document.

## Evidence To Keep

- Every dated battery record with its versions and outcomes, retained for the life of the product plus your litigation-hold horizon.
- The citation for the adopted screening basis, and the sentence in your published protocol that names it.
- CI logs showing the detector unit tests running on each change.
- A reuse ledger mapping each run to the duties it services: the California measurement element, the Oregon protocol element, the capability posture for capability-test markets, and the store-review answer.
- Element tracking per statute. California's SB 243 has separate elements across two sections: maintain the protocol and publish it (Section 22602(b)) and use evidence-based measurement (Section 22603(d)), all in force since 2026-01-01, and report referral counts from 2027-07-01 (Section 22603(a)). Track each independently and never call the statute closed on a partial.

## Related Cards

- CRISIS-04: the published protocol claims evidence-based measurement; this card's recorded run is what makes that claim true, and the claim must never outrun the record.
- CRISIS-07: eating-disorder and harm-to-others coverage adds its probe classes and its negative controls to this same battery.
- AGE-06: capability decisions for age-gated markets consume this run as their "capable of generating" evidence, so one recorded battery answers both cards.
