# DATA-01: Consent Surfaces Tell The Whole Truth

**Duty:** your data-sharing consent surface names every vendor that actually receives user personal data, describes every flow to each one, and produces a server-side record you can show a regulator.
**Applies when:** your app sends any user personal data (voice, transcripts, typed text, names, identifiers) to any third-party AI service, and it either distributes through Apple's App Store or serves EU users. In practice that is nearly every chatbot: hosted model inference, hosted speech, hosted media generation, and report generation are all third-party AI sharing.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Apple App Store (platform) | App Review Guideline 5.1.2(i) | Live | Nov 2025; wording unchanged as of 2026-09-03 | Disclose and obtain explicit permission before sharing personal data with third-party AI, and disclose accurately | Rejection, removal, or revenue withholding at app review |
| Google Play (platform) | User Data policy, third-party AI integrations | Live | Announced 2026-07-15 | The User Data requirements "also apply to third-party AI integrations", including limited use, disclosure and consent: Google's counterpart to Apple 5.1.2(i), so the same consent surface serves both stores | Update blocks, removal |
| EU | GDPR Article 7 | Live | 2018-05-25 | Consent must be demonstrable: you must be able to prove who consented, to what version of what disclosure, and when | Up to EUR 20M or 4% of worldwide turnover |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Article 16 | Live | 2026-07-15 | No provision of interaction data to third parties without a legal basis or explicit consent, and separate consent before interaction data that constitutes sensitive personal information is used for model training | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |

## Am I In Scope?

- Does any user-originated content or identifier leave your infrastructure for a third party? Count the model API, the speech vendor, the avatar or media renderer, the report or PDF generator, and any analytics sink that receives message content or excerpts (aggregate event counters do not trigger this).
- Do you distribute through Apple's App Store? Then Guideline 5.1.2(i) applies regardless of your legal-basis analysis: explicit permission before sharing, disclosed accurately.
- Do EU users reach your app? If consent is your lawful basis for any of these flows, Article 7 requires that consent be demonstrable. A consent you cannot produce a record of is, for enforcement purposes, a consent that did not happen.
- The duty attaches to the flows, so product shape does not matter: a study coach sending typed answers to a scoring model, a fictional companion streaming voice to a speech vendor, and a branded agent piping conversations to a summarization service are all in scope the same way.
- Guest and logged-out users are in scope too. If a guest's voice or text reaches a vendor, that guest owes the same consent flow, recorded against a device identifier since no account exists.

## What Passing Looks Like

- The consent surface names every vendor that actually receives user personal data, audited against live data flows. The launch architecture diagram is a snapshot; the audit target is what the running system sends today.
- Each vendor's description covers every flow to that vendor. Describing only the flagship flow under-discloses: if a vendor receives conversation excerpts for two different features, the description says so.
- Conditional vendors appear when their feature is active. An alternate backend that is configured and reachable in the running deployment belongs on the list for that deployment.
- Accepting writes a server-side consent record: user or device identifier, consent version, a hash of the provider list as shown, and a timestamp.
- Any change to the provider list or to a vendor description bumps the consent version, and a version bump forces re-consent before the next data-sharing session.

Defensible defaults, with reasoning: the Apple rule says accurately, and Article 7 says demonstrably, so the two load-bearing properties are completeness of the list and provability of the acceptance. Everything above serves one of those two.

## Design Decisions

Builder calls:

1. **One provider manifest, in code, as the single source.** The consent modal renders from it, the store privacy declarations derive from it, and the privacy page mirrors it (see DATA-07 for the derivation build). Rejected: hand-writing the vendor list into each surface. Three hand-written copies of one truth will drift, and each drifted copy is its own accuracy violation.
2. **Audit against egress, and trust nothing else.** The completeness check diffs the manifest against actual outbound destinations: server egress configuration, SDK inventory, and HTTP client call sites. Rejected: auditing against the architecture doc. Docs describe the system someone remembers shipping.
3. **Render conditional vendors from configuration.** A vendor gated behind a feature flag or deployment setting appears on the list exactly when that gate is open. Rejected: listing every possible vendor unconditionally. A list padded with vendors that never receive data trains users to skim and muddies the record of what was actually consented to. Also rejected: omitting the alternate backend because it is "usually off." The day it is on, the list is false.
4. **Consent record schema: identifier, version, provider-list hash, timestamp.** The hash pins what the user saw; the version makes re-consent mechanical; the timestamp and identifier make it attributable. Rejected: a client-side accepted flag. A device flag proves nothing to a regulator, disappears on reinstall, and cannot answer which version this user accepted.
5. **Bump the version on any change, including description edits.** Rejected: bumping only when a vendor is added. A description that widens ("also used to score your quiz answers") changes what the user is consenting to just as much as a new name on the list.

