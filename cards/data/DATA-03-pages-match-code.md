# DATA-03: Public Pages Match The Code

**Duty:** every retention, deletion, and security claim on your public pages describes behavior your system actually performs.
**Applies when:** your app publishes any page describing how conversation data is handled: a privacy policy, a deletion page, a security page, a data FAQ. If users can read a sentence about their data, this card applies.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| US (federal) | FTC Act Section 5, deception | Live | In force (long-standing) | A public statement about data handling that your system does not perform is a deceptive practice. The BetterHelp action (final 2023-07-14, $7.8 million) set the template for sensitive-conversation services: privacy promises were tested against actual data flows, and the gap was the violation. Conversation data gets the same treatment. | FTC enforcement: consent orders, monetary relief, practice bans; order violations draw civil penalties |
| US (federal, with states) | FTC with Utah and Los Angeles County Counsel v. Hims and Hers, filed 2026-07-29 | Live | Litigation, 2026-07-29 | The live successor to BetterHelp: health information allegedly shared with advertising and social platforms against contrary promises, brought by the FTC alongside a state attorney general and a county counsel. A fresher citation for this duty than a three-year-old consent order, and a state-alongside-FTC pattern to plan for | FTC and state remedies |
| EU | GDPR Articles 5(1)(a) and 12-14, transparency | Live | 2018-05-25 | Information given to users about processing, retention, and erasure must be accurate. Inaccurate notices are their own violation and also undermine any consent that relied on them. | Up to EUR 20M or 4% worldwide turnover |
| California (US) | CCPA/CPRA notice provisions | Live | 2020, amended 2023 | Notice at collection and privacy-policy disclosures about retention and deletion must reflect actual practice. | AG and CPPA enforcement, per-violation civil penalties, heightened for minors' data |

## Am I In Scope?

- Does any page you publish state how long conversation data is kept, what deletion removes, or what security controls run? Each such sentence is a testable claim, and this duty attaches to it.
- Product shape changes nothing here: a study coach promising transcripts purge at 90 days, a fictional companion whose deletion page says the service keeps nothing identifying, a branded support agent citing an automated storage lifecycle, a historical tutor whose security page lists encryption at rest. If the sentence exists, the implementation must too.
- The surface set is wider than the privacy policy. Marketing pages, blog posts, FAQ answers, and support-macro replies that describe data handling are public claims too, and Section 5 reads them the same way. Inventory them all before the first reconciliation.
- Store data declarations are the same truth duty on the store surface; DATA-07 covers those. This card covers the pages you host.

## What Passing Looks Like

- Every public retention, deletion, and security claim maps to an implementing artifact someone on your team can point at: a scheduled job, a storage lifecycle configuration, a code path, a signed vendor term.
- The mapping is written down as a claim-to-implementation table: one row per claim, naming the page, the exact sentence, the implementing artifact, and the date the row was last verified. The table is a living artifact and travels with the code.
- Reconciliation runs page by page, claim by claim. Skimming a page and judging it roughly right is how drift survives.
- Where a claim has no implementation, one of two things ships in the same release: the implementation, or a corrected claim. A known-false public sentence never waits on a roadmap.
- Defensible default where a statute leaves ambiguity: treat the page as a contract and the system as the performance. Regulators read it that way, and the BetterHelp precedent shows the gap itself is the case.

## Design Decisions

Builder calls:

1. **Pick the fix direction per claim, and close it in one release either way.** Cheap claims get built (a TTL job is hours); expensive ones get reworded until the build lands. Rejected: publishing the aspiration while the job sits in the backlog. From the moment you know the sentence is false, continuing to publish it is the deceptive act.
2. **Keep the table in the repository.** Page copy, code, and the table diff together in one review. Rejected: a spreadsheet in a shared drive. Nobody diffs it, nobody gates a release on it, and it goes stale by the second quarter.
3. **Hash identifiers in audit writes.** If a retained audit record must reference an account, store a keyed hash of the email or account id. The page sentence about retained records holding no identifiers becomes true and stays true. Rejected: keeping the plaintext and softening the page. That forces the page to disclose plaintext identifier retention, a worse disclosure covering a worse practice, when the hash preserves the fraud-prevention purpose anyway.
4. **Claim behavior over mechanism.** "Recordings are deleted within 30 days" survives a storage migration; "purged by vendor X's scheduled cleanup rule" breaks the day you move. Name mechanisms only where a statute or auditor requires it, and verify them against live configuration when you do.
5. **Date-stamp the reconciliation.** Each row carries its last-verified date, and the full pass carries one. An undated reconciliation cannot prove diligence later.

Counsel call:

6. **Final wording of corrected claims.** Retention disclosures that name durations and purposes bind you to those specifics. Route the corrected sentences past counsel before publishing, per the standing rule that public legal copy gets legal review.

## Fail-Safe Direction

