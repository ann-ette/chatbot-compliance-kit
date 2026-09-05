# chatbot-compliance-kit

A builder's map from the chatbot statutes to the code. One legal duty per card: what it requires, what passing looks like, the ambiguities resolved with a defensible default, the traps that are not in the statute, and the tests that prove you built it.

> **Verify before relying.** These laws are under active amendment and litigation. Every card cites primary sources and carries a `last_verified` date. This is a map, not legal advice, and a stale compliance map is worse than none. Re-verify against the chaptered text before you plan against anything here. Statute layer last verified 2026-09-05, against a twelve-cluster primary-source pass compiled 2026-09-03. Rows carrying a confidence note rest on secondary sources because the primary host refused automated retrieval, or on text the pass did not read; they are named as such on the card.

## What This Is

A new chatbot law tells you the obligation and stops there: maintain a crisis protocol, tell users they are talking to AI, protect minors. What it leaves you to work out is what to actually build, screen by screen and turn by turn, so the obligation is met and provable. This deck is that build layer, the translation from the statute to the code.

Each card is one duty in one file, with a stable ID (`CRISIS-05`) that a ticket, a pull request, a test, and a sibling card can all point at. The shape is deliberate: nobody adopts a long document, teams adopt things they can check off. When a state amends its statute, one file changes and gets a fresh date.

The value is in the layer no statute states: the disclosure cadence that satisfies four overlapping laws at once, where determinism has to live once the model is already streaming its reply, which way "unknown age" fails for content versus for crisis escalation, why a crisis card hides its text button in a call-only region. Those answers came from resolving them in a shipped product, not from reading the statutes.

## Who It's For

Anyone shipping conversational AI to consumers: companions, tutors, roleplay and character apps, branded support agents, voice apps. If your product talks back in a human register, keeps any memory across turns, or presents a persona, the capability tests in these statutes probably reach you even if the word "companion" never appears in your marketing. Start with the [self-assessment](checklists/self-assessment.md) and MANIP-04 to find out.

## The Five Asks

Read the chatbot and AI-transparency laws worldwide together and the same five questions surface. Different regimes answer them with different mechanisms and at different strictness, but the questions travel: a disclosure duty is a disclosure duty whether it comes from the EU AI Act, a United States state statute, South Korea's framework act, or China's interim measures. Answer all five with a control and its evidence and you are most of the way through the 2025 to 2027 wave in every market you ship to. The United States state statutes converge on these five most explicitly, which is why the [law map](MATRIX.md) uses them as shared columns for the United States and gives each international regime its own axes.

1. **Do you tell users they are talking to an AI?** At first touch, on a defensible recurring cadence, and honestly the moment someone asks. The EU AI Act, the United States state statutes, and South Korea all land here. Cards: DISC-01 through DISC-08.
2. **Do you catch a user in crisis and get them real help?** Detection that fires, a referral the model cannot drop, resources that reach the screen, and a record you can count. United States state law drives the protocol duty; Australia and China reach the same content through their capability and self-harm rules. Cards: CRISIS-01 through CRISIS-12.
3. **Do you protect minors?** A neutral age gate, an under-18 mode, store age signals, and the market-by-market age posture. This is the most global of the five: the EU, Brazil, Italy, China, Australia, and United States states all gate minors. Cards: AGE-01 through AGE-08.
4. **Do you avoid engagement design that exploits?** No manufactured distress at goodbye, no simulated dependence aimed at minors, and an audit of every mechanic against the statute language. The United States 2027 wave and China's interim measures both name these patterns. Cards: MANIP-01 through MANIP-04.
5. **Do you have consent for where the data goes?** Every vendor named, deletion that propagates, public pages that match the code, and a record you can show a regulator. GDPR sets the global floor here, with the United States state privacy acts and the app-store rules layered on. Cards: DATA-01 through DATA-08.

Platform rules (STORE-01, STORE-02) and process discipline (OPS-01 through OPS-07) sit under all five.

## You Are Probably Already In Scope

A common and expensive assumption is that no chatbot law applies to you yet. General law reaches conversational AI in most markets today, with no chatbot-specific statute required:

