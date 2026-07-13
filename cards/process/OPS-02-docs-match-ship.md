# OPS-02: Compliance Docs Match What Shipped

**Duty:** keep one canonical compliance document that describes the product you actually shipped, accurate in both directions: no claimed control that is missing from the code, and no shipped control that is missing from the record.
**Applies when:** any other duty in this deck applies to your app. This card has no capability test of its own; it is the record-keeping layer under every other card.
**Statute layer last verified:** 2026-07-11. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Why This Exists

No statute orders you to keep one internal compliance page, and several make it load-bearing anyway. Texas TRAIGA HB 149 (live) expects documentation of design intent. California SB 243 (Sections 22602-22603, live) requires maintaining and publishing a crisis protocol, and a protocol you cannot recompile from your own records is hard to publish honestly or update truthfully. Parts of the 2027 state wave add regulator reporting duties on protocols and referrals, which get answered from records. GDPR compliance is itself documentary: processor agreements, and a data protection impact assessment where minors, voice, and AI meet. The sharpest edge is tort discovery: in Garcia v. Character Technologies and in Raine v. OpenAI, what the operator knew, built, and tested is being reconstructed from internal records. Both drift directions hurt there. A documented control that does not exist is the deception pattern, the internal twin of the public-page failure DATA-03 covers, and it feeds exposure under FTC Act Section 5 and state consumer-protection acts. A shipped control that was never documented is nearly as bad: you did the safety work, and the record a regulator or plaintiff will actually read says you did nothing.

## Am I In Scope?

- Does any card in this deck apply to your app? Then this one does.
- The sharper test: name the single document a regulator would read to learn what compliance controls your app has, what their known limits are, and when they were last tested. If the honest answer is a pile of tickets, an old launch checklist, or "the code", you are in scope and currently failing.
- Second test, for the quiet direction: has any safety-relevant mechanism shipped since that document was last compiled? A crisis detector, an escalation ladder, an age gate, a disclosure cadence. If yes, your record understates your own safety work today.
- This holds for every product shape. A wellness coach, a fictional companion, a historical tutor, and a branded support agent all accrete duties, and all of them ship changes faster than a launch-time document anticipates.

## What Passing Looks Like

- One canonical compliance document your team actually maintains: a wiki page, a markdown file in the repo, whatever survives contact with your workflow. One, so partial rewrites cannot diverge.
- Recompiled on a cadence (quarterly is a defensible default) and at every major release, whichever comes first. The compile date is stamped at the top so staleness is visible on sight.
- For each duty that applies to you, a row mapping: the duty, the implementing mechanism by stable name (component, module, scheduled job), its known limitations, and its test status with the date of the last passing run. "Implemented, untested" is a legal state of the world, and the document says so when it is true.
- An invented example of the row shape, for a wellness-coach product:

  | Duty | Mechanism | Known limits | Test status |
  |---|---|---|---|
  | Session-start AI disclosure | Disclosure banner in the conversation entry flow | Fires at every new conversation; a separate clock owns mid-session reminders | Automated, last green 2026-06-30 |
  | Crisis referral delivery | Crisis screening module plus the referral hand-off path | Transcript scan lags voice input by one turn; no coverage for messages edited after send | Scenario suite, last run 2026-06-27, one open finding logged |

  The limits column is doing the legal work: it is the difference between a record that shows engineering judgment and a record that overclaims.
- References resolve by symbol and component name (the consent gate component, the crisis detector module, the retention purge job). Line numbers rot within weeks; names survive refactors long enough to stay findable.
- Per-public-surface accuracy tables for outward claims: for each surface that makes a compliance claim (privacy page, store data-safety forms, deletion page, published crisis protocol), a row confirming the claim still matches shipped behavior, with the date it was checked. DATA-03 and DATA-07 own the surfaces; this document owns the ledger of them.
- A recompile line item in the release checklist, so the document cannot silently freeze while the product moves.
- Entries for what does not exist yet: a planned control is listed as planned with a target date, and re-reviewed at every compile.

## Design Decisions

Builder calls:

1. **A single canonical document.** Rejected: per-team compliance notes, where legal keeps one file, engineering keeps another, and the store forms live in a spreadsheet. Scattered records diverge, and in discovery the divergence itself becomes the exhibit. Everything else can link into the canonical page; nothing else gets to be canonical.
2. **Anchor by stable name.** Rejected: file-and-line references, which are precise on the day they are written and wrong by the next refactor. A document full of dead line numbers reads as unmaintained even where its claims are right.
3. **Test status is a first-class column.** Rejected: recording only that a control exists. "Exists" and "verified" are different claims with different evidentiary value; the Garcia and Raine dockets turn on documented safety testing, and a control with no recorded test is one you cannot evidence.
4. **The recompile rides the release process.** Rejected: calendar cadence alone. A calendar reminder fires whether or not anything shipped and gets snoozed when things did; a release checklist item fires exactly when reality changed and blocks the thing that changed it. Keep the calendar too, as a backstop for quarters with no major release.
5. **Document shipped safety work the day it ships.** When a crisis detector or an escalation ladder lands, its doc row is part of the definition of done, written by whoever shipped it. Rejected: batching documentation to the next compile, which is how safety work stays invisible for a quarter.

