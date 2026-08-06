# The Law Map

Which jurisdictions impose which duties, and when. The cards carry the full legal basis per duty; this map is the index across them. It has two shapes, because the two families of law are built differently: United States companion-chatbot statutes converge on a shared set of asks, so they share columns; international regimes each organize around their own axes, so they get their own.

**Read this with the cards, not instead of them.** A cell tells you a duty exists in a jurisdiction. The card tells you what passing looks like.

**Statute layer last verified:** 2026-08-06. Several of these laws are under active amendment and litigation. Re-verify every entry against primary text before relying on it.

## Status Vocabulary

- **Live** means the duties bind now.
- **Enacted** means signed with a future effective date (the date is shown). An enacted law binds nobody yet and still gates your roadmap.
- **Pending** means moving through a legislature, not yet law.
- **Vetoed** means rejected; kept on the map only where a revival path is live.

Where two reliable sources disagree on a date, the map carries the earlier one and flags the conflict, per the fail-safe in OPS-03.

## United States: The Five Asks

The columns are the five asks (see the README): the questions the chatbot laws converge on worldwide. The United States state statutes phrase them most convergently, so the United States table uses them directly as columns; the international regimes each organize differently and get their own table below. The first four asks run through the entire 2025 to 2027 wave; data consent is the fifth, driven by privacy law and the platform third-party-AI rule. A cell names the primary instrument and its status. Empty means no companion-specific duty on that axis in that state as of last verification (general law may still reach you; see the preempt in the README).

| Jurisdiction | Disclosure | Crisis | Minors | Engagement | Data |
|---|---|---|---|---|---|
| New York | GBL Art. 47 · Live 2025-11-05 | GBL Art. 47 · Live 2025-11-05 | Child Data Protection Act · Live 2025-06-20 | S9051B · Pending | Child Data Protection Act · Live |
| California | SB 243 · Live 2026-01-01 | SB 243 · Live; AB 489 therapy · Live | SB 243 known-minor · Live; AB 1043 · Enacted 2027-01-01 | SB 243 minor duties · Live | CCPA/CPRA · Live |
| Oregon | SB 1546 · Enacted 2027-01-01 | SB 1546 · Enacted 2027-01-01 | SB 1546 · Enacted 2027-01-01 | SB 1546 · Enacted 2027-01-01 | |
| Washington | HB 2225 · Enacted 2027-01-01 | HB 2225 · Enacted 2027-01-01 | HB 2225 · Enacted 2027-01-01 | HB 2225 · Enacted 2027-01-01 | |
| Texas | | TRAIGA HB 149 · Live 2026-01-01 | SB 2420 app-store · Live 2026-06-04 | | |
| New Hampshire | | HB 143 harm-to-children · Live 2026-01-01 | HB 143 · Live 2026-01-01 | | |
| Connecticut | | PA 26-15 imminent-violence · Enacted 2027-01-01 | CTDPA SB 1295 · Live 2026-07-01 | CTDPA SB 1295 · Live 2026-07-01 | CTDPA SB 1295 · Live 2026-07-01 |
| Colorado | | HB 26-1263 reporting · Enacted 2027-01-01 | | | |
| Rhode Island | 6-63 · Enacted 2027 | 6-63 · Enacted 2027; H 7349/S 2197 therapy · Enacted 2027-01-01 | 6-63 · Enacted 2027 | | |
| Georgia | SB 540 sentience · Enacted 2027-07-01 | | SB 540 · Enacted 2027-07-01 | SB 540 farewell/isolation · Enacted 2027-07-01 | |
| Idaho | SB 1297 sentience · Enacted 2027-07-01 | | | | |
| Nebraska | LB 525 sentience · Enacted 2027-07-01 | | LB 525 · Enacted 2027-07-01 | LB 525 reward/dependence · Enacted 2027-07-01 | |
| Iowa | SF 2417 minor cadence · Enacted 2027-07-01 | | SF 2417 · Enacted 2027-07-01 | | |
| Maine | LD 1727 · Live 2025-09-16 | | | | |
| Utah | AI Policy Act · Live | HB 452 mental-health · Live | App-store act · Enacted 2027-05-06 | | |
| Nevada | | AB 406 therapy · Live | | | |
| Vermont | | Act 156 therapy · Live | Age-appropriate design code · Enacted 2027-01-01 | | |
| Illinois | | WOPR therapy · Live | | | |
| Tennessee | SB 1580 mental-health rep · Live 2026-07-01 | SB 1580 · Live 2026-07-01 | | | |
| Maryland | | | MODPA + Kids Code · Live (DPIAs 2026-04-01) | | MODPA · Live |
| Alabama | | | App-store act · Enacted 2027-01-01 | | |
| Louisiana | | | App-store act HB 977 · Enacted 2027-07-01 | | |
| Federal | | FTC Act Section 5 deception · Live | COPPA · Live (full compliance 2026-04-22) | GUARD / KIDS Acts · Pending | COPPA, FTC Act Section 5, TCPA · Live |

