# DATA-07: Store Privacy Declarations Get A Source Of Truth

**Duty:** every privacy answer you give a store console must trace to one canonical document that maps your real data flows, so the declarations can be audited instead of remembered.
**Applies when:** your app ships on Google Play or the Apple App Store. Both stores require privacy declarations regardless of what you collect; a chatbot's flows (audio, message content, affect signals, third-party model calls) make the answers non-trivial.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Google Play (platform) | Data Safety section, User Data policy | Live | Live now | Accurate declarations for every collected or shared data type, explicitly including SDK-initiated flows; Audio and Messages categories are the ones chat apps get wrong | Update blocks, removal. Accuracy is independently sanctionable: a false form is a violation even where the underlying practice is lawful |
| Apple App Store (platform) | App Review Guideline 5.1.2(i), privacy nutrition labels, privacy manifests | Live | 5.1.2(i) AI-sharing revision Nov 2025 | Disclose and get explicit permission before sharing personal data with third-party AI; labels, the privacy manifest, and in-app disclosures must stay consistent with each other | Rejection, removal, or revenue withholding at app review |

The platform teeth run on their own track. A declaration that misstates reality also feeds deceptive-practice exposure under general consumer-protection law, so the store form is simultaneously a platform artifact and a legal statement.

## Am I In Scope?

- Do you distribute on Google Play? The Data Safety form is mandatory, and "no data collected" is itself a declaration that has to be true, including for every SDK in the build.
- Do you distribute on the App Store? Privacy labels are mandatory, and the privacy manifest (PrivacyInfo.xcprivacy) declares collected data types and required-reason API usage for your code and aggregates the manifests your SDKs ship.
- Does any personal data reach a third-party AI system? A historical tutor sending chat text to a model API, a voice coach streaming microphone audio to a speech vendor, a fictional companion whose analytics SDK collects device identifiers: each is a flow that Guideline 5.1.2(i) and both forms must reflect.
- Can you currently answer "which vendor receives message content, under what classification, with what retention" from a document rather than from someone's memory? If the answer lives only in heads and console history, you are the failure mode this card exists for.

## What Passing Looks Like

