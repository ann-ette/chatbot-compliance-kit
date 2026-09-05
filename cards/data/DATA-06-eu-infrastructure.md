# DATA-06: EU Infrastructure Or A Documented Exit

**Duty:** if EU residents can use your app, stand up the GDPR infrastructure set (a DPA with every processor, an appointed EU representative, a DPIA, a children's-consent gate, and a lawful transfer mechanism per vendor), or exit the EU market and record that decision.
**Applies when:** your app appears on EU or EEA storefronts, or otherwise regularly serves EU residents, and your company is established outside the EU. Worldwide store distribution is the default on both Apple and Google, so most teams are in scope without ever having decided to be.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| EU / EEA | GDPR Article 28 | Live | 2018-05-25 | A signed data processing agreement with every processor that touches personal data on your behalf | Article 83(4) lower tier: up to EUR 10M or 2% of worldwide turnover |
| EU / EEA | GDPR Article 27 | Live | 2018-05-25 | A non-EU controller regularly processing EU residents' data appoints an EU representative, named on its privacy surfaces. A commodity service, roughly EUR 1-3K per year | Same lower tier, EUR 10M or 2% |
| EU / EEA | GDPR Article 35 | Live | 2018-05-25 | A data protection impact assessment before high-risk processing. Minors plus voice data plus novel AI is a textbook mandatory-DPIA profile | Same lower tier, EUR 10M or 2% |
| EU / EEA | GDPR Article 8 | Live | 2018-05-25 | Parental consent below the member-state digital-consent age. Member states set it between 13 and 16; 16 is the conservative single threshold | Same lower tier, EUR 10M or 2% |
| EU / EEA | GDPR Chapter V | Live | 2018-05-25 | A lawful transfer mechanism for each vendor receiving EU data outside the EU: a verified Data Privacy Framework registration or attached SCCs | Top-tier fines plus transfer suspension orders |

## Am I In Scope?

- Can an EU resident install and use your app today? A worldwide storefront listing means yes. This is the gating question, and it is a decision, so make it one: DATA-06 splits into two postures depending on the answer, and OPS-04 is where the answer gets recorded.
- Is your company established outside the EU? Then Article 27 attaches once your processing of EU residents' data is regular rather than occasional. An app on EU storefronts with recurring EU users is regular.
- Does your pipeline touch a high-risk profile: minors in the audience, voice or biometric-adjacent data, novel AI processing of behavior or conversation? Any one of these argues for a DPIA; a conversational app for a general audience that processes speech usually stacks all three.
- Do any of your processors sit outside the EU, including you? Then Chapter V applies per vendor.
- IP-blocking EU traffic while the storefront listing stands does not take you out of scope. The listing is the offer.

## What Passing Looks Like

Two postures pass. Pick one deliberately.

**Posture A, you stay on EU storefronts.** Four artifacts plus a per-vendor transfer record:

1. **A signed DPA with every processor.** Enumerate the processors from your live pipeline (code and configuration, never memory): model providers, speech vendors, storage, hosting, PDF or report generators, analytics. The major vendors publish standard DPAs, often incorporated by reference in their business terms; signing those is an afternoon. The small vendors are the real work: chase them directly and record every outcome. When a vendor cannot produce a DPA, the passing state is a documented risk decision that names what data that vendor sees and why you accept or mitigate it, made and dated.
2. **The Article 27 representative,** engaged and named with contact details on your privacy policy and any security or trust page. The appointment alone does not pass; the naming is the point, because users and supervisory authorities must be able to reach them.
3. **The DPIA,** written against your real pipeline map: every processor, what each one receives, retention at each hop. Dated, signed off, and reopened whenever the pipeline changes.
4. **An age-16 consent gate for EU users, ahead of your consent flow.** Article 8 puts the member-state threshold between 13 and 16; a single gate keyed to 16 covers every member state without a per-country table. Below the gate, route to a parental-consent path. This rides the AGE-01 age gate and the AGE-07 parental-consent build; the DATA-06 requirement is only the ordering: the age question resolves before the consent flow that establishes your lawful basis.

Plus, for each vendor receiving EU data outside the EU: a dated verification of their Data Privacy Framework status, or attached SCCs. Recorded per vendor in the same register as the DPA status.

**Posture B, you exit.** Remove the EU and EEA storefront listings and record the decision, the date, and the reasoning in your geo-decision register (OPS-04). The removal is the exit; a recorded decision with the listings still live passes nothing, and an IP block with the listings still live passes nothing. Residual EU users who installed before the removal are a real question for counsel; the register entry should say what you decided about them.

## Design Decisions

Builder calls:

1. **Gate the whole workstream on the geo decision, decided first.** A market you exit needs none of this infrastructure, and the Article 27 representative is an annual recurring cost. Deciding the market after buying the infrastructure wastes the spend; deciding it first makes every following step either mandatory or moot. Rejected: starting the DPA sprint "because it is good hygiene anyway" while the EU question floats. Most of it is good hygiene, but the representative and the DPIA are EU-specific spend.
2. **One subprocessor register as the single source of truth,** carrying per vendor: what data it sees, DPA status with date, transfer mechanism with verification date, and any risk decision. Public subprocessor page and internal tracker both derive from it, and a vendor swap updates the register in the same change that ships the swap. Rejected: a tracker updated on its own cadence. Trackers on their own cadence go stale, and a stale tracker is worse than none because it answers audits wrongly with confidence.
3. **A single age-16 threshold for the EU gate.** Rejected: a per-member-state table of 13 to 16. The table buys back a slice of 13-to-15-year-olds in some markets at the cost of maintaining member-state law forever; take that trade only if that cohort is your market, and then with counsel.
4. **Record the unanswerable as a finding.** If nobody on the team can answer "do we have a DPA with X" for a vendor in your live pipeline, that is the gap; write it into the register as open, dated, and owned. Rejected: leaving the row blank until someone finds the paperwork. Blank rows read as "pending" forever.

Counsel calls:

5. **The transfer mechanism per vendor** where DPF status is absent or ambiguous, and whether your SCCs need supplementary measures.
6. **DPIA sign-off,** especially, if your pipeline includes minors' voice data, the necessity-and-proportionality section.
7. **The exit posture's residual-user question:** what you owe EU users who installed before a storefront removal.

## Fail-Safe Direction

Unknown counts as a gap, never as compliance: a vendor with unverifiable DPA or transfer status gets a register row recording it as an open risk. On the user side, the gate inherits AGE-01's direction: an unknown or unverifiable region gets the stricter EU path, and an unknown age falls below the threshold.

## Gotchas

- **The classic staleness mode: infrastructure migrates and the tracker keeps the old vendor.** A common failure: storage moves to a new provider during a performance push, the code and the invoices change, and the public subprocessor list still names the old vendor a quarter later. Now the DPA you hold is with a company no longer in the pipeline and the company in the pipeline has no row. The fix is structural (Design Decision 2): the register updates in the change that ships the swap, and the register audit in Acceptance Criteria catches what slips.
- **The unanswerable question is itself the finding.** Teams treat "we are not sure if we have a DPA with X" as a research task that never completes. Book it as an open compliance gap the day it is asked.
- **An IP block feels like an exit and is not one.** GDPR scope follows the offering of services; while the EU storefront listing stands, you are offering. The exit that holds up is listing removal plus the recorded decision.
- **The representative you never named.** Engaging an Article 27 service and stopping there misses the operative half; the name and contact details go on the privacy surfaces, and a renewal lapse takes them off truthfully or leaves them up wrongly. Calendar the renewal (OPS-03).
- **A DPIA against the architecture diagram instead of the pipeline.** The diagram omits the analytics SDK, the crash reporter, and the PDF vendor that receives display names. Build the pipeline map from code and configuration, then write the DPIA against that.
- **The DPA sprint is paperwork with one engineering tail.** Signing documents changes no behavior, but what you learn while signing often does: a vendor's DPA may reveal retention you then owe deletion propagation for (DATA-02), or a data category you never disclosed (DATA-01).

## Acceptance Criteria

1. **Register audit (load-bearing).** Enumerate every external service in the live pipeline from code and configuration. For each, the register shows a signed DPA with date, or a dated risk decision naming what data the vendor sees. A pipeline vendor with no register row fails; a register row with no status fails.
2. Per-vendor transfer check: each non-EU vendor's row carries a DPF verification date or an SCC attachment. Unknown fails.
3. Fresh-install flow as an EU user hits the age gate before the consent flow; an entered age below 16 routes to the parental-consent path and never reaches the consent modal.
4. The Article 27 representative's name and contact details render on the privacy policy and any security or trust page; automate the check for repo-hosted surfaces, checklist the rest.
5. The DPIA exists, is dated, and its pipeline section matches the current register vendor-for-vendor; a register change with an older DPIA date flags the DPIA for reopening.
6. Exit posture only: the geo-decision register entry exists and the EU/EEA listings are actually removed; the test is that the two agree, and a recorded exit with a live listing fails.

## Operability

There is no kill switch; the runtime surface is the age gate, which belongs to AGE-01 and carries its off-switch rules. The operational events here are vendor changes (which reopen the register, the transfer check, and possibly the DPIA), the representative's annual renewal (calendar it, OPS-03), and a posture change in either direction. An exit is operationally simple: listing removal is store metadata, effective on the next listing save, with the register entry written the same day. A re-entry is the expensive direction, because it re-owes all four artifacts before the listing goes back up.

## Evidence To Keep

- The subprocessor register itself: per vendor, data seen, DPA status and date, transfer mechanism and verification date, risk decisions. This is the single artifact most of this card's proof lives in.
- The signed DPAs, archived, with dates.
- The written risk decision for any vendor without a DPA: what data it sees, who accepted the risk, when.
- The Article 27 engagement contract, renewal dates, and dated screenshots of the privacy surfaces naming the representative.
- The DPIA, dated and versioned, with the trigger list for reopening it.
- The geo-decision register entry if you exited, plus a dated screenshot showing the listings removed.
- An element ledger: this duty has five statute elements (Articles 28, 27, 35, 8, Chapter V). Track which are closed and which remain owed; never call the GDPR layer closed on a partial.

## Related Cards

- **DATA-01:** the consent surfaces the age gate sits ahead of; what a DPA chase reveals about vendor data flows feeds the same provider list.
- **DATA-02:** Article 28 processor terms are where deletion-propagation duties live; the register built here names every vendor deletion must reach.
- **AGE-07:** the parental-consent build the under-16 path routes into; member-state variations, including Italy's under-14 rule, live there.
- **OPS-04:** the geo-decision register where the stay-or-exit call is recorded; this card's posture split is that register's EU row.
