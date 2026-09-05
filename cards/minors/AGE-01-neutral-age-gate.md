# AGE-01: The Neutral Age Gate

**Duty:** ask every user their age, neutrally, before the first session collects anything, and persist the answer as an age band every other minor-protection duty can key off.
**Applies when:** your app collects personal information (voice counts) and is not verifiably adults-only. If any knowledge-gated duty in this rulebook applies to you, this card is its landing point: none of them can fire until an age answer exists in your stack.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| United States | COPPA amended rule, 16 CFR Part 312 | Live | 2026-04-22 (full compliance; three excepted Safe Harbor provisions bound from 2025-06-23) | Voiceprints are personal information (new in the 2025 amendments, as a biometric identifier); audio files containing a child's image or voice have been personal information since 2013. A mixed-audience service needs a neutral age determination before collecting personal information; separate verifiable parental consent for third-party disclosures. The FTC's 2026-02-25 policy statement says it will not bring a COPPA action against general-audience or mixed-audience operators collecting data solely to determine age, subject to conditions, which resolves the circularity where the age gate is itself a collection event | FTC, $53,088 per violation; an actively enforced lane (Cognosphere $20M, Disney $10M) |
| Texas | SB 2420 (App Store Accountability Act) | Live | Enforceable since 2026-05-28 under a Fifth Circuit stay; the Supreme Court declined to vacate it 2026-07-06; the merits appeal continues | Developer-side duties keyed to age: verify the store age category, confirm parental consent for minors, notify on significant changes, delete age data after use | DTPA, up to $10,000 per violation, plus parent suits |
| Brazil | Digital ECA (Lei 15.211), Articles 9 and 24; ANPD designated by Decreto 12.880/2026 | Live | 2026-03-17, a hard date written into the statute | Effective age verification; parent-account linkage for users up to 16. The bar on self-declaration is narrower than a blanket rule: Article 9 bars it for content "impróprio, inadequado ou proibido para menores de 18 anos", meaning pornographic or otherwise legally prohibited material, so it is an 18-plus duty | ANPD, up to 10% of the economic group's Brazilian revenue, capped at R$50,000,000 per infraction; a legal representative in Brazil is required (Article 40) |
| Italy | AI Law 132/2025 Art. 4(4) | Live | 2025-10-10 | Parental consent for under-14 access to AI | Garante and AgID; ACN conducts market surveillance (secondary tracker, medium confidence) |
| European Union | GDPR Art. 8 | Live | Baseline | Parental consent below the member-state digital-consent age, which runs as high as 16 | Article 83(4) lower tier: up to EUR 10M or 2% of worldwide turnover |
| Quebec | Law 25, CQLR c. P-39.1 | Live | In force | Personal information of a minor under 14 may not be collected without parental consent unless clearly for the minor's benefit; Section 12.1 requires notice and an opportunity to submit observations for any decision based exclusively on automated processing | Administrative penalties to $10,000,000 or 2% of worldwide turnover; 4% penally |

Runway: California AB 1043 makes it a developer duty to request the OS-level age-bracket signal at download and at launch, from 2027-01-01, with existing devices to comply before 2027-07-01. The signal does not arrive on its own; a build that waits for a push gets nothing. Brackets are under 13, 13 to under 16, 16 to under 18, and 18 and over; enforcement is attorney-general only, at $2,500 per affected child negligent and $7,500 intentional, with no private right of action. Utah (2027-05-06), Louisiana (2027-07-01, settled by Act 185) and Alabama (2027-01-01) app-store accountability acts reuse the Texas build. Store the band once and the wave becomes integration work.

## Am I In Scope?

