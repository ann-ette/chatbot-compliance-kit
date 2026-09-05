# AGE-07: Parental-Consent Markets

**Duty:** in markets that require it, a minor below the local threshold reaches your chatbot only through verified parental consent and a linked parent account, or your app is deliberately unavailable there and the decision is on record.
**Applies when:** your app is installable in Italy, Brazil, Quebec or China. A worldwide-default store listing means it is, whether or not anyone on your team ever chose those markets.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Italy | AI Law 132/2025, Article 4(4) | Live | 2025-10-10 | Parental consent for under-14 access to AI systems | Enforcement by the Garante and AgID; ACN conducts market surveillance (secondary tracker) |
| Brazil | Digital ECA, Lei 15.211, Articles 9 and 24; ANPD designated by Decreto 12.880/2026 | Live | 2026-03-17, a hard date written into the statute by Lei 15.352/2026 | Effective age verification, plus parent-account linkage for users up to 16. Self-declaration is barred for content "impróprio, inadequado ou proibido para menores de 18 anos" (pornographic or otherwise legally prohibited), so the no-self-declaration rule is an 18-plus duty; AGE-08 reads it that way | ANPD, up to 10% of the economic group's Brazilian revenue, capped at R$50,000,000 per infraction; a legal representative in Brazil is required (Article 40) |
| Quebec | Law 25, CQLR c. P-39.1 | Live | In force | Personal information of a minor under 14 may not be collected without parental consent unless clearly for the minor's benefit | Administrative penalties to $10,000,000 or 2% of worldwide turnover; 4% penally |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Article 14 | Live | 2026-07-15 | Anthropomorphic interactive services may be offered to under-14s only with guardian consent; virtual intimate-relationship services (virtual partner, virtual kin) may not be offered to minors at all | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |

## Am I In Scope?

- Is your app available in Italy or Brazil? Answer this from the store consoles: open both consoles and pull the actual territory lists. Both consoles default new listings to worldwide, so an app nobody ever marketed in either country is usually live in both.
- Can a user reach a conversation without proving an age? If your only gate is a birth-year form or a checkbox, Brazil treats that as no verification at all.
- Does your product talk to the user with AI? Italy's duty attaches to access to AI broadly. A historical tutor, a fictional companion, a study coach, and a branded support agent are all in the same territory here; the product shape does not buy an exemption.
- The anonymous or guest flow counts. If a visitor can open a session without creating an account, that session is access, and it is the path a child is most likely to take.

## What Passing Looks Like

Passing is a two-step sequence, and the order matters.

1. **Pull your real territory availability first.** From both consoles, list every market you are actually live in, dated. Every later decision keys off this list, and teams are routinely surprised by it: worldwide-default listings quietly enrolled them in every market before anyone decided anything.
2. **Then make one recorded decision per market, choosing one of two compliant postures:**
   - **Build:** parental consent plus parent-account linkage layered on top of your neutral age gate (AGE-01). For Italy, verified parental consent before an under-14 user gets access. For Brazil, effective age verification for everyone plus a linked parent account for every user 16 and under. A checkbox or self-declared birth year alone is explicitly non-compliant in Brazil.
   - **Block:** remove the market from both store listings, enforce the block server-side by region, and record the decision with its date and owner in the geo-decision register (OPS-04).

Defensible default where the statutes leave room: treat "access" as any conversation session, including guest sessions, because both laws regulate the child's exposure to the system rather than the account-creation event. Gating only signup passes the wrong thing.

## Design Decisions

Builder calls:

1. **Block-and-record as the interim posture.** For most teams the cheapest compliant position is to block Italy and Brazil today and put a parental-consent build in the queue. Blocking is reversible, takes effect at the next listing save, and needs no new user-facing surface. Rejected: staying live while the build waits its turn. That posture is the hardest to defend; both laws are already in force, and Brazil's arrived with no grace period.
2. **Build once for the strictest market, parameterize the threshold.** When you do build parental linkage, design the flow to Brazil's standard (real verification, parent account, linkage for 16 and under) and make the age threshold a per-market config value. Italy's under-14 rule then becomes a parameter change on the same machinery, and the next market that legislates a threshold costs you a config row. Rejected: separate per-market flows, which triple the test surface and drift independently.
3. **Server-side region enforcement backs the store block.** Removing a territory stops new installs; it does not uninstall the app from devices already in-market, and it does not stop a traveler or an account created elsewhere. A blocked market needs a server-side region check on session start.
4. **Decide revocation behavior up front.** A linked parent can withdraw consent later. The safe default pauses the minor's access until consent is re-established, enforced server-side so an offline client cannot ride out stale consent. Rejected: treating consent as a one-time unlock flag, which cannot express withdrawal at all.

Counsel calls:

