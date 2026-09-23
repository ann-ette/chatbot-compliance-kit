# CRISIS-05: Count Crisis Events In A Durable Ledger

**Duty:** every crisis referral your app issues must produce a durable, queryable record at the moment of detection, so the annual counts the reporting laws require are one query and survive messy session endings.
**Applies when:** your app detects crisis language and issues referrals (the crisis-protocol duties already require both) and is distributed in California or any of the 2027 reporting states.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California | SB 243, Bus. & Prof. Code Section 22603 | Live | 2026-01-01; referral reporting from 2027-07-01 | Annual report to the state Office of Suicide Prevention of the number of times a crisis-referral notification was issued, with the Section 22603(b) bar on identifiers. The first report is due 2027-07-01 but covers a period that begins well before then, so the counter must be running early. | Private right of action under Section 22605, greater of actual damages or $1,000 per violation, plus fees |
| Washington | HB 2225 | Enacted | 2027-01-01 | Annual crisis-referral reporting, under the broadest companion-specific definition in the group | Consumer Protection Act; treble damages discretionary, capped at $25,000 |
| Oregon | SB 1546 | Enacted | 2027-01-01 (the enrolled bill carries no effective-date section; the date is the Legislative Counsel annotation on Oregon Laws 2026 ch. 85) | Annual reporting alongside its 988 referral duties: a website posting by December 31 for the preceding calendar year, so the first substantive report is 2028-12-31 for 2027 | Private right of action, $1,000 per violation |
| Colorado | HB 26-1263 | Enacted | 2027-01-01 | Crisis-protocol reports to the attorney general, in a shape the joint AG rulemaking now sets (draft rules 2026-08-11, revised rules 2026-09-23, final comments 2026-10-26) | AG enforcement |
| Georgia | SB 540, O.C.G.A. Section 39-5-6(g) | Enacted | 2027-07-01 | Annual publication of aggregate crisis-referral counts alongside the published protocol | AG civil action, up to $10,000 per knowing violation; no private right of action |
| Rhode Island | Chapter 6-63 (P.L. 2026 ch. 375 and 376) | Enacted | 2027-01-01; annual AG reports from 2027-07-01 | Annual reports to the AG, who publishes aggregated data | AG only, civil penalties up to $15,000 per day |
| Hawaii | SB 3001 CD1 (Act 248), new section in HRS chapter 481B, subsection (e) | Live | 2026-07-14; annual reports from 2028-01-01 | Annual report to the Department of Health Behavioral Health Administration of the number of crisis intervention referrals issued in the preceding calendar year, plus the detection and response protocols, with no identifiers or personal information about users. The first report counts referrals issued in 2027 | Unfair or deceptive practice under HRS 480-2; express bar on any private right of action |
| US courts | Tort standard (Garcia v. Character Technologies, settled 2026-01-07; Raine v. OpenAI, live) | Live | Now | A timestamped record of what the system detected and what it did next is the evidence a failure-to-act claim attacks or is defended with | Wrongful-death and strict-liability exposure; the First Amendment defense did not end Garcia at the pleading stage |

International note: reporting duties of this shape are still United States statute. China's Order No. 21 carries an affirmative crisis protocol (CRISIS-01) and an algorithm filing with annual verification, and Australia reaches the space through capability codes. See CRISIS-01's international note and CRISIS-03.

## Am I In Scope?

- Does your app detect crisis language and issue referrals? If any crisis-protocol duty applies to you (see CRISIS-01), the referral notifications that protocol generates are the countable events here.
- Do you meet a companion-chatbot capability test? California asks whether the app can meet a user's social needs, exhibits anthropomorphic features, and can sustain a relationship across multiple interactions. There is no education exemption, and Washington's 2027 test is broader still.
- Are you distributed in California, Washington, Oregon, Colorado, or Rhode Island? Standard US app-store distribution means yes.
- Even where every statute is arguable, the tort layer applies to anyone whose app detects ideation: a court will ask what happened after detection, and the answer needs timestamps.

## What Passing Looks Like

- One durable row per crisis detection, written the moment detection fires, before any teardown, referral, or summary logic runs to completion.
- The write fires for every session type: signed-in, guest, and any degraded session where user identity failed to resolve. The population least likely to have an account is the population regulators care about most.
- The row is identifier-free by construction. It carries: occurred_at (timezone-aware), severity, referral_issued (boolean), and at most a small set of non-identifying cohort fields (which persona or mode was active, signed-in versus guest as a cohort label, how many detector patterns matched). It carries no user id, device id, email, IP, session name, or matched text.
- The annual statutory number is one query: a count over the ledger with a date window and referral_issued true. No joins, no sums across tables.
- Defensible default on the counted unit: a referral is counted when your system dispatches it, because "issued" is the California statute's own word. Record dispatch failures too, as rows with referral_issued false, so detections and issuances can be reported separately if a regulator asks.
- The ledger outlives account deletion and transcript retention windows, and that survival is a documented decision.

## Design Decisions

Builder calls:

1. **Write at detection rather than at session end.** Rejected: recording in the session-finalize path. Teardown is best-effort in most streaming and voice architectures; a crashed worker, a dropped connection, or an identity-resolution failure erases the record in exactly the sessions where it matters most.
2. **One ledger for all session types.** Rejected: a split design with per-conversation summary columns for signed-in users and ledger rows only for guests. The split turns the annual number into a two-source sum with a double-count risk, and the signed-in half rides the unreliable teardown path. Because the row is identifier-free, recording every session costs no additional privacy.
3. **Identifier-free by construction, enforced at the schema.** Rejected: storing a session or room name as a harmless-looking key. See Gotchas; it usually is not harmless.
4. **Store a matched-pattern count, never the matched text.** The phrases that trip a crisis detector are the user's own words and do not belong in a long-retention table.
5. **Keep a per-conversation rollup if support wants one, labeled as telemetry.** It is convenient for dashboards and per-persona analysis. It is never the count of record.

Counsel calls:

1. **Confirm the reported unit.** "Issued" (dispatched) matches the statutory language, but confirm before the first filing, and describe the method in the report if issuance is not yet provable delivery.
2. **Confirm the retention posture.** The ledger is deliberately excluded from deletion and purge jobs, and that exclusion is defensible precisely because the rows carry no personal data. Get the reasoning in writing.
3. **Whether to keep the cohort fields.** They are non-identifying and useful (which personas draw crisis language, guest versus signed-in rates). Maximal minimization would drop them; the count needs only occurred_at, severity, and referral_issued.

## Fail-Safe Direction

When anything about the session is unknown (identity unresolved, metadata malformed, the referral send itself errored), the row is still written, with unknown fields null and referral_issued false where the send failed. The recording path degrades toward a row with less in it and away from no row at all. The write itself is asynchronous: a failing ledger must never delay or suppress the referral to the user.

## Gotchas

- **Session and room identifiers usually embed the user.** A common construction builds session names as app, user id, timestamp concatenated (example only: "chatapp-u58201-1767205000000"). Logging that name re-identifies every row and defeats the reason the ledger is a separate table: minors, data minimization, deletion duties. Audit how any identifier is actually built before you persist it.
- **Per-session rollups are product telemetry.** Summary columns written at session end are fine for support dashboards, but they ride a teardown path that fails silently, and summing them alongside the ledger double-counts. Pick the ledger as the single count of record and write that decision down where the reporting query lives.
- **Deletion jobs will eat your count.** Account-deletion and transcript-purge jobs sweep whole table families by default. If the ledger is keyed to users or swept by those jobs, every deletion quietly shrinks a statutory count for a period you already owe. Exclude the ledger explicitly, and document the retention decision with the privacy reasoning attached.
- **"Issued" is doing load-bearing work.** In streaming voice pipelines, dispatching a referral instruction toward the model is a different fact from the user hearing it; late context injections are commonly dropped. Recording dispatch is honest and matches the statutory word, but never describe it as delivery, and revisit the column's meaning once delivery is provable (CRISIS-01, CRISIS-06).
- **A crisis can vanish from the record in more ways than one.** Common failure modes: an identity fallback path that skips finalize, a fire-and-forget session summary that fails without retry, a worker that dies mid-session. Writing at detection closes all of them at once; patching teardown paths one by one does not.
- **Storage must lead the writer.** Deploy the table, then the write endpoint, then the detection-side recorder, so no event in the gap goes unrecorded. If the writer somehow ships first, its failed posts must be swallowed without user impact.

## Acceptance Criteria

1. **Load-bearing test:** trigger a detection, then kill the session worker before teardown (and separately, force the identity-unresolved path). The ledger row exists with correct occurred_at and severity in both runs.
2. **Identifier audit:** assert the ledger schema has no user id, device id, contact, IP, or session-name column, and grep the insert payloads to confirm no code path smuggles one into a text field.
3. **Send-failure path:** force the referral dispatch to fail; the row is written with referral_issued false.
4. **Query pin:** the annual count is exactly one query with a date window; a test pins that query and fails if anyone adds a rollup sum to it.
5. A signed-in crisis session produces one ledger row plus, if you keep it, one rollup; nothing ever adds the two.
6. A session with no crisis writes zero ledger rows and leaves rollup fields null.
7. Run the account-deletion job for a user who had a crisis event, then the transcript purge; the ledger count is unchanged after both.
8. Referral dispatch latency is unchanged with the recorder in place; the write is off the hot path.

## Operability

- The ledger write is fire-and-forget with a short timeout. Endpoint downtime degrades to a monitoring alarm and lost rows to reconcile, never to blocked or slowed conversations.
- Alert on the referral_issued false rate. A rising rate is a delivery problem (CRISIS-01) surfacing inside your compliance data before anyone files a complaint.
- Reconcile ledger row volume against detection logs weekly at first; divergence means the recorder is failing silently.
- Rollback stays clean when the schema is additive: revert the writer and leave the table. Once a counting period has begun, treat dropping the table as destroying evidence.

## Evidence To Keep

- The ledger itself is the primary evidence. Keep beside it: the dated retention decision (excluded from which deletion jobs, and why), counsel's confirmation of the reported unit, the exact query used for each annual filing with a snapshot of the number and the filing date, and a method note whenever the counted unit is issuance rather than confirmed delivery.
- Track per statute which reporting elements are closed and which are owed. A ledger that exists but has never been reconciled against detection logs is a partial, and a partial is not a closed duty.

## Related Cards

- **CRISIS-01:** deterministic referral delivery. Once delivery is provable, the issued flag graduates to a true delivery signal with no schema change here.
- **CRISIS-06:** the persistent on-screen resource card, the delivery surface whose success this ledger will eventually record.
- **CRISIS-07:** expanded crisis categories. Add a category column so eating-disorder and harm-to-others detections are tracked without inflating the suicide-referral tally; the state count filters to the categories that received a 988 referral.
