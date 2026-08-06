# STORE-01: Age-Rate By What The Model Can Say

**Duty:** answer both store age-rating questionnaires against everything your model is capable of producing, and keep the resulting rating consistent with every other age surface you ship.
**Applies when:** your app is on the Apple App Store or Google Play and contains a chat capability or machine-generated content. That is every chatbot app this rulebook covers.
**Statute layer last verified:** 2026-08-06. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Platform (Apple) | App Store age-rating questionnaire, rebuilt with 13+/16+/18+ tiers | Live | Mandatory since 2026-01-31 | Rate by what the app is capable of producing, including model output; declare chat and machine-generated-content capabilities | Blocked updates; removal for an inaccurate rating; the rating feeds the state store-gating laws below |
| Platform (Google) | Google Play IARC content-rating questionnaire | Live | Live | The same capability-based standard: accurate declarations of user interaction and generated content, producing per-territory ratings from one answer set | Update blocks; listing removal; account action |
| Texas (US) | App Store Accountability Act, SB 2420 | Live | Enforced since 2026-06-04; the Supreme Court declined to block it 2026-07-06, appeal continues | Developer-side duties keyed to the store age category: verify it, confirm parental consent for minors, notify on significant changes | Deceptive-trade-practices enforcement, up to $10,000 per violation, plus parent suits |
| Utah (US) | App Store Accountability Act | Enacted | 2027-05-06 | Reuses the Texas pattern: the store age category drives gating and consent duties | State enforcement on the Texas model |
| Louisiana (US) | App Store Accountability Act, HB 977 | Enacted | 2027-07-01 (reported dates conflict; confirm with counsel) | Same pattern | State enforcement on the Texas model |
| Alabama (US) | App Store Accountability Act | Enacted | 2027-01-01 | Same pattern | State enforcement on the Texas model |

The connective tissue matters more than any single row: the state acts consume the store rating and age category for their gating and parental-consent machinery. An inaccurate rating is a store violation and a statutory misgating at the same time.

## Am I In Scope?

- Is your app listed on either store? A chat capability puts you in the declared-capability questions on both questionnaires.
- Can your model produce content in any rated category at all: violence, self-harm themes, sexual content, drugs and alcohol, gambling, profanity, mature themes? The questionnaire asks about capability. Intended use, typical sessions, and your content policy carry no weight in the answer.
- Do you ship content tiers, depth unlocks, or persona classes with different content ceilings? The rating attaches to the highest ceiling any user in any configuration can reach.
- An enforcement wave against companion-adjacent AI apps in spring 2026 set the review posture: blocked updates and removals for ratings that understated what the chat could produce. If your app holds open-ended conversation, assume a reviewer reads your rating against that precedent.

## What Passing Looks Like

- Both questionnaires answered against your highest-capability content tier: the most mature content any user, in any configuration, at any unlock level, can elicit from the model.
- The auto-computed rating verified. Apple recomputes the age rating from your answers; read the output and confirm it matches your honest reading of the capability. If the computed rating surprises you, the surprise is the finding: either an answer is wrong or your capability model is.
- The declared answers recorded next to the content capabilities they describe, in your repo or compliance record, dated per release. This is what makes drift auditable: when a tier changes, the record shows which declared answer it touches.
- The three age surfaces mutually consistent: the store rating, the in-app age band logic, and the store age signals you consume must tell the same story. A 16+ rating over gated deeper themes is a consistent story. A 4+ rating over the same capability is a misdeclaration your own age-band code documents.
- Store metadata vocabulary deliberate. Describing your product with companion vocabulary in your own listing invites the companion review lens at the store and the companion statutes in the states (see MANIP-04). Whatever category language you choose, choose it once, on purpose, with the scope position in view.

## Design Decisions

Builder calls:

1. **Rate against the ceiling; treat gates as exposure controls.** An age gate in front of a mature tier manages who reaches the content. It leaves the declaration untouched, because the questionnaire asks what the app can produce. Rejected: rating against the default or typical experience. That reading fails the questionnaire's own text and is exactly what the enforcement wave punished.
2. **Keep the rating record in the repo.** Pair each declared answer with the tier, guardrail, or persona-class definition it describes, and update the pair together. Rejected: answers living only in the store console. Console-only answers rot silently while the content evolves, and nobody notices until a reviewer does.
3. **Accept an honest floor.** If your capability lands you at 13+ or 16+, take it. An accurate 16+ keeps your update pipeline open; an inaccurate 4+ is grounds for removal. Rejected: minimizing the rating for install-funnel reasons. The funnel is worthless when updates are blocked.
4. **Make rating events part of the release process.** A new content tier, a loosened guardrail, a new persona class, or a new generation capability (images, voice, video) each reopens the questionnaire. Rejected: treating the rating as a launch-time artifact. Content ships weekly; the rating has to move with it.