When you cannot prove a claim is implemented, the page loses the claim. Deception liability attaches to the published sentence, so the safe failure is a page that says less than the system does, followed by a reconciliation pass that restores each claim once its evidence exists.

## Gotchas

- **Drift runs in both directions, and both are liabilities.** Over-claiming is deception surface. Under-claiming means your own pages fail to evidence controls you actually built: when a regulator or plaintiff asks what you did, your published record undersells you, and an undisclosed control does poor work as notice. Reconcile both directions on every pass.
- **The deletion transaction can be what falsifies the deletion page.** A classic failure: the deletion page says retained records "include no account identifiers or message text" (example wording) while the audit log written inside the deletion transaction itself stores the user's plaintext email. The promise and the falsifying write execute milliseconds apart. Audit writes are part of the deletion story; reconcile them against the page like any other store.
- **Security pages cite mechanisms that were never configured.** A common failure: the security page says recordings are "purged by our storage provider's scheduled cleanup" (example wording) while the recordings sit with a different vendor than the page identifies and no such cleanup rule is configured anywhere. The claim fails twice, missing control and wrong vendor, and nobody notices because nobody ever queried the live configuration.
- **Purge jobs null the primary column and declare victory.** Derived copies survive: generated report files quoting the transcript verbatim, extracted topic fields, caches, search indexes, analytics events. A page saying conversation content is deleted after 90 days is false while a report file holding the quotes lives on. Enumerate derived copies per claim; DATA-04 covers the survivor-table hunt in depth.
- **Absolute sentences fail on the first log line.** "We keep nothing" and "no one can see your conversations" are the hardest claims to keep true and the easiest to disprove. Scope every claim to what you verified.
- **Pages and code ship on different pipelines.** A site edit goes live in minutes; the code rides a release train. Sequence so the strengthened claim never publishes ahead of the code that makes it true.
- **Localization multiplies the claim set.** Each translated page is its own set of public sentences, and a translator can strengthen a carefully scoped claim without meaning to. Run the table per locale, and freeze the source sentence before translation starts.

## Acceptance Criteria

1. **Table coverage (load-bearing).** Every retention, deletion, and security sentence on every public page appears as a row in the claim-to-implementation table, and every row points at an artifact that verifiably exists: the job is scheduled, the lifecycle rule is queryable, the code path has a test. A row with an empty artifact cell blocks the release.
2. Deletion end-to-end: create an account, hold a conversation, delete the account, then assert every store the page discusses. Primary rows are gone, audit rows contain no plaintext identifiers, and derived copies (reports, topic fields, caches, indexes) are gone or covered by a disclosed retention line.
3. Purge-job test on aged fixtures asserts the derived copies too. The primary-column null is the easy half.
4. Mechanism claims are verified against live configuration: for each claim naming an automated policy, a check reads the storage vendor's configuration and asserts the rule exists on the right buckets or prefixes.
5. Page-change gate: a diff to any public data page requires a matching diff to the table in the same change, enforced in review or CI.
6. Staleness gate: every row's last-verified date falls within your chosen cadence. A stale row blocks release the same as an empty one.

## Operability

- No kill switch applies: the artifact is copy plus a table. The operational event is drift, and the response is the same-release rule above.
- Cadence: a full page-by-page reconciliation on a schedule (quarterly is a defensible default), plus a triggered pass on any storage, vendor, schema, or purge-job change touching conversation data.
- Ordering on mixed fixes: ship the implementing code first or together with the page edit. A claim-weakening page edit can go out immediately on its own.
- Staged rollout has one trap here: if a data-handling change rolls out gradually, the page describes the behavior all users get. Update the page when the rollout completes, or scope the sentence honestly during the window.

## Evidence To Keep

- The claim-to-implementation table itself, versioned, with per-row verification dates.
- Dated reconciliation records: which pages, which claims, who verified, what changed, which direction each fix went.
- Purge and deletion job logs proving scheduled runs actually happen.
- Configuration exports for mechanism claims: the lifecycle rule as it existed on the verification date.
- Dated captures of each public data page at each reconciliation, so you can show what was claimed when.
- For every corrected claim, the pair: old sentence, new sentence, and the reason. Track open rows to closure; never report this duty closed while any claim lacks its artifact.

## Related Cards

- **DATA-02:** deletion propagation to processors is the largest single claim this card's table must evidence.
- **DATA-04:** TTLs and survivor tables supply the implementing jobs the retention rows point at.
- **DATA-05:** DSAR responses repeat the same claims interactively; feed them from the same table.
- **DATA-07:** store data declarations carry the same truth duty on the store surface, sourced from the same table.
- **CRISIS-04:** the published crisis protocol follows the same publish-only-what-ships rule on the safety side.
- **OPS-02:** docs-match-ship is the internal twin of this card; together they close the loop between what you say and what runs.