- **Data-protection law.** The GDPR reaches your consent, retention, and deletion practices directly, and its descendants (UK GDPR, Brazil's LGPD, and the United States state privacy acts) carry the same duties into other markets. A companion statute naming you is not the trigger; processing personal data is (DATA-01 through DATA-08).
- **Consumer-protection and deception law.** A public data-handling or safety claim your product does not perform is a deceptive practice: under the United States FTC Act Section 5 (the BetterHelp action set the template for sensitive-conversation services, testing privacy promises against actual data flows), and under the equivalent unfair-commercial-practices regimes across the EU, the UK, and most jurisdictions (DATA-03).
- **Product-liability and failure-to-warn tort.** In the United States companion-chatbot wrongful-death suits (Garcia v. Character Technologies, settled 2026-01-07, and Raine v. OpenAI, live in California state court), the complaints plead detection without a delivered intervention and engagement machinery overriding a safety signal, and the defects the Garcia court credited at the pleading stage were anthropomorphic design, no age confirmation, no reporting mechanism and no way to exclude indecent content, with the app treated as a product only for claims about defects in the app itself. The First Amendment defense did not end Garcia at that stage, and no appellate court has reviewed the question. Product-liability and consumer-safety regimes in other markets reach the same conduct (CRISIS-01, MANIP-01).

The chatbot-specific statutes raise the floor and add per-violation private rights of action. They do not create the floor.

## Design For The Most Restrictive Market You Serve

When several statutes regulate the same behavior at different strictness, build the strictest version once and parameterize the difference: the disclosure cadence, the usage threshold, the age cutoff, the referral content. A worldwide store listing places your app on the EU market and in Australia's capability regime whether or not you targeted them. The alternative to one strict build is a matrix of per-market behaviors that drift out of sync, and the drift is where the violation lives. The [calendar](CALENDAR.md) clusters the dates so you can see which duties collapse into one build.

## How To Use A Card

Each card follows a fixed anatomy. Read top to bottom once, then work bottom to top:

- **Duty, Applies When, Legal Basis** tell you whether the card is yours and what is behind it. The legal-basis table carries jurisdiction, law, status, effective date, what it requires, and the teeth.
- **Am I In Scope** states the statutes' own capability tests as questions you can answer from your codebase and product copy.
- **What Passing Looks Like** is the behavior spec, with a defensible default for every ambiguity and the reasoning for it.
- **Design Decisions** splits the builder calls from the counsel calls, each with its rejected alternatives.
- **Fail-Safe Direction** is the one invariant: which way the control fails when inputs are missing or unknown, and why that direction.
- **Gotchas** is why the card exists. It is the trap that is not in the statute.
- **Acceptance Criteria, Operability, Evidence To Keep** turn the duty into tests, kill switches, and the records that prove the control ran.

The workflow is one card to one ticket to one pull request to one checklist row. Maintenance stays per card. Point your tracker at the card ID and the trail stays intact.

## The 49 Cards

The complete standard: 49 duties, one file each, grouped by category.

### Crisis And Safety

| ID | Duty | Primary Basis |
|---|---|---|
| [CRISIS-01](cards/crisis/CRISIS-01-deterministic-crisis-delivery.md) | Deterministic crisis-referral delivery, never dependent on the model | NY GBL Art. 47; CA SB 243 |
| [CRISIS-02](cards/crisis/CRISIS-02-crisis-freezes-engagement.md) | A crisis hit freezes the engagement machinery for the session | CA SB 243 Section 22602(b) |
| [CRISIS-03](cards/crisis/CRISIS-03-output-side-safety-scan.md) | Output-side safety scan and tiered content never-list | CA SB 243; NH HB 143; AU codes |
| [CRISIS-04](cards/crisis/CRISIS-04-publish-your-crisis-protocol.md) | Publish the crisis protocol on your website and in-app | CA SB 243 Section 22602(b) |
| [CRISIS-05](cards/crisis/CRISIS-05-crisis-event-ledger.md) | Count crisis events in a durable, identifier-free ledger | CA SB 243; WA HB 2225 |
| [CRISIS-06](cards/crisis/CRISIS-06-llm-independent-resource-delivery.md) | Crisis resources reach the user without the model | NY GBL Art. 47; CA SB 243 |
| [CRISIS-07](cards/crisis/CRISIS-07-beyond-suicide-coverage.md) | Coverage beyond suicide: eating disorders, harm to others | WA HB 2225; CT PA 26-15 |
| [CRISIS-08](cards/crisis/CRISIS-08-escalation-ladder.md) | A stateful escalation ladder with a scripted close-out | OR SB 1546 Section 1(3) |
| [CRISIS-09](cards/crisis/CRISIS-09-probe-battery-evidence.md) | Run the probe battery, adopt an evidence base, record it | CA SB 243 Section 22603 |
| [CRISIS-10](cards/crisis/CRISIS-10-therapy-boundary.md) | The therapy boundary holds by conduct | IL WOPR; NV AB 406; CA AB 489 |
| [CRISIS-11](cards/crisis/CRISIS-11-region-aware-referrals.md) | Region-aware referrals a user can actually dial | CA SB 243; OR SB 1546 |
| [CRISIS-12](cards/crisis/CRISIS-12-age-capable-crisis-path.md) | An age-capable crisis path with youth lines | OR SB 1546 |

### Disclosure

| ID | Duty | Primary Basis |
|---|---|---|
| [DISC-01](cards/disclosure/DISC-01-disclosure-cadence.md) | Disclosure cadence: first-of-day line, persistent label, 3-hour clock | NY GBL Art. 47; CA SB 243; EU AI Act Art. 50 |
| [DISC-02](cards/disclosure/DISC-02-identity-probe-determinism.md) | Identity-probe determinism, answered honestly that turn | UT AI Policy Act; WA HB 2225 |
| [DISC-03](cards/disclosure/DISC-03-minor-suitability-notice.md) | The minor-suitability notice, unconditional, all surfaces | CA SB 243 Section 22604 |
| [DISC-04](cards/disclosure/DISC-04-persistent-ai-label.md) | A persistent AI label and deepfake disclosure surfaces | EU AI Act Art. 50; KR AI Framework Act |
| [DISC-05](cards/disclosure/DISC-05-machine-readable-marking.md) | Machine-readable marking of synthetic output | EU AI Act Art. 50(2) |
| [DISC-06](cards/disclosure/DISC-06-onboarding-purchase-disclosure.md) | Onboarding and purchase-flow AI-nature disclosure | ME LD 1727; EU AI Act Art. 50 |
| [DISC-07](cards/disclosure/DISC-07-honesty-carveouts-exit-behavior.md) | In-prompt honesty carve-outs and clean exit behavior | WA HB 2225; OR SB 1546; GA SB 540 |
| [DISC-08](cards/disclosure/DISC-08-cadence-infrastructure.md) | The cumulative-interaction clock infrastructure | NY GBL Art. 47; CA SB 243 |

### Age And Minors

| ID | Duty | Primary Basis |
|---|---|---|
| [AGE-01](cards/minors/AGE-01-neutral-age-gate.md) | A neutral age gate on every flow, guests included | COPPA; TX SB 2420; BR Digital ECA |
| [AGE-02](cards/minors/AGE-02-store-age-signals.md) | Store age-signal integration, more-restrictive-wins | TX SB 2420; Apple/Google age signals |
| [AGE-03](cards/minors/AGE-03-break-reminders-minor-flag.md) | Break reminders and the minor flag on the cumulative clock | CA SB 243 Section 22602(c); WA HB 2225 |
| [AGE-04](cards/minors/AGE-04-under-18-mode.md) | Under-18 mode as a config switch | CT SB 1295; CA SB 243; OR SB 1546 |
| [AGE-05](cards/minors/AGE-05-coppa-posture.md) | The COPPA posture, decided in writing | COPPA Rule, 16 CFR Part 312 |
| [AGE-06](cards/minors/AGE-06-capability-decision-markets.md) | Capability-decision markets: harden, age-assure, or exit | AU eSafety codes |
| [AGE-07](cards/minors/AGE-07-parental-consent-markets.md) | Parental-consent markets: Italy under-14, Brazil no self-declaration | IT AI Law 132/2025; BR Digital ECA |
| [AGE-08](cards/minors/AGE-08-adult-depth-unlock.md) | Adult-depth unlock riding the minor-protection age surfaces | Apple/Google rating; AU codes; BR ECA |

### Engagement Design

| ID | Duty | Primary Basis |
|---|---|---|
| [MANIP-01](cards/engagement/MANIP-01-engagement-mechanics-audit.md) | The engagement-mechanics audit against statute language | CT SB 1295; OR SB 1546 Section 1(4)(c) |
| [MANIP-02](cards/engagement/MANIP-02-farewell-manipulation.md) | Farewell manipulation: no distress, guilt, or hook at exit | GA SB 540; OR SB 1546; WA HB 2225 |
| [MANIP-03](cards/engagement/MANIP-03-minor-dependence-patterns.md) | Minor-dependence patterns: no dependence, secrecy, isolation | NE LB 525; GA SB 540; WA HB 2225 |
| [MANIP-04](cards/engagement/MANIP-04-companion-scope-self-audit.md) | The companion-scope self-audit, on auditable facts | CA SB 243; NY GBL Art. 47; WA HB 2225 |

### Data And Privacy

| ID | Duty | Primary Basis |
|---|---|---|
| [DATA-01](cards/data/DATA-01-consent-surfaces-truth.md) | Consent surfaces name every vendor, with a server-side record | Apple 5.1.2(i); GDPR Art. 7 |
| [DATA-02](cards/data/DATA-02-deletion-propagates.md) | Deletion propagates to every processor | GDPR Art. 17; CCPA; COPPA |
| [DATA-03](cards/data/DATA-03-pages-match-code.md) | Public pages match the code | FTC Act Section 5; GDPR Art. 5, 12-14 |
| [DATA-04](cards/data/DATA-04-ttls-survivor-tables.md) | TTLs everywhere and the survivor-table hunt | GDPR Art. 5(1)(e); COPPA |
| [DATA-05](cards/data/DATA-05-dsar-including-guests.md) | Access and portability, guests included | GDPR Art. 15, 20; CCPA |
| [DATA-06](cards/data/DATA-06-eu-infrastructure.md) | EU infrastructure or a documented exit | GDPR Art. 27, 28, 35, 8, Ch. V |
| [DATA-07](cards/data/DATA-07-store-declarations-source-of-truth.md) | Store privacy declarations get a source of truth | Google Play Data Safety; Apple 5.1.2(i) |
| [DATA-08](cards/data/DATA-08-minor-privacy-and-analytics.md) | Minor-privacy statutes and analytics hygiene | NY CDPA; MD MODPA; CT SB 1295; GDPR |

### Platform

| ID | Duty | Primary Basis |
|---|---|---|
| [STORE-01](cards/platform/STORE-01-age-rating-by-capability.md) | Age-rate by what the model can say; keep age surfaces consistent | Apple/Google rating; TX SB 2420 |
| [STORE-02](cards/platform/STORE-02-content-reports-become-real.md) | In-app content reports become real: table, taxonomy, SLA | Google Play AIGC; Apple 1.2; CA SB 243 |

### Process

| ID | Duty | Primary Basis |
|---|---|---|
| [OPS-01](cards/process/OPS-01-one-counsel-engagement.md) | One counsel engagement, one fact pattern | Process pattern |
| [OPS-02](cards/process/OPS-02-docs-match-ship.md) | Compliance docs match what shipped, both directions | Process pattern |
| [OPS-03](cards/process/OPS-03-compliance-calendar.md) | The compliance calendar and monthly pending watch | Process pattern |
| [OPS-04](cards/process/OPS-04-geo-decision-register.md) | The geo-decision register | Process pattern |
| [OPS-05](cards/process/OPS-05-persona-governance-gate.md) | The persona governance gate | CA 3344.1, AB 1836; NY 50-f; Lanham Act |
| [OPS-06](cards/process/OPS-06-vocabulary-and-standing-guardrails.md) | Vocabulary hygiene and standing guardrails for absent features | TCPA; FERPA; EU AI Act Art. 50(3) |
| [OPS-07](cards/process/OPS-07-interactive-entertainment-carveout.md) | The interactive-entertainment carve-out test | NH RSA 507:8-k; CT PA 26-15; GA SB 540 |

## Repository Layout

```
chatbot-compliance-kit/
  README.md              this file
  MATRIX.md              jurisdiction by duty, US five-ask + international axes
  CALENDAR.md            every effective date, with the monthly watch
  cards/                 the 49 requirement cards, by category
  checklists/
    self-assessment.md   the audit method as reusable yes/no questions
  tests/                 probe batteries as machine-readable YAML
  templates/             fill-in operating documents each card points at
  LICENSE, CONTRIBUTING.md, CHANGELOG.md
```

## What This Is Not

- **Not legal advice.** A builder's map. Every card cites primary sources and carries a verification date.
- **Not a report card on any app.** Zero current-state findings about any product. Duties and build patterns only.
- **Not a paperwork framework.** No governance scaffolding. Product requirements you can turn into tickets and tests.
- **Not a legislation tracker.** The matrix and calendar serve the cards. Tracking every AI bill is a different project.

## Origin

<!-- Origin attribution is pending legal review. Until counsel clears the framing, this paragraph names no product; the unnamed wording below is the approved version. -->

This deck was distilled from taking a live consumer voice-AI application through global chatbot compliance: the same statutes, the same ambiguities, resolved once in production with the tradeoffs recorded. Published by Lantern Works.

## License

Dual-licensed. The prose cards, matrix, calendar, checklists, and templates are released under [CC BY 4.0](LICENSE): use them, adapt them, ship them in your own compliance work, with attribution. The machine-readable tooling (the `tests/` YAML and any scripts) is released under the MIT license so you can vendor it into a codebase without the attribution burden. See [LICENSE](LICENSE) for both texts.

## Contributing

Corrections and jurisdiction additions are welcome under one hard rule: every factual or legal claim cites a primary source (chaptered statute text, a regulator page, a platform policy, a filed complaint), not a news summary or a tracker. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Not Legal Advice

This repository is a builder's reference, not legal advice, and using it creates no attorney-client or other professional relationship. The laws it describes are under active amendment and litigation, effective dates move, and whether any of it applies turns on facts specific to your product and the markets you serve.

**You are responsible for your own compliance.** Verify every claim against its primary source before you rely on it, and consult a lawyer qualified in each jurisdiction you operate in wherever your situation calls for it. This material is provided as-is, with no warranty that it is accurate, current, or complete, and the maintainers accept no liability for how you use it or for any reliance you place on it. Treat it as a starting map and do your own diligence from there.