- Do you collect anything the amended COPPA rule counts as personal information: voice audio, voiceprints, persistent identifiers, device IDs? A voice chatbot collects it within seconds of session start.
- Could a child plausibly use your service? Mixed-audience classification turns on the codified factors (subject matter, visuals, marketing channels, store category), and the analysis looks at the service as shipped. A "not for children" line in your terms does not settle it.
- Does any duty you owe elsewhere in this rulebook activate on knowing a user is a minor: break reminders, content restriction, engagement-design bans, consent rules? Each of those needs this gate to exist before it can run.
- Do you have a guest or anonymous flow? It is in scope. The anonymous flow is exactly where unsupervised minors land: no account, no parental oversight, no billing trail.
- Are you in EU storefronts (GDPR Art. 8), Italy (under-14 parental consent), or Brazil (ECA)? A worldwide-by-default store listing means yes until you decide otherwise.

## What Passing Looks Like

1. A neutral birth-year picker runs before the first session, on every flow, including guest. Neutral means the screen gives no hint which answer passes: no "you must be 13 or older" text, no pre-selected adult year, no visible consequence until the answer is committed. FTC guidance treats a steering gate as no gate, because a steered answer carries no signal.
2. The gate precedes collection, not some later feature. For a voice app, the microphone is collection; the gate comes before the mic permission ask.
3. The answer persists as an age band, not a birth date: under-13, 13-15, 16-17, 18+. These brackets match the platform age-signal brackets, so a store signal (AGE-02) merges without translation. A band is also less data than a birth date, which is minimization working in your favor.
4. Under-13 never silently continues. It blocks, or it routes to a verifiable parental-consent flow (AGE-04). Which one is a counsel call; the router is yours to build either way.
5. One conservative EU consent threshold of 16. Member-state digital-consent ages range from 13 to 16; a single threshold at the top of the range beats a per-country table you will forget to maintain, and it feeds the consent flow directly (a 15-year-old EU user sees the parental path, not the adult consent modal).
6. More-restrictive-wins on conflict. When the entered birth year disagrees with any other age signal (a store-declared range, a platform signal), classify under the more restrictive band. The app-store accountability acts assume this rule; Louisiana's makes it explicit.

## Design Decisions

Builder calls:

- **Birth-year picker over a yes/no age checkbox.** A checkbox telegraphs the passing answer, yields no band, and is explicitly non-compliant in Brazil. A birth year is one tap more and produces everything downstream duties need.
- **Band storage over birth date.** Rejected: full date of birth (more data than any duty requires, and a retention liability). Rejected: a single minor boolean (cannot distinguish under-13 from 13-15 from 16-17, and the statutes cut those lines differently).
- **Every flow gated, including guest.** Rejected: gating only registered accounts. The unauthenticated path is the highest-risk population and the least-documented one; leaving it open makes your least-identified users your least-protected.
- **Server-side persistence keyed to the account or the device identity.** Client-only storage resets on reinstall, which turns the gate into a suggestion.
- **Ask once, persist, and let signals refine.** Re-asking every session invites answer-shopping and teaches users the gate is decorative. Corrections come from platform signals (AGE-02) under more-restrictive-wins, not from re-prompting.

Counsel calls:

- **Mixed-audience vs general-audience classification** under the codified COPPA factors. Marketing channels and store category are decisive inputs. The answer decides whether your under-13 lane is a block or a full verifiable-parental-consent build.
- **Italy and Brazil posture:** build parental consent with parent-account linkage on top of this gate, or geo-block those markets and record the decision (OPS-04). Do not attempt a checkbox parental gate for Brazil; it is explicitly non-compliant there.

## Fail-Safe Direction

A missing, malformed, or unanswered age resolves to the most restrictive treatment the app can function under: treat the user as below the relevant threshold, or hold the session until the gate is answered. Unknown age never defaults to adult.

## Gotchas

