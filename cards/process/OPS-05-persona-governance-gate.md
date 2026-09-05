# OPS-05: The Persona Governance Gate

**Duty:** run a standing legal screen before any new persona or character ships, and block the ship until every screen passes.
**Applies when:** your app ships named personas or characters and the roster can grow after launch. The real-person screens bind hardest when a persona portrays a real person, living or dead; two screens apply to every persona, including fully fictional ones.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California (US) | Civil Code Section 3344.1 (post-mortem right of publicity) | Live | Long-standing | Consent for commercial use of a deceased personality's name, likeness, or voice for 70 years after death | Private civil action for damages and profits, $750 base |
| California (US) | AB 1836 (Stats. 2024, Ch. 258; digital replicas of deceased personalities) | Live | 2025-01-01 | Estate consent for digital replicas of a deceased personality, with enumerated exemptions; the exemption analysis is per figure | Statutory minimum of $10,000 per violation |
| New York (US) | Civil Rights Law Section 50-f | Live | 2021-05-29. **Confidence: the effective date was not sourced at the last pass, and the state senate's page carries a 2025-12-19 revision stamp, so the section may have been amended in December 2025; read it directly** | Post-mortem publicity and digital-replica rights for personalities domiciled in New York at death, for a 40-year term; damages the greater of $2,000 or compensatory plus profits | Private civil action |
| Tennessee (US) | ELVIS Act, Public Chapter 588, amending the Personal Rights Protection Act | Live | 2024-07-01 | Adds voice to the protected attributes, with a 10-year post-mortem right. A cloned or imitated voice is actionable on its own | Private civil action |
| US (federal) | Lanham Act Section 43(a) (false endorsement) | Live | Long-standing | No use of a name or persona that falsely implies endorsement or affiliation; estates keep trademark registrations and these claims after publicity rights expire | Federal civil action: injunctions, damages |
| US (federal) | NO FAKES Act, S.4591 (2026) | Pending | Reported 2026-06-24, Senate Calendar No. 446, 15 cosponsors. S.1367 (2025) never moved past referral; cite the 2026 bill | Would federalize digital-replica rights, with affirmative preemption of state voice and likeness law (carve-outs apply); a figure cleared under today's state map may need a fresh answer if it passes | n/a while pending |

This card is a process pattern as much as a statute response: the point is that a roster verified clear today says nothing about the figure you add next month. The gate is the standing control; a one-time clearance audit covers only the roster you had on audit day.

## Am I In Scope?

- Does your product ship named personas, characters, or agents, and can the roster grow after launch? If yes, the gate applies, whatever the product shape: historical tutor, celebrity-style coach, branded spokesperson agent, fictional companion cast.
- Do any personas portray a real person? Living or dead both count, and the screens differ (dead raises post-mortem publicity and replica analysis; living raises false endorsement and, for private people, a roster ban).
- A fully fictional roster still passes through the gate: the name screen and the two roster bans below apply to every persona regardless of biography.

## What Passing Looks Like

A checklist that runs before each new persona ships, with a dated, recorded pass per figure. If your product ships personas portraying real people, the pass has four real-person screens:

