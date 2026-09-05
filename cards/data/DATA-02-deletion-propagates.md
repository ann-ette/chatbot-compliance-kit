# DATA-02: Deletion Propagates To Processors

**Duty:** when a user deletes their account, every processor holding their data deletes its copy too, either on your instruction or under a documented retention ceiling you have verified.
**Applies when:** any third party stores user data on your behalf: a voice vendor, a document or PDF generator, object storage, an analytics sink. For a chatbot with voice or generated reports this is nearly always true.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| EU | GDPR Article 17 with Article 28(3)(g) | Live | 2018-05-25 | Erasure on request reaches data held by your processors; the processor contract must bind each processor to delete or return personal data on your instruction. Deleting your own database while a processor keeps its copy leaves the Article 17 duty open. | Up to EUR 20M or 4% worldwide turnover |
| California (US) | CCPA Section 1798.105(c)(1) | Live | 2020-01-01 (as amended) | On a verified deletion request, the business must delete and must notify its service providers and contractors to delete the consumer's personal information from their records. | Enforced by the California Privacy Protection Agency and Attorney General; per-violation civil penalties, higher where minors' data is involved |
| US (federal) | COPPA amended rule | Live | Full compliance 2026-04-22 | Voiceprints are personal information (new in the 2025 amendments), and audio files carrying a child's voice have been since 2013. For a voice app, the child-voice exposure often lives at the voice vendor, and the deletion and retention duties reach it there. | FTC civil penalties, $53,088 per violation; an active enforcement lane |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Article 16 | Live | 2026-07-15 | Users must have a delete option over their chat history, and interaction data may not go to third parties without a legal basis or explicit consent | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |

## Am I In Scope?

- Does any vendor hold user content server-side after the session ends? Common yeses: a voice or conversational-AI vendor that stores conversation transcripts or audio you can fetch by id later; an LLM API provider retaining prompts and completions under its default retention setting (for example, a text-only companion app with no voice vendor at all still hits this); a document vendor that received the user's name and conversation quotes to render a report; object storage holding session recordings; analytics receiving user identifiers or message content.
- Does your account-deletion flow call anything beyond your own database? If the answer is no and the first answer was yes, you are in scope and currently failing.
- Fetch-only integrations count. If your code retrieves a transcript from a vendor by conversation id and stores the text locally, the vendor's copy is still user data you placed there, and it survives your local delete.
- The COPPA angle deserves its own check: many voice apps store no raw audio themselves, only derived features. That design moves the most sensitive category, a child's voice, entirely to the vendor. Your own schema being clean says nothing about the deletion surface.

## What Passing Looks Like

- Account deletion runs from an enumerated processor registry: a checked-in list of every third party holding user data, each with a coverage mode.
- Coverage mode is one of two things per processor:
  1. **Active deletion:** your deletion flow calls that vendor's deletion API for every object the user owns there (conversations, documents, stored files).
  2. **TTL coverage:** the vendor's retention setting is short, verified, managed in code or tracked configuration, and documented as the coverage for that vendor. A zero-retention or short-TTL setting you have confirmed is legitimate coverage; an assumed one is a gap.
- You persist the vendor-side identifiers you will need at creation time: the conversation id when the session completes, the document id when the report renders, the storage key when the recording lands. You cannot delete what you cannot name, and vendor list APIs at deletion time are a weak substitute (wrong scoping, pagination limits, expired sessions missing).
- Per-user deletes in your own database actually match rows: every insert into a per-user table populates the user linking column, and the historical backlog of orphaned rows has been purged.
- Local deletion and vendor propagation are decoupled: the user's own-database deletion completes even when a vendor is down, and the outstanding vendor work is queued, retried, and visible until done.

Defensible default, with reasoning: treat TTL coverage as acceptable where the vendor's retention window is materially shorter than the gap between deletions you could realistically observe, and record the window. The statutes ask for erasure, and a verified 30-day vendor ceiling delivers it on a slight delay; pretending you will hand-build per-object deletion for every minor sink delivers nothing.

## Design Decisions

Builder calls:

1. **Persist vendor identifiers at creation.** Write the conversation id, document id, or storage key onto your own row the moment the vendor object exists. Rejected: enumerating vendor-side objects at deletion time through list endpoints. Those calls are scoped by API key rather than by user, paginate, and miss anything the vendor has already partially expired; you end up unable to prove completeness.
2. **Enqueue propagation after your own transaction commits.** The user's deletion succeeds locally, then a job works through the vendor calls with retries and backoff. Rejected: calling vendor APIs inside the deletion transaction. A vendor outage then blocks or aborts the user's deletion, and a long vendor loop holds database locks.
3. **Manage vendor retention settings in code or tracked configuration.** A zero-retention or short-TTL setting that lives only as a dashboard toggle will be silently changed, reset by a plan migration, or simply misremembered. Rejected: trusting a setting verified once by hand and never re-checked.
4. **One registry, two consumers.** The processor registry that drives deletion should be the same list your privacy page and subprocessor document describe. Two lists drift, and drift here is a deception exposure (see DATA-03).

Counsel calls:

5. **What counts as deleted per vendor.** Some vendors soft-delete, some hold backup copies for a stated window, some distinguish deletion from de-identification. Get each vendor's stated deletion semantics in writing (the DPA usually carries it) and decide with counsel whether that satisfies your obligations for that data category.
6. **Whether any survivor data is justified.** Fraud-prevention and audit records that intentionally outlive deletion need a documented basis and hashed identifiers (see Gotchas and DATA-04).

## Fail-Safe Direction

A propagation step that fails, or an identifier that is missing, marks the deletion incomplete, alerts, and retries; it never silently resolves to done. The user's own-database deletion still proceeds, and the ledger keeps the vendor-side debt visible until it clears. The failure direction is loud incompleteness, because the silent alternative is a user who believes they are deleted while their voice sits at a vendor.

## Gotchas

- **Your own database is usually the smallest part of the deletion surface.** A deletion flow that wipes local tables and stops has handled the part regulators can see least and left the parts they care about most: voice at the voice vendor, names and quotes at the document vendor, recordings in object storage, identifiers in analytics.
- **The no-op delete.** A per-user delete statement matches on a linking column. A row inserted without that column populated can never match, and the delete succeeds anyway: zero rows affected raises no error, so the flow reports success forever. Populate the linking column at insert, add a test that fails on any insert path that skips it, and purge the orphaned backlog, because those rows are undeletable per user by construction.
- **You cannot delete what you never named.** If the vendor object id was fetched, used, and discarded, the deletion job has nothing to call the API with. This is why identifier persistence is a creation-time duty; retrofitting it covers future sessions only, and the pre-retrofit backlog needs its own decision (vendor TTL, bulk vendor request, or documented residual risk).
- **Survivor rows carry hashed identifiers only.** Audit and fraud-prevention records that intentionally outlive deletion are defensible; the same records carrying plaintext email are a common failure, and the audit trail of the deletion itself is the classic place plaintext leaks in. Hash before you write. DATA-03 covers the matching public-page claim.
- **The deletion page is a liability multiplier.** Whatever your public deletion page promises is measured against this machinery. A page that says "we delete everything" while a vendor keeps transcripts is a deception finding waiting (the FTC's health-app cases run on exactly this gap). Fix the machinery first, then write the page to match it.
- **Vendor sandboxes exist; use them.** A deletion call that has never been executed against a real vendor object is a hypothesis. Auth scopes differ between read and delete, ids need exact formats, and some vendors return success for ids they never held.

## Acceptance Criteria

1. **End-to-end sandbox deletion (load-bearing).** In each vendor's sandbox or test account: create a real session or document, delete the test account, then fetch the vendor object by its persisted id and require not-found. Date-stamp and record the run; repeat when the vendor integration changes.
2. Every insert path into a per-user table populates the user linking column, enforced by a schema constraint where the store allows it and by an insert-path test where it does not.
3. Orphan check: a query for rows with a null linking column in any per-user table returns zero, and the check runs in CI or on a schedule.
4. Identifier persistence: a completed session's row carries the vendor conversation id; a rendered report's row carries the document id; a stored recording's row carries the storage key.
5. Registry completeness: adding a new vendor client to the codebase without a processor-registry row fails review; the registry, the DPA subprocessor list, and the public privacy page name the same set.
6. Failure path: with a simulated vendor 5xx, the local deletion completes, the propagation job retries with backoff, and deletion status reads incomplete until the vendor call succeeds.
7. Survivor-row hygiene: after a deletion, no surviving table contains the user's plaintext email or other direct identifier; hashed forms only.

## Operability

- The propagation queue needs monitoring: alert on any deletion older than a defined age (say 72 hours) with vendor work still outstanding.
- Vendor retention settings get re-verified on the compliance calendar (see OPS-03); a vendor plan change or API migration is a trigger to re-run the sandbox test.
- Rate-limit and backoff the vendor delete calls; a bulk account purge should degrade to slow completion rather than tripping vendor abuse limits and stalling silently.
- No kill switch in the disable sense: turning propagation off is itself a compliance event. If a vendor integration must be paused, the ledger keeps accruing the debt visibly until it resumes.

## Evidence To Keep

- The processor registry: every third party holding user data, its coverage mode (active deletion or verified TTL), the retention window, and the date last verified.
- Dated sandbox test runs per vendor, refreshed on integration changes.
- A per-deletion propagation ledger: hashed user identifier, each vendor touched, object ids deleted, timestamps, completion status. The ledger itself follows the hashed-identifier rule.
- Vendor deletion semantics in writing: the DPA clause or support confirmation stating what deletion means at that vendor.
- The backlog decision: how pre-retrofit sessions without persisted identifiers were handled, decided and dated.
- Treat each vendor as a separate element: track which are covered and which remain owed, and never call the duty closed on a partial.

## Related Cards

- **DATA-03:** the public deletion page must describe exactly what this machinery does; the hashed-identifier rule for survivor rows is the shared finding.
- **DATA-04:** vendor TTLs and your own retention jobs are the passive half of coverage; survivor tables get their basis documented there.
- **DATA-05:** DSAR access and portability walk the same processor registry; a deletion surface you cannot enumerate is an access surface you cannot answer.
- **AGE-05:** the COPPA posture card carries the child-voice analysis; this card is where its deletion consequence gets built.
