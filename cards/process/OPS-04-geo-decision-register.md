# OPS-04: The Geo-Decision Register

**Duty:** keep one page that records, per market with a special chatbot regime, whether you ship there, which controls that market requires, the block-versus-build decision, the date, and the owner.
**Applies when:** your app is distributed through the Apple App Store or Google Play, where availability defaults to worldwide unless someone deliberately narrows it.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Why This Exists

No statute orders you to keep this page. The regimes it tracks do the ordering: the EU AI Act and GDPR, the UK Online Safety Act extension, Australia's eSafety codes, Italy's AI law, Brazil's Digital ECA, China's Interim Measures for Anthropomorphic AI Interaction Services, South Korea's AI Framework Act. The register is the process artifact that proves each of those regimes got a decision. Its power is that a recorded do-not-ship decision is itself a compliance artifact: it converts "we never thought about that market's rules" into "considered, decided, dated, and owned," which is a different posture entirely when a statutory notice arrives. Australia's eSafety Commissioner sent transparency notices to four AI companion providers on 2025-10-23 and published findings, and the responses went both ways: one provider withdrew and geo-blocked Australia, another built age assurance for Australian users. Either answer can be right. An undocumented answer is the one that fails.

## Am I In Scope?

- Do you distribute through either major app store? Then you have a territory list on each console, and unless someone edited it, that list says worldwide. Worldwide by default is a decision someone else made for you.
- Does any market on that list run a special chatbot regime? As of the verification date the minimum set is EU/EEA, UK, Australia, Italy, Brazil, China, South Korea, and Vietnam, plus any market you deliberately avoid. Singapore, Malaysia, Indonesia, New Zealand and Taiwan each carry a live instrument that can reach a chatbot through age assurance, child protection or store-layer duties without naming the category, and a row for each costs little.
- Capability matters more than intent. A historical tutor whose model can describe battlefield violence in detail, or a fictional companion with an adult content tier, can trip Australia's capability test even when the intended content is tame. A branded customer agent with no persona layer still meets South Korea's generative-AI notice duty. Scope questions per market live on the cards this register points to; the register records the answers.

## What Passing Looks Like

- **First, pull the actual territory lists from both store consoles.** The register starts from reality, and reality lives in App Store Connect and Play Console, never in what the team remembers choosing. If the repo and the release notes are silent on territories, assume worldwide until the export says otherwise.
- One page. One row per special-regime market. Each row carries:
  1. The decision: ship, do not ship, or undecided with a decide-by date.
  2. The controls that market requires (by card ID where one exists).
  3. The block-versus-build rationale in a sentence or two.
  4. The decision date.
  5. The owner, a named person.
  6. The review trigger: the regime event or date that reopens the row, mirrored in the OPS-03 calendar.
- Markets you deliberately avoid get rows with the same fields. The do-not-ship row is the register's highest-value entry.
- Starter rows, statute facts as verified:

| Market | Regime | Status | What It Requires | Teeth |
|---|---|---|---|---|
| EU/EEA | EU AI Act Article 50; Regulation (EU) 2026/1744; GDPR baseline; DSA | Article 50 live since 2026-08-02, with the 50(2) marking transition to 2026-12-02; GDPR live | AI notice at first interaction, machine-readable marking of synthetic audio, image, video and text; GDPR children's consent (default 16, Article 8), EU representative (Article 27), DPIA (Article 35). The first AI chatbot service was designated under the DSA on 2026-08-31. Extraterritorial: a worldwide store listing places you on the EU market | AI Act up to EUR 15M or 3% worldwide turnover; GDPR Articles 8, 27 and 35 sit in the Article 83(4) lower tier at EUR 10M or 2%; the EUR 20M or 4% ceiling is the top tier |
| UK | Online Safety Act 2023, as extended 2026-04-29 by the Crime and Policing Act 2026 (Section 248, inserting OSA Section 216A) and the Children's Wellbeing and Schools Act 2026 (Sections 70 to 72) | Live for named configurations since Ofcom's 2024-11-08 statement; the Section 216A power to extend duties to any AI service is in force, with the first regulations expected to be laid before end 2026 and in force spring 2027 | Out of scope for single-player chat with no user-to-user sharing and no pornographic capability. In scope now if users can share bot output with other users, if users can create chatbots offered to others, if the tool searches more than one site or database, or if the model can generate pornographic material (Part 5, highly effective age assurance). **Confidence: medium-high on the Ofcom position**, which was read from a verbatim republication because ofcom.org.uk refuses automated retrieval; the two Acts are primary-sourced | The greater of £18 million and 10% of qualifying worldwide revenue |
| Australia | eSafety Age-Restricted Material Codes (six codes; an AI companion sits under Designated Internet Services) | Live 2026-03-09 | Capability test: if the model can generate self-harm, violence, or sexual material, 18+ age assurance or constrained generation. The Social Media Minimum Age regime (Online Safety Act Part 4A, from 2025-12-10) lists no AI companion service in scope; a one-to-one companion is probably outside it, and a companion with user-to-user features is not obviously outside | Up to A$49.5M for breach of a direction; up to A$825,000 per day for failing to answer a transparency notice |
| Italy | AI Law 132/2025 Article 4(4) | Live 2025-10-10 | Parental consent for under-14 access to AI | Garante and AgID; ACN conducts market surveillance (secondary) |
| Brazil | Digital ECA, Lei 15.211, with Decreto 12.880/2026 | Fully enforceable 2026-03-17 | Effective age verification, self-declaration insufficient for 18-plus content; parental linkage for users up to 16; a legal representative in Brazil. Decreto 12.880 art. 11 reaches language models and conversational agents by name: transparency about synthetic character, no behavioural manipulation of minors, algorithmic risk assessment | ANPD, up to 10% of the economic group's Brazilian revenue, capped at R$50,000,000 per infraction |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, plus the CAC Labelling Measures and the safety-assessment filing | Live 2026-07-15 | Many teams record a do-not-ship decision here; the rules then impose nothing, and the row proves the exclusion was chosen. Staying means a minors mode, a two-hour use reminder for all users, an affirmative crisis protocol with guardian contact, Article 16 data duties, and a filing whose launch trigger catches a developer of any size | n/a if excluded; otherwise a suspension order and the filing chokepoint |
| South Korea | AI Framework Act (Act No. 20676) | Live 2026-01-22; fines suspended for at least a year under an MSIT grace period | Generative-AI notice and output labeling; at least one human-facing notice is required even on the machine-readable route, so it rides the EU disclosure build with that addition (DISC-05) | Fines to around KRW 30M, suspended during the grace period |
| Vietnam | Law on Artificial Intelligence, No. 134/2025/QH15 | Live 2026-03-01; legacy systems by 2027-03-01 | Users notified when interacting with an AI system; machine-readable marks on AI-generated audio, image and video; no systematic manipulation of perception and behaviour, no exploiting children's vulnerabilities. Companion apps are absent from the 2026-08-15 high-risk list, so presumptively medium-risk. Under-16 accounts need guardian registration (Decree 147/2024) | Penalties not read at last verification |

## Design Decisions

Builder calls:

1. **Start from the console export, never from memory.** Rejected: drafting rows from what the team believes availability is. The stores default to worldwide, teams forget that, and a register built on the wrong baseline documents decisions about markets you are not actually in while missing the ones you are.
2. **Record build decisions, and the reasoning behind them, alongside blocks.** Rejected: treating the register as a blocklist. Markets where you stay and build (a capability-test market like Australia, parental-consent markets like Italy and Brazil) get rows naming the controls that staying requires, so "we ship there" is a decision with an owner rather than a default nobody chose. See AGE-06 and AGE-07 for those builds.
3. **One register owner plus a named owner per row.** An unowned register rots: territory lists drift, regimes change, and eighteen months later nobody knows whether the China row reflects a decision or an accident. Rejected: team ownership, which in practice means nobody re-pulls the exports.
4. **Keep watch rows for regimes not yet in scope.** The UK row exists today with decision "ship, monitoring" and a review trigger on the regulations under a 2026 UK statute extending the Online Safety Act to chatbots (name and timing to confirm at the statute pass). Rejected: adding a row only when a law goes live. The row's review trigger is the mechanism that catches the change; a missing row has no trigger.