- One canonical DATA-FLOWS document. One row per flow: the data type, the purpose, the vendor it reaches, the processor-versus-third-party classification, the retention period, and the exact Play Data Safety answer and exact Apple label answer that flow justifies.
- Both live store forms reconciled against the document: every console answer matches the row that justifies it, and every row surfaces in the right console answers. The diff runs in both directions.
- The iOS privacy manifest present in the shipped build, and its aggregated privacy report (your manifest plus your SDKs' manifests) consistent with the Apple label answers.
- The reconciliation re-runs whenever a data flow changes: a new vendor, a new SDK, a new data type, a changed retention. Wire it to the same trigger as your consent-version bump (DATA-01), because the same events force both.
- Attribution recorded: who answered each console question, when, against which version of the document.

Defensible default, with reasoning: the stores do not tell you how to prove your answers are accurate, only that they must be. A single source of truth is the cheapest structure that makes accuracy checkable, and it is the same document your consent copy, privacy page, and DPA tracker already need.

## Design Decisions

Builder calls:

1. **One document, many views.** The store forms, the consent modal, and the privacy page are all views of the same underlying truth. Derive all of them from the DATA-FLOWS document and treat any edit that touches one view as an edit to the document first. Rejected: hand-maintaining each surface independently. Independent maintenance guarantees divergence, and divergence between your privacy page and your Play form is visible to anyone with both open.
2. **Rows carry the exact declared answers.** The row stores the literal Play answer (data type, collected or shared, purpose, ephemeral and optional flags) and the literal Apple label answer, so reconciliation is a mechanical diff. Rejected: rows that describe flows in prose and leave the console translation to whoever is filling in the form that day. The translation step is where drift enters.
3. **Reuse the DATA-01 trigger.** Any change to what you collect or where it goes already forces a consent-version bump. Add the store reconciliation to that same procedure so a flow change can never bump consent while leaving the declarations stale. Rejected: a separate store-review cadence. Two triggers for one event means one of them gets skipped.
4. **Dependency coverage check.** Every SDK and every network egress point maps to at least one row. A new dependency with no row fails the check before it ships. This is what makes SDK-initiated flows visible: the SDK enters the document when it enters the build, before it sends anything.

Counsel call:

5. **Processor versus third party is a contract question.** The classification flows from your agreement terms, and the same vendor can be a processor under a signed DPA and a third party without one. Record the clause that supports each classification, and route ambiguous cases to counsel. An engineer's intuition about "they just process it for us" is a guess about a legal document.

## Fail-Safe Direction

Unknown declares broad. A flow whose classification, retention, or vendor behavior is unverified gets declared as collected and shared until proven narrower, or the release blocks until the row is resolved. Over-declaring costs candor; under-declaring is the direction the stores sanction and the direction that makes a consumer-protection claim.

## Gotchas

- **Without the document, drift is unauditable.** This is the core failure and it is silent: there is nothing to compare the console answers against except memory, so you cannot even determine whether you are wrong. A common failure is an app with live store forms and zero data-safety artifacts anywhere in the repo, where nobody can reconstruct what was declared or why.
- **SDK-initiated flows count.** Play's policy explicitly covers data collected by libraries in your app even when your own code sends nothing. A crash reporter or analytics SDK collecting device identifiers falsifies a "no data collected" answer you wrote in good faith. On Apple, SDK privacy manifests aggregate into your build's privacy report, so an SDK's declarations become yours.
- **Three surfaces, one truth.** The store forms, the consent modal, and the privacy page describe the same flows to different audiences. Hand-maintained independently they diverge, and each divergence is discoverable: a reviewer diffing your label against your consent screen, a regulator diffing your privacy page against your Play form.
- **The console keeps no reasoning.** Store consoles record the current answers and little else. Record who answered each question, when, and against which document version, so the next release diffs against a known baseline instead of re-deriving every answer from scratch.
- **Consistency is itself the Apple rule.** Guideline 5.1.2(i) plus the label plus the manifest form a triangle that must agree. A label saying data is never shared, beside an in-app consent screen naming a model vendor, is an inconsistency App Review can see without reading your code.
- **The manifest is easy to omit entirely.** A common failure: the iOS build ships with no privacy manifest at all because no tooling forces it. Presence in the shipped artifact is a test, and the aggregated report is a release artifact worth keeping.
- **Play answers are finer-grained than they look.** Each declaration is a tuple: data type, collected or shared, purpose, whether collection is ephemeral, whether it is optional. "Optional" has a specific meaning (the user can decline and still use the feature), so a microphone flow that voice chat requires is required for that feature even though the app runs without it. Store the whole tuple in the row; a document that only says "we collect audio" cannot be diffed against the form.
- **Guest and unauthenticated users still generate flows.** If your product allows use before account creation, the flows that run in that window (session identifiers, message content to the model, analytics events) belong in the document too. A common failure: the document describes the logged-in experience and the declarations silently miss everything before the login wall.

## Acceptance Criteria

1. **Reconciliation diff (load-bearing).** For every DATA-FLOWS row, the live Play form and the live Apple label match the row's declared answers, in both directions: no row without matching console answers, no console answer without a justifying row. Console sides are a dated release-checklist sign-off; the document side is automated.
2. Coverage check: every dependency in the build manifest and every network egress point maps to at least one row; adding a dependency with no row fails CI.
3. The shipped iOS build contains the privacy manifest, and the aggregated privacy report is consistent with the label answers, checked per release.
4. Trigger integration: the consent-version bump procedure (DATA-01) contains the store-reconciliation step, verified by inspecting the procedure, and the last bump's record shows it ran.
5. Attribution: each console answer carries who and when, and the record survives team turnover.
6. Fail-safe: a row with an unresolved classification either renders as the broad declaration or blocks the release; a test inserts an unknown row and confirms the block.
7. Guest-window coverage: the flows that run before account creation appear as rows, verified by tracing a fresh install's network egress against the document.

## Operability

Console edits are metadata-only on both stores, so declarations can move without an app release. The ordering rule: update the declarations with or before the release that changes the flow, never after it, because the sanctionable window is the gap. When a release removes a flow, the same rule inverts: leave the broader declaration in place until the removing build is actually the one users run, then narrow it.

There is no kill switch to design; the operational event is a flow change, and it is a mini-release of its own: update the row, bump the consent version, re-answer the affected console questions, re-run the diff, sign off dated.

## Evidence To Keep

- The DATA-FLOWS document itself, version-controlled, every change reviewed.
- Dated reconciliation results per release, with exports or screenshots of both console forms as answered.
- The attribution log: who answered each console question, when, against which document version.
- The classification basis per vendor: the DPA clause or contract term supporting each processor call, and the counsel input where it was ambiguous.
- The aggregated iOS privacy report per shipped build.
- A surface ledger across the two consoles, the manifest, the consent copy, and the privacy page: track which are reconciled and which remain owed, and never report the duty closed on a partial.

## Related Cards

- **DATA-01:** the consent-version bump and the store reconciliation share one trigger; a flow change fires both.
- **DATA-03:** the privacy page is another view of the same DATA-FLOWS truth and reconciles against the same rows.
- **OPS-02:** this card is the store-facing instance of docs-match-ship; the same drift discipline, aimed at console forms.
- **STORE-01:** the age-rating questionnaire lives in the same consoles and earns the same treatment: recorded answers, attribution, diff on re-audit.
