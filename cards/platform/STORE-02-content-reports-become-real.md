# STORE-02: Content Reports Become Real

**Duty:** when a user reports offensive AI output, the report must land somewhere durable, get reviewed on a clock someone owns, and be countable later.
**Applies when:** your app ships AI-generated content through Google Play or the Apple App Store. The state annual-disclosure layer adds a second reason to build the same substrate if companion-chatbot statutes reach you.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Platform | Google Play AI-Generated Content policy | Live | In force; the policy's scope is slightly wider than "core feature" | In-app reporting or flagging of offensive AI-generated output, a hard requirement for apps whose core feature is generated content. Google extended its Child Safety Standards, Age-Restricted Content and Families policies to anonymous and random chat apps on 2026-08-26 | App removal, account action |
| Platform | Apple App Review Guideline 1.2 | Live | In force; enforcement paragraph added 2026-06-08 | A mechanism to report offensive content, and responses to reports that are demonstrably timely. Since 2026-06-08 an enforcement action requires a removal plus "a plan to improve your compliance", a deliverable to anticipate. Apple pulled random or anonymous chat under this guideline on 2026-02-06 | Rejection, removal |
| California (US) | SB 243, Bus. & Prof. Code Section 22603 | Live | Reporting begins 2027-07-01 | Annual reporting to the Office of Suicide Prevention, with the Section 22603(b) bar on identifiers. The first filing counts a period that begins well before the filing date, so the substrate must exist early. | Private right of action under Section 22605: greater of actual damages or $1,000 per violation, plus fees |
| WA, OR, RI, CO, GA (US) | WA HB 2225, OR SB 1546, RI 6-63, CO HB 26-1263, GA SB 540 Section 39-5-6(g) | Enacted | 2027 (Georgia 2027-07-01; Oregon's first substantive website report is 2028-12-31 for calendar 2027) | Annual reports whose counts only a persisted, queryable record can produce. Oregon's is a website posting; Rhode Island's goes to the AG from 2027-07-01; Georgia's is a published aggregate of crisis referrals; Colorado's shape is set by the AG rulemaking now open | Varies by state: WA Consumer Protection Act; OR private right of action at $1,000 per violation; RI up to $15,000 per day; GA up to $10,000 per knowing violation; AG enforcement elsewhere |

International watch: whether the EU Digital Services Act's notice-and-action duty (Article 16) reaches a standalone conversational AI is unsettled, and the ground moved on 2026-08-31 when the first AI chatbot service was designated a Very Large Online Search Engine on declared reach of at least 45 million monthly EU users, with compliance due January 2027. That does not settle whether a small standalone chatbot is a hosting service for Article 16, and "no regulator has moved" no longer holds. A chatbot offered as a channel inside a larger platform is generally outside Article 16; a chatbot that is itself treated as a hosting service could inherit the duty to receive and act on user notices about illegal content. If you serve the EU, monitor how regulators resolve the standalone-chatbot question.

The state rows count crisis referrals first (that ledger is CRISIS-05); they appear here because the discipline is identical, and a team that builds durable counting for one event stream should build it once for both.

## Am I In Scope?

- Does your app generate content with AI and distribute on Google Play? Chat output is generated content under the policy; a historical tutor, a fictional companion, and a branded support agent are all squarely inside it.
- Are you on the Apple App Store with user-facing generated content? Guideline 1.2 expects a report path and timely handling, and "timely" is something a reviewer or a complaint escalation can ask you to demonstrate.
- Do any of the 2027 companion-chatbot statutes reach you? If so, their annual disclosures will ask for counts over a period that started before you were paying attention. See CRISIS-05 for the referral side.

## What Passing Looks Like

- **A persisted reports table.** One row per report: report id, reporting user, the conversation (and ideally the position in it), a reason from a controlled taxonomy, an optional free-text note, a status, and timestamps for creation and every status change.
- **A reason taxonomy in the report dialog.** The user picks from a small set of meaningful categories (examples: "sexual content", "self-harm content", "harassment or hate", "dangerous instructions", "impersonation", "other"). The selected reason is what gets stored, per report.
- **An in-session report affordance.** The user can report from inside a live conversation, at the moment the output offends, with the conversation context captured automatically. A post-session flow may exist as a second surface for reflection-time reports.
- **A review SLA someone owns.** A named owner, a target clock (example: first review within 72 hours), and status transitions recorded as they happen: received, in review, actioned or dismissed, each with a timestamp.
- **An admin count query.** For any period, it answers: how many reports, of what kinds, and how fast resolved. This is the same shape the annual disclosures ask for.
- **Feedback to the reporter.** An acknowledgment carrying a case id (example: "Report received, case CR-2031") and, where feasible, a closure notice.

Defensible defaults, with reasoning: the Play policy says "reporting or flagging" without specifying a backend, so the floor could be argued lower. Take the higher reading. Apple's timeliness expectation and the state counting duties both collapse without persistence, and a durable row costs one table.

## Design Decisions

Builder calls:

1. **Persist in the handler, full row schema.** Rejected: a log-only handler. Logs rotate, cannot be queried by period or reason, issue no case ids, and support no status. A log line proves a request arrived; it cannot prove you responded, which is exactly what Apple 1.2 asks you to demonstrate.
2. **Taxonomy as a shared enum, validated server-side.** Rejected: a single hardcoded reason sent regardless of what the dialog shows. Keep enum keys stable forever; add new reasons, never rename old ones, because the annual counts and your own trend lines depend on stable keys.
3. **Serve the taxonomy from the server** so a new reason ships without an app release. Rejected: baking the list into the client, which couples moderation policy to your slowest release path.
4. **In-session affordance as the primary surface.** Rejected: post-session only. Detail in Gotchas.
5. **Acknowledge with a case id.** Rejected: a fire-and-forget toast. The acknowledgment is user experience and evidence at the same time: a dated case id trail is how you show a timely response after the fact.
6. **Record status transitions as append-only events with timestamps.** Rejected: a single mutable status column. "How fast resolved" is unanswerable retroactively if the intermediate timestamps were overwritten.

Counsel call:

7. **Play category, and the child-safety regime that rides on it.** Google Play's Social and Dating categories carry an additional child-safety-standards regime with self-certification. Confirm which category your app actually sits in, record the decision, and meet the substance regardless of category: published child-safety standards, a CSAM escalation path with whatever reporting your jurisdiction legally requires of providers, and a designated safety contact. The escalation path and the reporting obligation are legal questions; decide them with counsel before the first such report arrives, because that is the worst possible moment to design the process.

## Fail-Safe Direction

The success signal to the reporter and the durable row are the same event. If the write fails, the user sees a failure state and can retry; the app never shows "report received" without a persisted row behind it. An accepted-and-dropped report is the worst state this system has: the user believes the duty was discharged and your records say nothing happened.

## Gotchas

- **A log-only handler is deliberate hollowness.** A common failure: the flag button exists, the endpoint exists, and the handler writes a log line with a comment that a table can come later. That passes a demo and fails the Play requirement, because the requirement is that reports become actionable. Persistence is the requirement.
- **One hardcoded reason defeats the whole taxonomy.** A related common failure: the dialog offers categories, or worse offers none, and the client sends the same constant reason for every report. Triage cannot prioritize, the counts collapse to one row, and the annual disclosure question "what kinds" has no answer.
- **Post-session-only reporting misses the moment and the context.** By the time the user has ended the session and navigated to a history screen, most will not bother, and the report that does arrive has lost which output offended. In-session capture keeps the volume honest and the context attached. For a real-time voice or video product this is sharper still: there may be no transcript for the user to scroll back through later.
- **Check your Play category before you rely on being outside the self-certification regime.** Category is a console dropdown someone set at first publish, possibly without this consequence in mind. If you are in Social or Dating, the child-safety-standards regime applies with self-certification. Wherever you land, ship the substance anyway; the standards, the CSAM escalation path, and the safety contact are cheap before an incident and painful to improvise during one.
- **Silence toward the reporter wastes your best evidence.** The acknowledgment with a case id is simultaneously good product behavior and your dated proof of timely response. A reviewer asking "show me" gets a case trail. Without it you are reconstructing timelines from server logs.
- **The SLA needs an owner or the table goes hollow at the next layer up.** A persisted report nobody reads is the log-only failure one level higher. Name the owner, give them a queue view, and let the acceptance tests assert transitions actually happen.

## Acceptance Criteria

1. **Round-trip persistence (load-bearing).** Submit a report from a test session; assert a durable row exists with report id, user, conversation reference, the selected reason, the note, status "received", and a creation timestamp; assert the admin count query returns it for the covering period.
2. Parameterized taxonomy test: every reason offered in the dialog arrives server-side as itself and is rejected server-side if it is outside the enum.
3. In-session path: the affordance is reachable during a live conversation, and the stored report carries the conversation reference without the user typing it.
4. Failure path: with the store unavailable, the client shows a failure state with retry; no success acknowledgment renders without a persisted row.
5. Status transitions append timestamped events; time-to-resolution is computable for every closed report in a seeded fixture.
6. The count query answers by period and by reason, and matches a hand count on the fixture.
7. The acknowledgment carries a case id the user can quote back, and looking up that case id finds the row.
8. The Play category decision is recorded; if Social or Dating, the self-certification artifacts exist and are dated.

## Operability

The report affordance is always-on; platform hard requirements do not get kill switches that remove them. The operable surfaces are around it: the taxonomy is server-driven so reasons can be added without an app release, the SLA clock is a tunable with a named owner, and the triage queue needs an alert when the oldest unreviewed report exceeds the SLA. Roll out persistence before promoting the affordance anywhere new, so no surface can collect reports into a void. Migrations on the reports table are additive only; the annual counts read history.

## Evidence To Keep

- The reports table itself, with its append-only status events. Decide with counsel how account deletion interacts with it; at minimum preserve the de-identified counts your annual disclosures need (deletion propagation is DATA-02).
- Periodic exports of the count query: how many, what kinds, how fast resolved, per quarter.
- SLA metrics per period, and the name of the owner at each point in time.
- Acknowledgment records: case ids issued and when.
- The Play category decision, dated, with the reasoning.
- The published child-safety standards, the designated safety contact, and the CSAM escalation runbook, each dated.

## Related Cards

- **CRISIS-05:** the crisis-event ledger practices the same durable-evidence discipline; the state annual disclosures draw referral counts from it and content-report counts from this card, so build the counting substrate once.
- **OPS-02:** whatever your store listing, safety page, or published standards claim about reporting must describe the flow you actually shipped.
- **STORE-01:** the same store consoles; the category choice this card audits interacts with the rating posture that card sets.