Counsel calls:

5. **Block-versus-build economics on any revenue market.** Whether a market's revenue justifies its compliance build is partly legal-exposure math, and it belongs in the single counsel engagement (OPS-01) so the same facts get analyzed once.
6. **The EU row gates other duties.** Staying on EU storefronts makes the Article 27 representative and the Article 35 DPIA mandatory; a documented EU withdrawal makes both moot. Decide the row before spending on either build. See DATA-06.

## Fail-Safe Direction

An unexamined market fails toward a row, never toward silence. Any special-regime market without a decision gets a row marked undecided with a decide-by date, and until it is decided you treat the regime as applying. The failure mode this card removes is absence: a market with no row is unmanaged exposure wearing a worldwide default.

## Gotchas

- **IP-blocking a market whose storefront listing remains does not exit the regime.** GDPR scope survives IP blocks, and under the EU AI Act the worldwide store listing is itself what places you on the EU market. Store-level territory exclusion is the lever that works; record the block as done only when both consoles' exports show the market gone.
- **A store exit stops new installs only.** Users who installed before the exclusion keep the app. Decide what happens to their sessions and their data, and write that into the row; a common failure is a "blocked" market that still has an active installed base nobody accounted for.
- **Two consoles, two lists.** Apple and Google territory sets drift independently. A market excluded on one store and live on the other is a live market. The reconciliation test below runs against both.
- **The register and the calendar are siblings.** Every effective date and review trigger in a row also lives in the OPS-03 compliance calendar, and the calendar entry points back at the row. A regime change reopens the row; a reopened row is a fresh decision with a fresh date and owner, never a silent edit.
- **Build markets still need rows.** Teams reliably record the dramatic do-not-ship calls and skip the quiet stay-and-build ones. Australia's capability decision (AGE-06) and the Italy and Brazil parental-consent decisions (AGE-07) get recorded here even when the decision is build, because "we are building the control" is exactly the claim a statutory notice will ask you to date.

## Acceptance Criteria

1. **Reconciliation test (load-bearing).** Export the territory lists from both consoles and diff against the register: every special-regime market present on either list has a row with decision ship or undecided, and every do-not-ship row is absent from both lists. Date-stamp the exports and the result.
2. Every row is complete: decision, required controls, rationale, date, owner, review trigger. An empty field fails the check.
3. Every review trigger appears in the OPS-03 calendar, and the calendar entry names the row it reopens.
4. The minimum market set has rows: EU/EEA, UK, Australia, Italy, Brazil, China, South Korea, Vietnam, plus any market you deliberately avoid.
5. Do-not-ship rows carry dated console screenshots proving the exclusion on both stores.
6. Undecided rows carry a decide-by date that has not passed. A lapsed decide-by date fails the check.

## Operability

The register is a document, so the operational events are re-pulls and reopenings. Re-pull both consoles' territory lists on a fixed cadence (quarterly is a defensible floor) and after any release that touches distribution settings, because a console-side edit never shows up in your repo. When the register owner changes roles, the handoff is explicit: the new owner re-runs the reconciliation test and re-dates it, so ownership never lapses silently.

## Evidence To Keep

- The register itself, version-controlled, with its edit history.
- Dated territory exports or screenshots from both consoles, one set per reconciliation run.
- Reconciliation results per run, pass or fail, with what was fixed.
- Per decision: who made it, when, the rationale, and the counsel input if there was any.
- Per reopened row: the trigger that reopened it, the re-decision, and the new date. Never overwrite the old decision; the history of a row is the proof that review actually happens.

## Related Cards

- **OPS-03:** the compliance calendar is this register's sibling; dates there trigger row reviews here, and each points at the other.
- **OPS-01:** block-versus-build calls with real exposure math ride the single counsel engagement, so one set of facts gets analyzed once.
- **AGE-06:** capability-decision markets record their capability posture and decision in this register even when the decision is build.
- **AGE-07:** parental-consent markets do the same; the register row names the consent build or the block.
- **DATA-06:** the EU infrastructure duties (representative, DPIA) gate on this register's EU row; decide the row first.
