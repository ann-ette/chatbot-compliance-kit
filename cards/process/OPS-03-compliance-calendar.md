# OPS-03: The Compliance Calendar

**Duty:** keep one calendar of every date that binds your product, owned by a named person, plus a monthly watch on the items that are still moving.
**Applies when:** any statute, platform rule, or voluntary instrument with a date on it applies to your app. If more than one card in this deck applies to you, this one does.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Why This Exists

No statute orders you to keep a calendar. Every statute assumes you did: an effective date is a deadline your build plan inherits whether you wrote it down or not. The current slate is a stack of them. A wave of chatbot laws went live across 2025 and 2026 (on 2026-01-01, California SB 243 with a private right of action from $1,000 per violation, New Hampshire HB 143 enforced by the attorney general alone after a 90-day cure, and Texas HB 149; Tennessee SB 1580 and Connecticut's CTDPA amendments on 2026-07-01; the amended COPPA rule fully binding 2026-04-22; South Korea's AI Framework Act 2026-01-22; Brazil's Digital ECA fully enforceable 2026-03-17; Australia's age-restricted material codes 2026-03-09). EU AI Act Article 50 has applied since 2026-08-02, with a transitional window for machine-readable marking that closes 2026-12-02. A second wave lands 2027-01-01 (Oregon SB 1546, Washington HB 2225, Connecticut PA 26-15, Colorado HB 26-1263, Alabama's app store act, Vermont's age-appropriate design code, California AB 1043, and Section 1 of California SB 1119, which deletes SB 243's known-minor duties in Section 22602(c)) and a third on 2027-07-01 (Georgia SB 540, Idaho SB 1297, Iowa SF 2417, Nebraska LB 525, the child-safety duties in Sections 21812 to 21813 of SB 1119's Chapter 11.6, plus the start of SB 243's annual referral reporting), with stragglers in between such as Utah's app store act on 2027-05-06. Whether you ship a study coach, a fictional companion, or a branded support agent, the same waves land on the same days. This card is the pattern for not being surprised by any of them.

## Am I In Scope?

- Does any statute with a future effective date name a capability your app has? Check the enacted 2027 waves against your feature set, this year.
- Do you owe any recurring report: annual crisis-referral counts, attorney-general protocol reports, annual disclosures, periodic DPIA reviews?
- Does any platform rule carry a mandate date? Apple's age-rating questionnaire has been mandatory since January 31, 2026; store policy changes ship with effective dates too.
- Could a pending bill change your duties inside a year? Bills that have passed both chambers can become effective dates on a signature.

If any answer is yes, you need the calendar. In practice every app this deck applies to answers yes to several.

## What Passing Looks Like

One artifact, versioned, with a named owner, holding five classes of dates:

1. **Statute effective dates.** The live wave you are already inside, and the enacted January 2027 and July 2027 waves that gate work you have not started. An enacted statute with a future date belongs on the calendar the day it is signed.
2. **Transitional windows.** Distinct from effective dates: the duty is live but a compliance path stays open until the window closes. Article 50(2)'s machine-readable marking transition, closing December 2, 2026 for systems already on the market, is the canonical example. The window's close date is the real deadline.
3. **Platform deadlines.** Questionnaire mandates, policy effective dates, declared-age and data-safety form deadlines. These bind as hard as statutes because the enforcement (blocked updates, removal) is faster.
4. **Recurring report due dates.** SB 243's annual referral counts to California's Office of Suicide Prevention begin July 1, 2027; Colorado adds attorney-general protocol reports; DPIA reviews recur. Each of these gets two entries: the due date and the date the counted period begins. See Gotchas for why.
5. **Voluntary-instrument deadlines.** Code-of-practice signature windows and similar opt-in instruments. Declining is a legitimate outcome; missing the window unknowingly is a decision made by accident.

Each entry carries: jurisdiction, instrument, the date, what the date does (duty begins, window closes, report due, period starts), a link to the primary source, the date you last verified it, and the build or card it gates.

The monthly watch covers the items that are not dates yet:

- **Bills passed but unsigned.** A bill through both chambers is one signature from an effective date. Track the signature deadline itself where the jurisdiction has one.
- **Contested enforcement.** Stays, injunctions, and remands turn live duties off and back on. An enjoined statute can revive with its original effective date intact.
- **Rulemaking in progress.** Enabling acts delegate the operative detail to regulators; the rulemaking docket tells you when the real requirements arrive.

The calendar also orders your queue. Three sequencing rules fall out of it:

- **Live private-right-of-action duties first.** Each carries per-violation statutory damages and affected users can bring the claim directly, so exposure scales with your install base from day one.
- **Cheapest live duties next.** A page of copy that closes a live private-right-of-action duty outranks a quarter-long build against a 2027 date. Cost-to-close divided by liveness beats severity alone.
- **One build, many statutes.** When several statutes regulate the same behavior at different strictness, build the strictest version once and parameterize the difference: the disclosure cadence, the usage threshold, the age cutoff. The calendar shows you the group because their dates cluster.

## Design Decisions

Builder calls:

1. **One artifact.** Rejected: per-team tracking, dates living inside individual duty documents, and dates living in one person's head. Distributed dates drift independently and nobody notices the gap until the due date does. Every duty document may repeat its dates, but the calendar is the source they trace to.
2. **Track enacted and in force as separate states.** An enacted statute binds nobody yet and still gates your roadmap. A calendar that only lists live duties tells you what you already missed; the enacted layer is the part that buys you runway.
3. **Record date conflicts instead of resolving them silently.** When two secondary sources disagree on an effective date, the calendar carries both dates, marked as a conflict, with the earlier one governing until the chaptered statute text settles it. Rejected: picking the friendlier date, which converts a research gap into a missed deadline.
4. **The owner is a person.** Rejected: "the team owns it." A calendar without a named owner is tribal knowledge with formatting, and it decays at exactly the speed people change roles.

Counsel calls:

5. **Which contested items matter to you.** Whether a stayed statute is likely to revive, whether a passed-but-unsigned bill reaches your product shape, and what a remand preserved are litigation-reading questions. The watch list surfaces them; counsel prices them. Route these through the single engagement described in OPS-01.

## Fail-Safe Direction

When a date is uncertain, conflicting, or unverified, the calendar carries the earliest plausible date until primary text resolves it. Planning against a date that turns out later costs you slack; planning against a date that turns out earlier costs you a violation. Uncertainty resolves to the earliest plausible date.

## Gotchas

- **Secondary sources conflict on effective dates, routinely.** Louisiana's app store accountability act circulated with both a 2026 and a 2027 effective date in otherwise reliable trackers. The chaptered statute text is the arbiter; until you have read it, the calendar shows the conflict and the earlier date governs. Legislative replacement bills are the usual cause: the date moved between versions and half the summaries never caught up. Louisiana resolved this way, with the replacement bill HB 977 settling the date at July 1, 2027 and deliberately delaying the earlier one.
- **Enacted and in force are different states, and the words get used loosely.** "Enacted" means signed; "in force" means the duties bind. A tracker that says a law "took effect" may mean either. The calendar records both dates per instrument, because the gap between them is your build window.
- **Recurring reports count periods that begin before the report is due.** An annual referral count due in July 2027 counts events from a period that starts well before that. If you begin counting when the report comes due, the first report is unfileable. The period-start date is the operative deadline; the due date is just when the gap becomes visible.
- **A missed date compounds silently.** Nothing fires on the day a duty goes live. The exposure accrues per violation, per user, per day, discovered months later during a store review, a demand letter, or diligence. This is the whole argument for one owned artifact: a distributed date can be missed by everyone at once, each assuming another team had it.
- **Transitional windows invert the usual urgency.** The statute is live, so it drops off naive "upcoming effective dates" views, but the cheap compliance path expires with the window. Treat window closes as first-class deadlines or they become the dates you miss while technically compliant.
- **Waves have stragglers.** January 1 and July 1 catch most statutes, and then one lands on May 6. Never assume the wave dates are the only dates; enter each instrument's own date.

## Acceptance Criteria

1. **Trace check (load-bearing).** Every date named anywhere in your compliance documentation traces to a calendar entry, and every calendar entry names the build or duty it gates. A diff between the docs and the calendar finds no orphan dates in either direction.
2. Every entry links a primary source (chaptered text, regulator page, platform policy) and carries a verification date. An entry sourced only to a news summary or a tracker fails.
3. The watch has a dated last-run stamp, and a run older than the staleness threshold in Operability fails the check.
4. Conflicting dates render as conflicts: both dates visible, earlier one governing, resolution recorded when the primary text settles it.
5. Every recurring report has two entries, period start and due date, and the period-start entry gates a build (the counting mechanism), so counting starts on time.
6. A dry run of the sequencing rules against the calendar reproduces your actual queue order, or the divergence is a recorded decision.

## Operability

The tunable levers live here. Defaults are stated; adjust them deliberately and record the change.

- **Watch cadence.** Monthly by default. Tighten it in the run-up to a wave, when passed-but-unsigned bills, contested enforcement, and rulemaking move fastest.
- **Staleness threshold.** 40 days by default. A watch run older than the threshold fails the acceptance check.
- **Adding and retiring entries.** The owner adds entries. Retirement follows the geo-decision register per OPS-04: exiting a market retires its dates, entering one imports them.

## Evidence To Keep

- The calendar itself, under version control, so the state of your knowledge on any past date is reconstructable.
- Dated notes from each monthly watch run: what moved, what did not, what was added.
- Conflict records: both dates, the sources, the resolution, and the primary text that settled it.
- The sequencing decisions the calendar produced, with dates, so the queue order is defensible as deliberate.
- Verification stamps per entry. An unverified date is a rumor with a reminder attached.

## Related Cards

- **OPS-01:** the watch list feeds contested-scope questions into the single counsel engagement; the engagement's answers come back as calendar updates.
- **OPS-02:** docs-match-ship needs to know when the docs must change; the calendar supplies the when.
- **OPS-04:** the geo-decision register adds or removes whole calendar rows; exiting a market retires its dates, entering one imports them.
- **DISC-05:** machine-readable marking rides the Article 50(2) transitional window, this card's canonical example of a window close as the real deadline.
