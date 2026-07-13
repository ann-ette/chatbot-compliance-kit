# Geo-Decision Register

A blank operating template. Copy it into your repo, delete the illustrative rows, and fill it with your real decisions. This is the one page that records, per market with a special chatbot regime, whether you ship there, which controls the market requires, the block-versus-build decision, the date, and the owner (OPS-04).

## How To Use

- **Start from reality, not memory.** Before you fill a single row, export the actual territory lists from both store consoles. App-store availability defaults to worldwide unless someone narrowed it, so the market list you ship to may be a decision that was made for you.
- **One row per special-regime market.** At minimum: EU/EEA, UK, Australia, Italy, Brazil, China, and South Korea, plus any market you deliberately avoid.
- **Fill every column in every row.** An empty cell is an unfinished decision, and it fails the reconciliation check below.
- **Record a review trigger for each row.** That is the regime event or date that reopens the row. The same trigger lives in your OPS-03 compliance calendar, and the calendar entry points back at the row. Put it on the last line of the Block-vs-Build cell, or keep a companion notes list keyed by market.
- **Never overwrite a decision.** When a regime changes and a row reopens, add a new dated decision beneath the old one. The history of a row is your proof that review actually happens.
- **Record build decisions with the same care as blocks.** Teams reliably write down the dramatic do-not-ship calls and skip the quiet stay-and-build ones. "We are building the control" is exactly the claim a statutory notice will ask you to date (AGE-06, AGE-07).
- **Give the register one named owner,** plus a named owner per row. An unowned register rots: territory lists drift, regimes change, and eighteen months later nobody knows whether a row reflects a decision or an accident.

> A recorded do-not-ship decision is itself a compliance artifact. It turns "we never considered that market's rules" into "considered, decided, dated, and owned," which is a different posture entirely when a statutory notice arrives. Regulators in at least one market actively send such notices to chatbot providers. Either answer, ship or do not ship, can be right; the undocumented answer is the one that fails.

## The Register

Columns:

- **Market / Jurisdiction:** the territory the row governs.
- **Regime / Instrument:** the law or code that makes the market special, named. Spell out "Article" and "Section" in any citation.
- **Ship?:** `yes`, `no`, or `gated`. Use `gated` when you ship only with a named control in place: age assurance, parental consent, or a disclosure build.
- **Controls Required:** the controls that staying in this market demands, by card ID where one exists.
- **Block-vs-Build Decision:** one or two sentences of rationale, then the review trigger.
- **Decision Date:** when the decision was made.
- **Owner:** a named person, not a team.
- **Last Verified:** when someone last re-pulled the console export and confirmed this row against it.

The three rows below are illustrative examples with invented values, owners, and dates. Delete them and enter your real decisions.

| Market / Jurisdiction | Regime / Instrument | Ship? | Controls Required | Block-vs-Build Decision | Decision Date | Owner | Last Verified |
|---|---|---|---|---|---|---|---|
| Australia (example) | eSafety Age-Restricted Material Codes | no | AGE-06 capability decision; CRISIS-09 probe battery | Geo-block. The recorded battery showed the most permissive tier is capable of generating restricted material, and an 18-plus assurance build is not justified by market size this cycle. Review trigger: any model or content-tier change; the UK capability regime going live. | 2026-07-05 (example) | example: R. Okafor | 2026-07-05 (example) |
| EU / EEA (example) | EU AI Act Article 50; GDPR baseline | gated | DISC-01 AI notice; DISC-05 machine-readable marking; DATA-06 Article 27 representative and Article 35 DPIA | Build. Revenue justifies the build: appoint the Article 27 representative, run the DPIA, ship the Article 50 first-interaction notice and synthetic-media marking. Review trigger: Article 50 application date; annual DPIA review. | 2026-07-05 (example) | example: L. Meyer | 2026-07-05 (example) |
| Italy (example) | AI Law 132 of 2025, Article 4(4) | gated | AGE-07 parental-consent build | Build. Ship gated on a parental-consent flow for users under 14. Review trigger: AgID or Garante guidance on the accepted consent method. | 2026-07-05 (example) | example: L. Meyer | 2026-07-05 (example) |

Blank row to copy:

| {{ market }} | {{ regime or instrument, named }} | {{ yes / no / gated }} | {{ controls required, by card ID }} | {{ one or two sentence rationale; then Review trigger: ... }} | {{ YYYY-MM-DD }} | {{ named owner }} | {{ YYYY-MM-DD }} |

> Undecided is a valid interim state, but it needs a decide-by date. An unexamined special-regime market gets a row marked `undecided (decide by YYYY-MM-DD)`, and you treat the regime as applying until the decision is made. A lapsed decide-by date is a failing row. The failure this register removes is absence: a market with no row is unmanaged exposure wearing a worldwide default.

## Reconciliation

> The load-bearing check. The register is only true if it matches the stores.

- Export the territory lists from both consoles and diff them against this register. Every special-regime market present on either list has a row marked `yes`, `gated`, or `undecided`. Every `no` market is absent from both lists.
- Date-stamp the exports and the diff result. Keep dated console screenshots for each `no` row, proving the exclusion on both stores.
- Re-run on a fixed cadence (quarterly is a defensible floor) and after any release that touches distribution settings. A console-side edit never shows up in your repository.
- Two consoles drift independently. A market excluded on one store and live on the other is a live market.
- Store-level territory exclusion is the lever that exits a regime. An IP block does not: GDPR scope survives an IP block, and under the EU AI Act a worldwide store listing is itself what places you on the EU market. Record a block as done only when both consoles' exports show the market gone.

## Retirement And Import Rules

> The register and the OPS-03 compliance calendar are siblings. Keep them in step.

- **Entering a market imports its dates.** When a row's decision becomes `yes` or `gated`, add that market's effective dates, transitional windows, and recurring report deadlines to the OPS-03 calendar, each entry pointing back at this row.
- **Exiting a market retires its dates.** When a row's decision becomes `no`, retire that market's deadlines from the calendar. Keep the row and keep its review trigger, so a regime change can reopen the decision later.
- **A reopened row is a fresh decision.** When a review trigger fires, the row gets a new dated decision and, if the answer changed, a matching import or retirement in the calendar. The old decision stays in the row's history.
- **A store exit stops new installs only.** Users who installed before the exclusion keep the app. Decide what happens to their sessions and their data, and write that into the row.

---

**Register owner:** {{ named person responsible for the whole register }}
**Last full reconciliation:** {{ YYYY-MM-DD }}

---

## Related Cards

- **OPS-04:** the duty this template satisfies.
- **OPS-03:** the compliance calendar this register imports dates into and retires them from; every review trigger lives there too.
- **OPS-01:** block-versus-build calls with real exposure math ride the single counsel engagement, so one set of facts gets analyzed once.
- **AGE-06:** capability-decision markets record their posture and decision here even when the decision is build.
- **AGE-07:** parental-consent markets do the same; the row names the consent build or the block.
- **DATA-06:** the EU infrastructure duties (representative, DPIA) gate on this register's EU row; decide the row first.
