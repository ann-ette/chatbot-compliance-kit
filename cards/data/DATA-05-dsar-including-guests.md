# DATA-05: Access And Portability, Guests Included

**Duty:** give every user, including guests, a working path to see and export their data, with a stated response time you actually meet.
**Applies when:** your app stores any user data server-side and is available in the EU, serves California residents above the CCPA's business thresholds, or ships on Google Play. The guest sections apply whenever any pre-signup flow writes server-side data.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| EU | GDPR Article 15 (access) | Live | 2018-05-25 | On request, confirm whether you process the person's data and provide a copy plus the processing context: purposes, categories, recipients, retention | Up to EUR 20M or 4% of worldwide turnover |
| EU | GDPR Article 20 (portability) | Live | 2018-05-25 | Provide the data the user gave you in a structured, commonly used, machine-readable format | Same GDPR penalty ceiling |
| California (US) | CCPA right to know | Live | Live (as amended by CPRA) | On a verifiable request, disclose the categories and specific pieces of data collected, the sources, purposes, and recipients | CPPA and AG enforcement, per-violation administrative fines |
| Google Play | Data Safety declarations and data-request expectations | Live | Live | Your declared answers about whether users can request access and deletion must match a real, reachable path | Update blocks, listing removal |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Article 16 | Live | 2026-07-15 | Users must have a copy option over their chat history, alongside the delete option DATA-02 covers | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |

## Am I In Scope?

- Does anything a user does in your app produce a server-side row: transcripts, session summaries, scores, preferences, uploaded files, purchase records? If yes, that data is subject to access requests.
- Can EU residents install your app? A worldwide store listing means yes unless you geo-block, and blocking IPs alone does not remove GDPR scope once residents are in your data.
- Do you serve California residents and meet the CCPA's applicability thresholds (revenue and volume tests, verify the current numbers)?
- Do you have a guest mode, a free trial before signup, or any flow where someone talks to your bot before creating an account? If those sessions persist server-side, guests hold the same rights as account holders, and their only credential is whatever token your client minted.

## What Passing Looks Like

- A documented, user-facing path to request access and export. User-facing is the operative word: the path is discoverable from your product or its public pages without emailing support and hoping.
- A stated response SLA, published where the path is described, that your actual response times meet. A 30-day SLA is a defensible default: it sits inside the response windows the regimes above expect, and it is short enough to be credible on a public page.
- The legitimate floor: a written manual runbook (who receives the request, how identity is verified, which queries produce the export, who reviews it, how it is delivered) plus an "Access your data" section on your privacy or deletion page carrying the SLA. Manual is acceptable; undocumented is a failure waiting for its first request.
- The better build: an authenticated export endpoint that reuses whatever internal export queries you already have. Most teams already wrote the joins for admin tooling or debugging; the endpoint is mostly auth scoping and formatting.
- The part most teams miss: guests can exercise both export and deletion with only their device-bound token as proof of identity. If your guest can accumulate a week of conversations before signing up, that guest can also walk them out or wipe them, using nothing but the token the client already holds.
- Export format is machine-readable (JSON is fine), and the access response covers context as well as content: what categories you hold, why, who receives it, how long you keep it. Your privacy page can carry the context if the export links to it.

Defensible defaults, with reasoning: the statutes describe rights and windows without prescribing the mechanism, so the floor here is chosen for provability: a runbook you can hand a regulator, a page a user can find, and a ledger showing you hit the number you published.

## Design Decisions

Builder calls:

1. **Ship the manual floor now; automate later.** The right exists whether or not you built tooling for it, so the runbook and the page ship first and the endpoint follows. Rejected: holding the public page until the endpoint exists. That leaves a live duty unserved to protect a roadmap.
2. **Reuse the internal export queries.** The authenticated endpoint wraps the same queries your admin tooling or analytics exports already run, scoped to one identity. Rejected: writing a fresh export path. Two independent enumerations of "everything we hold on this user" will drift, and the drift is exactly the data that quietly stops being exportable.
3. **The guest's device-bound token is the identity credential, by design.** The export and delete paths accept the token the guest client already presents for normal API calls, and scope everything to the identity that token resolves to. Decide this at design time and write it down. Rejected: requiring account creation before a guest can exercise rights. That converts a legal right into a signup funnel and reads as obstruction.
4. **Verify identity proportionately.** For account holders, a fresh re-authentication before export. For guests, possession of the token. Rejected: demanding identity documents for a routine export. Collecting new sensitive data to verify a data-minimization right is its own irony and its own liability.
5. **One scope map for export and deletion.** Whatever table enumeration your deletion path covers, the export path covers, or documents why a store is excluded. Rejected: letting the two lists evolve separately, which produces data you will delete on request but cannot show the user first.

Counsel calls:

6. **Response windows per market.** The 30-day default is a floor decision; whether your markets allow extensions, what a "verifiable request" requires in each, and how to respond when verification fails are jurisdiction questions. Bundle them into your standing counsel engagement (see OPS-01).
7. **The public wording.** The "Access your data" section is a legal surface; its final text goes past your lawyer like any other notice.

## Fail-Safe Direction

When identity cannot be verified or the requested scope is ambiguous, the export fails closed: release nothing and respond with a verification ask. An over-broad export is a data breach with a delivery receipt, so ambiguity resolves toward withholding. The request itself never fails silent: every request is logged on arrival and gets a response within the SLA, even when that response is "we could not verify this is you, here is how to try again."

## Gotchas

- **Internal admin tooling is not a user-facing right.** A common failure: the team points at an internal, staff-key-gated export script as evidence of compliance. A right the user cannot exercise does not exist. The test is whether a stranger holding only their own credentials can get their data out; a tool only your engineers can run fails that test by construction.
- **The guest path is the one a regulator will probe.** Guest and anonymous flows are exactly where unsupervised minors land: a teenager trying a historical tutor or a fictional companion without signing up is your most privacy-sensitive user on your least-built identity path. Treating guest rights as an edge case inverts the actual risk ordering.
- **Publish the SLA and track against it.** The published number plus your response-time ledger is the evidence that the right is real. A stated SLA with a record of hitting it is a strong exhibit; a stated SLA with no tracking is a promise you cannot prove; no stated SLA suggests no process at all.
- **Scope the export to the requesting identity, carefully.** Keying an export on an email address or a device fingerprint can pull in another person's rows: shared family emails, recycled identifiers, a device used by two people. Join on your stable internal identity ID, and treat any row of someone else's data in an export as a reportable incident, because it is one.
- **The export is an exfiltration vector.** A one-call "download everything" endpoint is precisely what an attacker with a stolen session wants. Require fresh re-authentication, rate-limit it, and notify the account's contact channel when an export is generated.
- **Exports drift as the schema grows.** Every new table your product adds (a new score type, a new upload kind, a new companion-memory store) is silently absent from the export until someone adds it. Tie the scope map to schema review so new stores enter the map when they enter the schema.

## Acceptance Criteria

1. **Guest end-to-end (load-bearing).** Fresh install, guest session, generate data, request export presenting only the device-bound token, receive the data scoped to that token's identity, request deletion, then confirm a second export returns empty. This single test proves the claim most teams cannot.
2. Cross-identity scoping: create two users with overlapping attributes (same email domain, shared device), export as user A, assert zero of user B's rows appear.
3. Authentication: an export request without valid credentials returns a refusal and no data, and a stale session is asked to re-authenticate.
4. SLA machinery: a submitted request appears in the request ledger with an arrival timestamp, and elapsed-time reporting exists and is checked against the published number.
5. Page and runbook agree: the "Access your data" section exists on the privacy or deletion page, states the SLA, and describes the same path the runbook implements (this rides the pages-match-code discipline in DATA-03).
6. Export-deletion parity: diff the export scope map against the deletion scope map; every store deletion touches is exported or has a documented exclusion.
7. Format: the export parses as valid JSON (or your chosen machine-readable format) with a stable schema.

## Operability

The manual runbook is the permanent fallback: if the endpoint breaks or must be disabled, the public page degrades to the manual request path rather than to nothing, so there is no state in which the right is unreachable. Rate limits and the export notification are tunable; the identity-scoping check stays fixed, and no flag should be able to widen an export's scope. Roll the endpoint out behind the existing manual path so a failed launch costs only the convenience; the right stays reachable through the manual path.

## Evidence To Keep

- The request ledger: every access and export request, arrival date, identity verification method used, what was delivered, elapsed days, and who handled it.
- Response-time statistics against the published SLA, reviewed on a schedule.
- The export scope map, versioned, with dated exclusion rationales.
- Dated results of the guest end-to-end test, re-run whenever the identity or token model changes.
- Page history for the "Access your data" section, so you can show what SLA was promised when.
- If a request was refused for failed verification, the record of the refusal and the retry instructions sent.

## Related Cards

- **DATA-02:** deletion propagation shares this card's identity scoping and guest token path; export and delete should be two verbs on one identity resolution.
- **DATA-03:** the "Access your data" page copy is governed by the pages-match-code discipline; the page claims only what the runbook and endpoint actually do.
- **DATA-04:** TTLs and purges change what an export contains; the scope map should note which stores expire so an empty section reads as policy rather than as a bug.
- **DATA-07:** your store Data Safety answers about data requests must describe this card's real path.
- **AGE-01:** the guest flow this card hardens is the same flow the neutral age gate fronts; unsupervised minors concentrate where signup is optional.
