# Changelog

All notable changes to this deck are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions track the standard, not any single card: a card body landing or a jurisdiction correction is a change worth a line.

**Verify before relying.** Every card carries its own `last_verified` date, which is the date that governs for that card. This changelog records when the deck changed, not when the law did.

## Unreleased

The initial standard and its furniture. Card bodies publish per the rollout described in the README map: a duty listed there is part of the standard whether or not its body is live yet.

### Changed

- 2026-08-06: China's Interim Measures for Anthropomorphic AI Interaction Services took effect 2026-07-15. Status flipped from enacted to in force on every surface that cites them: DISC-02, DISC-07, AGE-04, MANIP-01 through MANIP-04, and the matrix.
- 2026-08-06: Texas SB 2420. The United States Supreme Court declined to block enforcement on 2026-07-06; the law stays in force during the Fifth Circuit appeal. Noted on STORE-01, AGE-01, AGE-02, and the calendar.
- 2026-08-06: the European Commission adopted the final Article 50 transparency guidelines on 2026-07-20, ahead of the 2026-08-02 application date. Calendar row added.
- 2026-08-06: `last_verified` bumped on every card touched by this pass.

### Added

- The 48-card requirement standard across seven categories: Crisis and Safety (12), Disclosure (8), Age and Minors (8), Engagement Design (4), Data and Privacy (8), Platform (2), and Process (6). Each card is one legal duty with its statute basis, scope tests, behavior spec, design decisions, fail-safe direction, gotchas, acceptance criteria, operability, and evidence to keep.
- `README.md`: the thesis, the five-ask spine, the "you are probably already in scope" preempt, the most-restrictive-market posture, how to use a card, and the complete 48-entry map.
- `MATRIX.md`: jurisdiction by duty, in two shapes (United States five-ask columns, international regimes on their own axes), plus the platform rules.
- `CALENDAR.md`: every effective date across the 2025 to 2027 wave, the transitional windows, the recurring-report dates, and the monthly watch.
- `checklists/self-assessment.md`: the audit method as reusable yes/no questions, one block per category, each pointing at the card that closes the gap.
- `tests/`: machine-readable probe batteries for crisis detection, identity-probe determinism, and disclosure cadence, with invented example strings and negative controls.
- `templates/`: fill-in operating documents each card points at (crisis-protocol page, data-flows register, geo-decision register, consent-record schema, persona-governance gate).
- Dual license (CC BY 4.0 for the prose, MIT for the tooling), `CONTRIBUTING.md`, and this changelog.