Notes that do not fit a single cell:

- **Therapy boundary is a cluster, not a column.** Illinois (WOPR), Nevada (AB 406), Vermont (Act 156), Rhode Island (H 7349/S 2197), Utah (HB 452), Tennessee (SB 1580), and California (AB 489) regulate whether a system provides or represents mental-health care. Scope attaches by conduct, not by label. That whole cluster is CRISIS-10.
- **App-store accountability acts** (Texas SB 2420 live; Utah, Alabama, Louisiana enacted) impose developer-side age duties keyed to the store-provided age category. One signal integration serves all four. That is AGE-02 and STORE-01.
- **Student-data law** (FERPA federal, California SOPIPA) attaches when a school deploys your product in a classroom. That is the standing guardrail in OPS-06.
- **Empty cells are not safe harbors.** FTC Act Section 5 (deception), general privacy law, and failure-to-warn tort reach every United States jurisdiction regardless of a companion-specific statute. The README preempt covers this.

## International: Own Axes

Each regime organizes differently, so each gets its own row and its own reading. Teeth are stated because they vary by orders of magnitude.

| Regime | Transparency | Age And Minors | Data And Privacy | Content / Capability | Teeth |
|---|---|---|---|---|---|
| European Union | AI Act Art. 50 · Enacted, applies 2026-08-02 (marking transition to 2026-12-02) | GDPR Art. 8 parental consent · Live | GDPR full set · Live 2018-05-25 | AI Act deepfake labeling, emotion-recognition transparency · 2026-08-02 | Up to EUR 20M or 4% turnover (GDPR); up to EUR 15M or 3% (AI Act) |
| Australia | | Age-restricted material codes: 18+ assurance or constrain · Live 2026-03-09 | | Capable-of-generating test for self-harm, violence, sexual, eating-disorder material · Live 2026-03-09 | Up to A$49.5M; eSafety names AI chatbots a 2026 priority |
| Brazil | | Effective age verification, self-declaration insufficient, parent linkage under 16 · Live 2026-03-17 | Digital ECA (Lei 15.211) · Live | | ANPD, up to BRL 50M per violation |
| Italy | | Parental consent for under-14 access to AI · Live 2025-10-10 | AI Law 132/2025 · Live | | Garante / AgID enforcement |
| South Korea | AI Framework Act: generative-AI notice + output labeling · Live 2026-01-22 | | | AI-generated output labeling · Live | Up to KRW 30M (about US$21,000) |
| China | Anthropomorphic-AI service disclosure · In force since 2026-07-15 | No virtual companions for minors; parental consent under 14 · In force since 2026-07-15 | Safety-assessment filing to the cyberspace administration | Bans self-harm content, induced emotional dependence, and emotional manipulation · In force since 2026-07-15 | Cyberspace Administration enforcement: rectification, service suspension; mandatory safety-assessment filing |
| United Kingdom | | Online Safety Act extension to chatbots · Pending (~within a year) | | Expected capability duties on the same fact pattern · Pending | Up to 10% of worldwide revenue once in scope |

## Platform Rules

Apple and Google are not governments, and their enforcement is faster than any statute (blocked updates, removal). They also feed the statutes: an inaccurate store rating is simultaneously a platform violation and a statutory misgating under the app-store accountability acts.

| Platform | Age Rating | Data Declarations | Third-Party AI | Content Reporting |
|---|---|---|---|---|
| Apple | Age-rating questionnaire, 13+/16+/18+ tiers · Mandatory since 2026-01-31 | Privacy nutrition labels + privacy manifest | Guideline 5.1.2(i): disclose and get permission before sharing personal data with third-party AI · Nov 2025 | Guideline 1.2: report mechanism + timely response |
| Google | Play IARC content rating | Data Safety section, User Data policy | Data Safety disclosure of sharing | AI-Generated Content policy: in-app reporting is a hard requirement |

Cards: STORE-01 (rating by capability), STORE-02 (reports become real), DATA-01 and DATA-07 (declarations trace to a source of truth).

## Pending Watch

These are not dates yet. A signature turns any of them into an effective date. Track them on your calendar (OPS-03), build against the enacted union already on the map, and a signing becomes a configuration event rather than an engineering project.

- **New York S9051B** (Kids Chatbot Safety Act): passed both chambers; governor deadline 2026-12-31. Would broaden minor-unsafe categories, ban sycophancy and relationship simulation for minors, add a memory-retention cap.
- **United States GUARD Act, KIDS Act (SAFE Bots title):** federal minor-protection duties, age verification, possible under-18 restrictions.
- **United States NO FAKES Act:** would federalize digital-replica rights; a persona cleared under today's state map may need a fresh answer (OPS-05).
- **United Kingdom** Online Safety Act extension, per the international table.

## Sources

Every entry traces to a card, and every card cites its primary sources with a last_verified date. This map is a secondary index; when it and a card disagree, the card governs, and when the card and the chaptered statute text disagree, the statute governs. Re-verify every row against primary sources before relying on it.