Counsel call:

6. **What lives in the discoverable record versus privileged memos.** Scope analysis, exposure assessment, and litigation strategy belong in counsel's files. The factual layer, meaning what is built, how it behaves, what its limits are, and what tests it passed, belongs in your record and generally helps you there. Decide the boundary once, with counsel, and write the rule down. Privilege anxiety is a poor reason to skip the factual documentation: an undocumented control gives you no help when the record is read.

## Fail-Safe Direction

When the document and the shipped product disagree, the document is wrong and a recompile is owed; no release closes with the recompile checklist item unchecked. Staleness fails loud by design: the compile date is always visible, so an out-of-date record announces itself instead of impersonating a current one.

## Gotchas

- **Launch-frozen documents rot within a quarter.** A common failure: the compliance page is written carefully before launch, then the product ships weekly and the page never moves. Within months it fails in both directions at once, still claiming pre-launch mechanisms that were since replaced, and saying nothing about the safety layers added after launch.
- **"Planned" is a claim with a shelf life.** A control marked planned for a year is a stale statement sitting in your own discoverable record, and it dates your knowledge: you knew the duty existed, wrote it down, and did not build it.
  - At each compile, every planned entry gets a fresh decision: build it, re-date it with a written reason, or escalate it.
  - A deliberate, dated deferral with a reason reads very differently from a forgotten one. The review note is what separates them.
- **Undocumented safety work barely exists.** When the question becomes "what did you know and what did you build", the answer is read from records. A crisis detector that shipped without a doc row, a test log, or a dated entry anywhere is worth close to nothing as evidence, whatever it does in production. Documenting the safety layer is part of shipping it.
- **Silent staleness misleads more than visible age.** An undated document that was accurate two quarters ago reads as current and is trusted accordingly. Date-stamp every compile; the reader should do zero forensics to learn how fresh the record is.
- **The accuracy tables are where the two directions meet.** Outward claims on the privacy page, store forms, and published protocol drift independently of the code and of each other. A common failure: the deletion page describes the deletion behavior of two versions ago. The per-surface table exists so each claim gets re-checked against shipped behavior on a date someone recorded.

## Acceptance Criteria

1. **Round-trip audit (load-bearing).** Sample both directions at each compile: pick five shipped compliance-relevant mechanisms from the codebase and confirm each has a doc row with mechanism name and test status; pick five doc claims and confirm each names a mechanism that exists and behaves as described. Zero misses in both directions passes.
2. The compile date at the top of the document is within the cadence window, and no older than the last major release.
3. The release checklist contains the recompile item, and the most recent release's completed checklist shows it checked by a named person.
4. No planned entry is older than one compile cycle without a dated review note.
5. Every mechanism reference resolves: a reader with repo access can find each named component in one search. No line-number anchors survive review.
6. Each per-surface accuracy row carries a checked date no older than the last change to that surface or the last compile, whichever is later.

## Operability

- The document has a named owner. When the owner changes roles, reassigning the document is part of the handoff; an orphaned compliance record freezes exactly like an unowned service does.
- Cadence is tunable. Quarterly plus every major release is the default; a team shipping compliance-relevant changes weekly can compile monthly, and a team in a quiet maintenance phase can hold quarterly with the release trigger as the forcing function. Loosening below quarterly needs a written reason.
- Compile out of band when reality jumps: a new statute taking effect, a safety incident, a store policy change, or counsel advice that changes your scope position. Waiting for the next scheduled compile leaves a known-wrong record standing.
- Rollout note for teams starting from nothing: the first compile is the expensive one, since it reconstructs the duty-to-mechanism map from scratch. Budget it as real work, then every later compile is a diff against a known baseline.

## Evidence To Keep

- The compiled document itself, versioned, with its date stamps: the history of compiles is the proof the process ran.
- Completed release checklists showing the recompile item checked, per release.
- The round-trip audit results per compile: what was sampled, what matched, what was fixed.
- Review notes on planned entries: the dated decision to build, defer, or drop each one.
- For each safety mechanism, the doc row dated to when it shipped, which together with its test log records that the work happened when you say it did.

## Related Cards

- **DATA-03:** the public-page version of the same duty; this card's accuracy tables are the internal ledger behind that outward check.
- **DATA-07:** store declarations as a source-of-truth problem; their answers derive from the same canonical record.
- **CRISIS-04:** the published crisis protocol compiles from this document's crisis section; publishing from anywhere else invites divergence.
- **OPS-03:** the compliance calendar lives beside this document, and its dates trigger compiles; the calendar says when, this card says what.