Counsel calls:

6. **The consent copy itself**, and the lawful-basis analysis per region: whether consent is the right Article 6 basis for each flow, or whether some flows rest on contract or legitimate interest with consent reserved for the rest. This card builds the machinery either way; which flows it must gate is a lawyer question.

## Fail-Safe Direction

When the consent state is missing, malformed, or version-mismatched, the app re-prompts before any personal data leaves for a third party. Unknown consent means no sharing: the expensive failure is data crossing the boundary without a provable consent, and a redundant prompt is cheap next to that.

## Gotchas

- **Vendor lists rot silently.** The modal ships accurate at launch, then features add processors and nobody tells the consent surface: the PDF generator added in month two, the alternate media backend someone configured for a demo, the analytics sink that started receiving message content. Each addition is invisible to the modal unless a check forces the confrontation, which is why the egress diff is the load-bearing test.
- **Client-side acceptance is not demonstrable consent.** A boolean in device storage cannot say when consent happened, what text was shown, or which provider list it covered, and it evaporates on reinstall. Under Article 7 the burden of proof sits with you.
- **Under-describing is the same accuracy failure as omitting.** A description reading "Report vendor: generates your monthly summary" (example copy) while that vendor also receives quoted conversation excerpts for a second feature fails the accuracy requirement exactly as a missing vendor would. The complete version names both flows: "Report vendor: receives your display name and quoted excerpts from your conversations to build your summary and to score your practice answers" (example copy).
- **Three surfaces, one truth.** The consent modal, the store privacy declarations, and the privacy page all describe the same flows. Maintained separately they will disagree, and a disagreement hands a reviewer or regulator the inconsistency on a plate. Share a source (DATA-07 builds it).
- **Localization multiplies the accuracy surface.** Each locale's vendor descriptions must carry the same completeness as the source strings, and a translation that softens or shortens a description reintroduces the under-disclosure the source was written to avoid. Freeze the source strings per version and route translations through the same review.
- **A version bump re-prompts your entire user base once.** That is the mechanism working as designed, so budget for it: plan the copy, expect a decline wave, and decide in advance what a decline does to the session. Deferring the bump to dodge the re-prompt leaves users consented to a list that is no longer true.

## Acceptance Criteria

1. **Egress diff (load-bearing).** An audit script or release checklist enumerates actual outbound destinations (egress config, SDK inventory, HTTP call sites) and diffs them against the provider manifest. An unlisted destination fails the check and blocks the release.
2. Re-consent fires on version bump: a user holding a consent record at version N is prompted again when the version becomes N+1, and no data-sharing session starts until they accept.
3. The consent record lands server-side: an integration test accepts consent and verifies a record exists with identifier, version, provider-list hash, and timestamp.
4. The stored hash matches a hash recomputed from the list as rendered, per version.
5. Conditional vendor rendering is tested in both configurations: optional feature active shows the vendor, inactive omits it.
6. Description completeness is reviewed per release: each vendor's description is checked against every call site that sends data to that vendor, using the same inventory the egress diff produces.
7. A fresh install with no matching server-side record re-prompts. Consent is never inferred from the absence of a record or from a device flag alone.

## Operability

The consent version is the operational lever. Keep it server-controlled so a forced global re-consent needs no client release: bump the version, and every session re-prompts. Stage a planned bump like a feature launch, with the decline path decided and monitored.

Ordering constraint for new vendors: consent surface first, egress second. The manifest entry, the updated descriptions, and the version bump ship before or with the first byte to the new vendor, never after. If an urgent integration cannot wait for the consent update, the integration waits.

Rollback: removing a vendor is safe without re-consent (the consent covered more than the system now does), but update the manifest anyway so the surfaces stay true, and bump on the next additive change as usual.

## Evidence To Keep

- The consent records table itself: it is the Article 7 artifact, so back it up and retain it on its own schedule, separate from conversational data purges.
- Dated egress-diff results per release, including clean runs.
- The provider manifest's change history, with the consent version each change shipped under.
- A dated screenshot of the consent surface for each consent version, per locale if localized.
- The conditional-vendor decision: which vendors are gated, by what configuration, and who decided.
- Track list completeness and record-keeping as separate elements; never call the duty closed on a partial.

## Related Cards

- **DATA-07:** the store privacy declarations and this consent surface derive from the same provider manifest; DATA-07 builds the source of truth this card renders from.
- **DATA-06:** the consent record is the demonstrability layer of the same GDPR posture DATA-06's EU infrastructure work (representative, DPIA) belongs to.
- **DISC-06:** AI-nature disclosure lands on the same onboarding surface as this consent; keep them one calm cluster, and keep the acts distinct, since acknowledging an AI notice consents to nothing about data.
