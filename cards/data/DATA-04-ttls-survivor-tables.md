# DATA-04: TTLs Everywhere And The Survivor-Table Hunt

**Duty:** every table, blob prefix, cache, and log stream holding user data gets either a TTL wired to a real purge job or a written retention decision with a reason, and a recurring hunt finds the data that outlives its parent.
**Applies when:** your app persists anything derived from user sessions server-side: transcripts, telemetry, caches, diagnostics, generated reports. The duty sharpens wherever GDPR reaches you (a worldwide store listing means EU users) and wherever children's data can enter the stores.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| EU | GDPR Article 5(1)(e) storage limitation, Article 5(1)(c) data minimization | Live | 2018-05-25 | Personal data kept in identifiable form no longer than the purpose requires, and only the data the purpose needs. Indefinite retention with no documented purpose fails both principles. | Upper tier: up to EUR 20M or 4% of worldwide turnover |
| US (federal) | COPPA Rule, 16 CFR Part 312, as amended | Live (amended rule, full compliance 2026-04-22) | 2025-06-23 (full compliance 2026-04-22) | Children's personal information retained only as long as reasonably necessary for the purpose it was collected for, no indefinite retention, and a written retention policy. Voiceprints are personal information under the 2025 amendments; audio carrying a child's voice has been since 2013. | FTC enforcement, civil penalties of $53,088 per violation; an active enforcement lane |
| Georgia (US) | SB 540, O.C.G.A. Section 39-5-6(j) | Enacted | 2027-07-01 | Age-assurance data collected before a sexually-explicit-capable feature carries a 24-hour retention cap and a no-sale rule | AG civil action, up to $10,000 per knowing violation; no private right of action |
| Texas (US) | SB 2420 (App Store Accountability Act) | Live | Enforceable since 2026-05-28 | Delete the store-provided age data after use; persist only your derived band (AGE-02) | DTPA enforcement, up to $10,000 per violation |

## Am I In Scope?

- Does anything from a user session get written server-side and survive the session? Count everything: the transcript, the per-turn quality scores your coach product charts, the affect telemetry your fictional companion tunes on, the response cache your branded agent answers from, the session report your historical tutor emails home.
- Can a child's data enter any of those stores? A mixed-audience app without a working age gate should assume yes. If your product is voice-based, amended COPPA puts the audio itself in the most sensitive category.
- Even where you contest both statutes, indefinite retention of chat data is discovery ammunition in tort litigation (Garcia v. Character Technologies, Raine v. OpenAI), and a public page that promises purges your code does not perform is a deception exposure of its own (see DATA-03).

## What Passing Looks Like

- A retention inventory exists: one row per table, blob prefix, cache, and log stream. Every row carries exactly one of:
  1. a TTL plus the name of the purge job that enforces it, or
  2. a written retention decision: what is kept, why, for how long, decided by whom, on what date.
- The purge jobs actually run: scheduled, logged, and counting the rows they delete. A TTL that exists only in the inventory is a documentation claim, and DATA-03 treats unbacked claims as violations.
- Parent deletes reach children: a per-conversation delete removes the conversation row and every row keyed to it (telemetry snapshots, per-turn scores, diagnostics, generated artifacts). A per-user delete reaches every row the user's data ever touched.
- A scheduled survivor hunt (quarterly is a defensible default) re-walks the live schema and storage looking for the five recurring species:
  1. **Orphaned telemetry.** Per-turn affect or engagement snapshots keyed to a conversation, where the per-conversation delete removes only the conversation row. The snapshots survive, unreachable and undisclosed.
  2. **Unreachable diagnostics.** Tables whose insert path never populates a user id, so every per-user delete matches zero rows, silently. The payloads often smuggle identity anyway: a device label like "Jordan's headphones" (invented example) or a full user agent string.
  3. **Permanent "temporary" caches.** Response caches that copy user utterances verbatim into a permanent row at approval time, while their own documentation says no user content is stored.
  4. **Ownerless operational tables.** Token-revocation lists, waitlists, invite queues. No feature owns them, so no purge covers them, so they grow forever.
  5. **Derived artifacts.** PDFs and summaries that quote transcripts and persist after the transcript purge window closes.

Defensible default on hunt cadence: the statutes set no interval, but a hunt that runs only once decays immediately, because every new feature ships a new table. Quarterly matches a typical release rhythm; put it on the compliance calendar (OPS-03).

## Design Decisions

Builder calls:

1. **The inventory lives in the repo, next to the schema.** A new table lands in the same change that adds its retention row, and CI enforces the pairing. Rejected: a retention page on an internal wiki. Nobody diffs a wiki page during code review, and the inventory is only useful when it is impossible to add a store without answering the retention question.
2. **One retention job reads the inventory.** A single scheduled job walks the inventory and enforces every TTL. Rejected: scattered per-feature cron entries. When a feature is removed, its purge code goes with it while its table stays behind, which manufactures a survivor.
3. **Child-table enumeration lives next to the schema.** Per-parent deletes either use foreign-key cascades or an explicit child list kept beside the table definitions, so adding a child table forces the delete question in the same review. Rejected: hand-maintained delete code inside a route handler, which drifts the first time someone adds a telemetry table in a different file.
4. **Caches canonicalize before insert.** If a cache is documented as holding no user content, the insert path enforces that: require an explicit canonical form of the question at approval time, or paraphrase before insert. Rejected: trusting the docstring. Documentation constrains nothing at runtime.
5. **In-process buffers get rolling caps.** Any long-lived worker that accumulates logs or session state in memory caps by age or row count, enforced inside the process. Detail in Gotchas.