- **Guests get full rights, not just the gate.** Deletion and export must work for a guest identity too (DATA-06); a device-bound credential can be the proof mechanism. Building the gate for guests while leaving their data rights account-only recreates the same two-tier failure one layer down.
- **Self-declaration is a floor, not the universal answer.** Brazil bans it outright, and age-assurance regimes elsewhere expect more where restricted material is involved. Treat the birth-year gate as the general-market baseline; stricter markets keep their own stronger gate or a recorded geo-block.
- **The steering trap survives the first screen.** An error message after a failing answer ("you must be 13+") teaches the retry. Persist an under-threshold answer against immediate retries on the same device, and keep the failure copy as neutral as the gate copy.
- **"We store no audio" does not exempt you.** The amended rule reaches voiceprints and recordings that pass through your processors. Collection is collection even when a vendor holds the bytes.
- **A common failure: minor duties in policy, no age concept in the schema.** The privacy policy promises minor protections while nothing in the data model can represent a minor, so every knowledge-gated duty silently never fires. This card exists to close that gap.
- **Your marketing can manufacture knowledge.** If your own materials say children may be in the audience, statutes with willful-disregard or should-have-known standards read that against you. Keep the classification memo, the marketing, and the gate telling one story.
- **Parental-consent markets need a decision, not a backlog item.** Italy (under-14) and Brazil (under-16, with parent linkage) either get the parental build or a dated geo-block decision. Worldwide-by-default listings mean you are in both markets right now.
- **The gate needs a home before the consent modal.** Where a consent screen is the lawful basis for your data pipeline, an ungated flow shows the same consent screen to a child and an adult, and the child's tap is not valid consent in the EU. Sequence: gate, then band-appropriate consent flow.

## Acceptance Criteria

The load-bearing test first: a fresh install on the guest flow, no account, reaches the age gate before any personal information is collected, including the microphone permission ask. Then:

- Neutrality review: the gate screen and its failure path contain no text, layout cue, or default selection that reveals the passing threshold. Screenshot the review into evidence.
- Band mapping is correct at all three boundaries: 12/13, 15/16, 17/18.
- An under-13 answer never starts a session; the block or parental-consent route fires.
- An EU user entering an age of 15 lands below the 16 consent threshold and sees the parental path.
- Retry after an under-threshold answer on the same device: the prior band persists.
- A missing or malformed stored band resolves restrictive, never to adult.
- Conflicting signals (entered 18+, store signal reports minor): the more restrictive band wins (with AGE-02 in place).
- Guest deletion and guest export both succeed with only the guest's device credential (DATA-06).
- Reinstall does not trivially reset the band where a durable device signal exists; where it does reset, the gate re-fires before any collection.

## Operability

- The under-13 outcome (block vs parental-consent route) is config, so the counsel decision lands without a redeploy.
- The EU threshold is config: 16 today, a member-state table later if counsel wants the precision.
- Staged rollout: ship the band column nullable with no backfill. Null reads as unanswered, which forces the gate on the user's next session. That is the fail-safe direction doing the migration for you.
- Market posture (Italy, Brazil, others) lives in the market-decision record (OPS-04), one row per market, dated, with an owner, so the geo decision stays documented and reversible.

## Evidence To Keep

- A dated screenshot set of the gate on every flow (registered, guest, re-auth), proving neutrality as shipped, refreshed when the screen changes.
- The classification memo (mixed vs general audience) and the counsel decision on the under-13 lane.
- Per-market decision records for the parental-consent jurisdictions: build or geo-block, dated.
- Band-boundary test results, dated per release that touches the gate.
- Where a store act requires it (Texas does), logs proving age data collected for verification is deleted after use. Track the statute's elements separately: the gate, the store-category verification, the consent confirmation, and the deletion duty are distinct items; never call the statute closed on a partial.

## Related Cards

- AGE-02: platform age signals (Apple Declared Age Range, Google Play Age Signals) merge with this gate's band under more-restrictive-wins.
- AGE-04: the under-13 route lands in the parental-consent build; Italy and Brazil parent linkage extend the same flow.
- DATA-06: guest deletion and export ride the same device-bound identity this gate persists against.
- OPS-04: the market-decision record that holds the geo-block-vs-build choice for each parental-consent jurisdiction.