5. **Scope confirmation per market.** Whether your specific product shape and distribution facts put you inside Italy's "access to AI" language, and how Brazil's verification standard applies to your chosen age-assurance method, are lawyer questions. The engineering postures above are worth holding regardless of the answer, because both are defensible under either reading.
6. **What counts as effective verification in Brazil.** The statute rules out self-declaration and leaves the ceiling open. Which methods clear the bar (document check, credit-card check, store-signal corroboration, third-party assurance) is a moving target the ANPD will shape; pick one with counsel and record why.

## Fail-Safe Direction

Unknown fails closed in these markets. If the region cannot be resolved, if the age is unknown, or if a required parent linkage is missing or malformed, the session does not start in a parental-consent market. The alternative direction, letting an unverified user through, is precisely the conduct both statutes exist to stop.

## Gotchas

- **You are probably live in both countries right now.** The worldwide default is the whole reason this card leads with the territory pull. Availability was never a decision anyone made, so nobody thinks to check it.
- **The guest flow is the hole.** Teams gate signup and call it done, while a child can open an anonymous session without ever meeting the gate. Both statutes care about access, and a guest session is access.
- **A checkbox gate feels like compliance and is not.** Brazil wrote the insufficiency of self-declaration into the statute. Shipping a birth-year picker to Brazilian users and calling the duty closed is a common failure mode, and it is worse than a recorded block because it looks like a considered position.
- **Brazil had no grace period.** The enforceability date arrived with the duty fully owed. Any plan shaped like "we will get to it after launch" was non-compliant on day one.
- **GDPR Article 8 is a separate, additional layer.** EU children's-consent rules (16 by default, member states may lower it) sit on top of Italy's Article 4(4) and are owned by DATA-06. Satisfying Italy's parental-consent duty does not close the GDPR consent duty, and vice versa; a build that conflates them will close one statute and silently leave the other open.
- **The thresholds do not line up.** Italy draws at under 14, Brazil at 16 and under, GDPR consent at up to 16. Hardcoding any one of these numbers bakes a wrong answer into two other markets. This is why the threshold is config.
- **The store block is not the whole block.** Territory removal is prospective. Existing installs keep working until a server-side region check says otherwise.
- **A web surface has no store console.** Territory settings govern the app stores only. If the same chatbot is reachable in a browser, the block or the consent flow needs its own region check there, and the territory pull does not cover it.

## Acceptance Criteria

1. **Blocked-market session test (load-bearing).** With the device region and storefront resolving to a blocked market, no conversation session can start through any path, including the guest flow. Automate for every entry point that can reach a first model response.
2. Territory-list evidence exists: a dated export or screenshot from each console showing the current market list, refreshed after any listing change.
3. Every market on the availability list has a matching row in the geo-decision register: build or block, date, owner. The test is a diff between the console list and the register; any market present in one and missing from the other fails.
4. If building: an under-threshold user in a parental-consent market cannot reach a session until the parental-consent flow completes, and a Brazilian user aged 16 or under has a linked parent account on record before first session.
5. If building: no path in the Brazilian flow accepts self-declaration alone as verification.
6. Threshold parameterization test: changing a market's age threshold is a config change, verified by a test that reads the threshold from config rather than from a literal.
7. Region-resolution failure test: an unresolvable or malformed region signal is treated as a parental-consent market for gating purposes, or the session is denied, per your recorded fail-closed rule.
8. If building: revoking parental consent ends the minor's access at the next session start, verified by a test that revokes and then attempts a session.

## Operability

The market block list is server-side config, changeable without a client release or redeploy: a market can be blocked today and unblocked the day its parental build ships. Store-listing changes ride each console's own timeline (a listing save on Play, a metadata update or next review on Apple), so sequence the server-side block first; it covers the gap while the listings catch up. When a parental-consent build launches, roll it out per market behind the same config: flip one market, watch the consent-completion and support-contact numbers, then flip the next.

## Evidence To Keep

- The dated territory pulls from both consoles, kept every time the list changes.
- The geo-decision register rows for Italy and Brazil: posture, date, owner, and the reasoning (OPS-04 defines the register).
- If blocking: server logs or test results showing the region check enforcing the block.
- If building: parental-consent records and parent-linkage records per affected user, retained per your data-retention schedule, plus the counsel input on the chosen verification method.
- The revocation-behavior decision, written down when the build ships, so a later reviewer can see withdrawal handling was designed rather than discovered.
- A per-statute element ledger. Brazil's duty has two elements (verification, linkage) and Italy's has one (consent); track each element separately and never call a statute closed on a partial.

## Related Cards

- **AGE-01:** the neutral age gate is the substrate; parental consent and linkage build on the age band it establishes.
- **AGE-06:** the sibling market-decision card (capability-driven markets such as Australia); both feed the same territory pull and the same register.
- **OPS-04:** the geo-decision register where every block-or-build call is recorded.
- **DATA-06:** owns GDPR Article 8 children's consent, the separate EU layer this card deliberately does not close.