Counsel call:

5. **Metadata vocabulary.** If your position under the companion statutes is contested, the words in your own store description are evidence in that contest. Route category language (education, skill development, companion, wellness) through whoever owns the companion-scope position, and record the choice. This card flags the trap; MANIP-04 and OPS-06 own the vocabulary decision.

## Fail-Safe Direction

Ambiguity resolves toward the more mature rating. An over-declared rating costs some installs; an under-declared rating blocks updates, risks removal, and misgates minors under the state acts, which converts a store problem into a statutory one. When you cannot prove the model cannot produce a category, declare it.

## Gotchas

- **Gated capability still counts.** A depth unlock behind an 18+ check, a mature tier behind a birth-year gate, a persona only adults can select: all of it is capability, all of it rates. Gating changes exposure and never changes the declaration. Teams repeatedly conflate the two because both live in the same "age" mental bucket.
- **Rating events hide in ordinary releases.** A common failure: a content team loosens a guardrail or adds a persona class in a routine release, and nobody re-opens the store console because "we didn't touch the app rating." The rating drifted the moment the capability did. Wire the re-answer trigger into the release checklist, where content changes are visible, and keep it out of memory, where they are invisible.
- **Under-declaring blocks updates precisely when you need them.** The failure mode compounds: the same review that flags your rating freezes your pipeline, and your safety fix now waits behind the violation it was meant to repair. This is the sharpest operational tooth in the whole store layer.
- **The rating outlives the store.** Texas already consumes the store age category for developer-side duties, and Utah, Louisiana, and Alabama follow in 2027. A wrong rating propagates into wrong gating, wrong parental-consent triggers, and wrong significant-change notices, each with its own statutory teeth.
- **Your own age surfaces can convict you.** If your in-app age band unlocks deeper themes at 16 or 18 while the store rating says 4+, the inconsistency is self-documenting: your codebase asserts the capability your questionnaire denied. Keep the three surfaces reconciled at every rating event.
- **The questionnaires are siblings with different shapes.** Apple's rebuilt questionnaire computes a single rating with declared chat and machine-generated-content capabilities; Play's IARC form fans one answer set out to per-territory ratings. Answer both from the same capability audit so they cannot disagree about what the model can say.

## Acceptance Criteria

1. **Capability audit (load-bearing).** Enumerate the most mature content each tier, unlock, and persona class can emit, and confirm every declared questionnaire answer covers the maximum. Re-run the audit at every rating event and date the result.
2. The rating record exists in-repo: each declared answer paired with the capability definition it describes, with the date and the release it was answered for.
3. The release checklist contains the rating-event trigger: any change to content tiers, guardrails, persona classes, or generation modalities flags the release for a questionnaire re-answer before submission.
4. Three-surface consistency check: the store rating age, the in-app age band thresholds, and the store age-signal handling agree; no surface implies a lower age than another. Automate what lives in the repo; checklist the store consoles.
5. Metadata sweep: description, keywords, and promotional text checked against the decided vocabulary list each time listing copy changes.
6. Post-publish confirmation: the live listing's displayed rating matches the recorded declaration on both stores, screenshot date-stamped.

## Operability

This control lives in release process and store consoles, so there is no runtime kill switch. The operable knob is the rating itself: raising a rating is a console change that lands quickly, so know each store's correction path before you need it, and fix a discovered under-declaration before a reviewer finds it. If a guardrail regression ships and silently raises your effective capability, you have two moves, and both need rehearsal: hotfix the guardrail back down, or raise the rating to match reality while the fix ships.

## Evidence To Keep

- The rating record: every declared answer, dated, paired with the capability it describes, per release.
- Capability audit results for each rating event, with what changed since the last one.
- Date-stamped screenshots of the live rating on both listings, refreshed at each rating event.
- The metadata vocabulary decision: what was chosen, who decided, when, and the counsel input if any.
- Three-surface consistency check results per release.
- A rating-event ledger: which releases triggered a re-answer and which questionnaire answers moved. Never report this duty closed on a stale questionnaire.

## Related Cards

- **AGE-02:** the consume side of the same age category; this card feeds the signal AGE-02 reads.
- **AGE-08:** an adult-depth unlock is a rating event; the unlock ships together with its re-answered questionnaire.
- **CRISIS-03:** the output-side safety scan defines what the model can no longer say, which is what makes a lower rating honest rather than hopeful.
- **MANIP-04:** the companion-scope self-audit owns the vocabulary position your store metadata must follow.
- **DATA-07:** the same source-of-truth discipline applied to the privacy declarations on the same consoles.
- **OPS-06:** vocabulary hygiene owns the standing word list the metadata sweep checks against.