1. **Post-mortem publicity screen.** If the figure died within the last 70 years, do the full analysis. State terms differ wildly: California's statutory term is 70 years, New Jersey's common-law right ran 50 years in the case that resolved Einstein's rights (Hebrew Univ. of Jerusalem v. General Motors, applying New Jersey law), and New York's Section 50-f attaches only to New York-domiciled deaths on or after 2021-05-29. Domicile at death often picks the governing state, so a figure can be clear under one state's analysis and actionable under another's. Recent statutes add digital-replica rights on top of classic publicity rights, with statutory minimums.
2. **Trademark and false-endorsement screen on the name.** Publicity rights expire on a clock; trademark rights renew for as long as the estate keeps using the mark, and Lanham false-endorsement claims survive alongside them. Some estates license aggressively, Elvis Presley Enterprises being a canonical example. A publicity-clear figure can still be a trademark problem.
3. **Per-figure exemption memo.** Write down which carve-out you rely on (historical, biographical, expressive use, or a statute's enumerated exemptions) while the reasoning is fresh. Carve-out reasoning is figure-specific: the render style, the product framing, and the estate's posture all feed it.
4. **Federal digital-replica bill status check at add time.** Pending bills such as the NO FAKES Act would federalize replica rights, so the answer to "is this figure clear" is time-stamped. Record the bill status on the date you ran the screen.

Two screens apply to every persona, real or fictional:

5. **No mental-health-provider identities.** This is CRISIS-10's roster rule enforced at the gate: therapy-representation statutes make the identity itself the violation, so a persona whose character is a therapist, counselor, or psychiatrist does not ship.
6. **No persona simulating a real living private person.** Public figures get the screens above; private people get a flat ban.

Run the gate on the name itself even when the biography is fictional. A fictional persona with a confusingly real name inherits real-person problems.

## Design Decisions

Builder calls:

1. **Gate at the pipeline, with a blocking artifact.** Make the gate-pass record a required field in whatever manifest or config defines a persona, so an ungated persona fails the build or the release checklist. Rejected: a calendar-driven periodic roster audit as the primary control. It clears the roster you had on audit day and says nothing about the persona added the week after; keep periodic review as a supplement for law changes, covered below.
2. **Screen at concept stage, before art and voice work.** A clearance problem discovered after you have commissioned a photoreal render and a voice model is expensive to unwind, and the sunk cost pressures the analysis. Rejected: screening at ship time, when the figure is already built and announced.
3. **One memo per figure, written at add time.** Rejected: one roster-wide memo. Carve-out reasoning differs per figure, and a roster memo goes stale silently as the roster grows around it.

Counsel calls:

4. **The exemption analysis itself.** Which carve-out applies, whether the render style changes the answer, whether the estate's licensing posture makes a license the cheaper path. The gate's job is to force the question to counsel per figure and to record the answer; picking the answer belongs to counsel. Batch these into your standing counsel engagement (OPS-01) so each new figure is an incremental question on established facts.

## Fail-Safe Direction

Unknown resolves to blocked. A figure whose death date, domicile at death, estate posture, or governing-bill status cannot be established does not ship until it can. The gate fails closed because the downside of a wrong ship is statutory damages per violation plus an injunction against a character you have already built, marketed, and sold.

## Gotchas

- **The deepfake-labeling overlap.** The photoreal renders of real people that make this gate heaviest are exactly where deepfake-labeling duties (DISC-04) bind hardest; the EU AI Act's Article 50(4) treats photoreal video of a real deceased person as the textbook labeling case. Clearing publicity rights clears nothing on the labeling side. Run both before ship.
- **The name is a separate attack surface.** A fictional persona named, say, "Warren Bufford, legendary investor" (invented example) carries false-endorsement exposure with zero biography attached. The name screen runs on every persona.
- **Two clocks, two expirations.** Publicity rights age out; trademarks renew indefinitely with use. A figure who "aged out" of a state's post-mortem term has passed one screen of four.
- **Cleared is a dated status.** A pending federal bill, a new state replica statute, or a term change can re-open a figure you cleared last year. The add-time status check plus a re-screen trigger on your compliance calendar (OPS-03) covers the drift.
- **A common failure:** the launch roster gets a careful one-time clearance, the process is never written down, and the first post-launch persona ships on vibes because the person who did the original analysis has moved on. The gate exists so the control survives the people.
- **The memo trail is the evidence.** An exemption you cannot show you analyzed reads as an exemption you discovered after the demand letter arrived.

## Acceptance Criteria

1. **Ungated personas cannot ship (load-bearing).** Add a persona definition with no gate-pass record; the build or release pipeline fails. This is the test that proves the gate is a control rather than a document.
2. Every real-person persona has a dated memo answering all four real-person screens, with sources.
3. Both roster bans are recorded as checked for every persona, including fictional ones.
4. The name screen ran on every persona, including those with fictional biographies.
5. The federal bill status check carries a date stamp per figure.
6. A re-screen trigger exists: a change in replica-rights law re-opens every affected pass, and the trigger lives on the compliance calendar rather than in someone's memory.

## Operability

The gate is process, so the operational events are law changes and team changes. When a pending replica bill passes or a new state statute lands, the calendar trigger re-opens the affected passes; treat the re-screen like a new-figure screen with the old memo as input. Write the gate into the persona pipeline documentation with a named owner so it survives turnover; a checklist that lives in one person's head fails silently the day they leave.

## Evidence To Keep

- The per-figure memo: screens run, dates, sources consulted, the carve-out relied on, and counsel input where there was any.
- The gate-pass record attached to each persona's manifest entry.
- A dated bill-status snapshot for each add-time check.
- The re-screen log: which law change fired it, which figures were re-opened, and each outcome.
- A roster ledger mapping every live persona to the law snapshot it was cleared under; never call the roster clear on a partial.

## Related Cards

- **CRISIS-10:** the mental-health-provider roster ban is defined there and enforced here; the gate is where it actually runs.
- **DISC-04:** deepfake labeling binds hardest on the same photoreal real-person renders this gate screens; clear both before a figure ships.
- **OPS-01:** the per-figure exemption memo rides the single standing counsel engagement; batch new-figure questions into it.
- **OPS-03:** the compliance calendar carries the re-screen trigger for pending replica bills and new state statutes.