Counsel and product calls:

6. **Retention durations for children's data.** The written retention policy is itself a COPPA rule element, so the numbers are a policy decision to make with counsel, once, and record.
7. **Keepsake artifacts.** If the product intent is that an artifact is a user-kept deliverable (a session report the user wants to keep), disclose its retention explicitly on the same surfaces that describe the transcript window. If the intent is internal only, extend the purge to cover it. Silently exempting the artifact the user loves is how a well-meaning team creates the survivor. Code and disclosure must agree (DATA-03).

## Fail-Safe Direction

Unknown defaults to a TTL. A store with no inventory row fails the coverage check; a row with no decision gets a short default TTL rather than indefinite retention. The cost of a too-short TTL is a rebuildable cache or a re-collected metric; the cost of indefinite retention is a statute violation that compounds every day it stands.

## Gotchas

- **Derived artifacts are the classic survivors.** A purge that nulls transcript fields while a generated PDF quotes those transcripts wholesale has not purged. Hunt by content flow: trace every place transcript text is copied (reports, summaries, embeddings, notification bodies), and put each destination in the inventory.
- **An init-time clear does not cap a running process.** A worker that clears its session log on startup and then serves traffic for weeks grows that log unbounded the whole time. The cap has to be rolling and enforced in-process; a restart is an accident of deployment, so the retention control has to live inside the process.
- **The delete that matches zero rows.** A per-user delete against a table whose rows carry NULL user ids succeeds, silently, forever. Deletion code that does not assert affected-row counts cannot tell a clean run from a no-op. This is the same trap DATA-02 covers from the deletion side; here it makes the rows unreachable by any future purge except a full-table one.
- **Application logs are a store too.** Logging the request body at insert time recreates the table inside your logging platform, on that platform's retention clock, outside every per-user delete. The inventory covers log streams for exactly this reason.
- **Backups outlive purges.** Purged rows persist in snapshots until the snapshots expire. Align backup retention with the inventory and write the backup window into it, so the true lifetime of a row is TTL plus backup horizon, on purpose.
- **A cache's documentation drifts unless the insert path enforces it.** The gap opens on the convenient path: an approval flow that accepts a missing canonical form and quietly falls back to the verbatim utterance. Make the strict argument required, and the fallback impossible.

## Acceptance Criteria

1. **Coverage check (load-bearing).** CI enumerates every live table and blob prefix and diffs against the retention inventory. Any store lacking both a wired TTL and a written decision fails the build. This is the test that makes survivors structurally hard to create.
2. **Orphan probe.** Create a conversation with child rows (telemetry, scores, artifacts), delete the conversation, assert zero child rows survive keyed to the deleted parent.
3. **Reachability probe.** For each user-linked table, insert through the production code path, assert the delete key is populated, then run the per-user delete and assert the row is gone and the affected-row count is nonzero.
4. **Canary sweep.** Run a session containing a marked, invented utterance, then run the purge cycle and assert the canary string appears in no store outside the disclosed retention surfaces: no cache, no diagnostics table, no log stream, no generated artifact.
5. **Derived-artifact purge.** Age a conversation past the transcript window, run the purge, assert the report artifact is nulled, or assert the disclosure page documents its retention and the disclosed text matches the inventory row.
6. **Worker soak.** Drive a long-lived worker through enough sessions to exceed the rolling cap, assert the in-memory buffer holds at the cap.
7. **Purge-run evidence.** Each purge run logs table, row count, and timestamp, and an alert fires when a scheduled purge records zero runs in its window.

## Operability

- **Dry-run before enforcement.** A new TTL ships in counting mode first: it logs the rows it would delete, a human reviews the magnitude, then enforcement turns on. Deletion is hard to reverse, so the staging is the safety.
- **Per-table kill switch.** The retention job takes a per-table disable, so a purge that misbehaves on one table stops without silencing retention everywhere else.
- **Silent failure is the expected failure.** A purge job that has been crashing for months looks identical to a healthy system from the outside. The zero-run alert in Acceptance Criteria is the operational control that catches it.

## Evidence To Keep

- The retention inventory itself, with decision dates and owners, versioned with the schema.
- Purge-run logs: table, row count, timestamp, per run.
- Dated survivor-hunt results: what was checked, what was found, what was fixed, each quarter.
- The keepsake-artifact decision and the disclosure text shipped for it.
- The written retention policy for children's data, tracked as its own COPPA element: track which elements are closed and which remain owed, and never call the statute closed on a partial.

## Related Cards

- **DATA-02:** deletion propagation; the survivor hunt is the recurring audit that proves those deletes still reach everything as the schema grows.
- **DATA-03:** pages match code; every public retention claim maps to an inventory row here, and the keepsake disclosure lands on the surfaces that card governs.
- **DATA-08:** minor privacy; once an age band exists, minors' telemetry retention gates on consent, and the inventory is where that gate is recorded.
- **AGE-05:** COPPA posture; the written retention policy for children's data is a shared artifact between these two builds.
