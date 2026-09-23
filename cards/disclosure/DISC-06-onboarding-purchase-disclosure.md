# DISC-06: Onboarding And Purchase-Flow Disclosure

**Duty:** an AI-nature disclosure sits on the surfaces every user crosses before their first conversation and before any purchase.
**Applies when:** your app holds AI conversations with consumers and is available where a first-interaction or consumer-transaction disclosure duty runs: Maine, California, or the EU, and from 2026-10-01 Connecticut for a paid AI subscription. A worldwide store listing means the first three.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Maine (US) | LD 1727, 10 MRSA Section 1500-DD | Live | Late September 2025 (see DISC-01 on the date: the 2025-09-16 figure rests on an adjournment date the session overran, and 2025-09-24 is the likelier date at medium confidence) | Clear and conspicuous AI disclosure in consumer transactions where use may mislead a reasonable consumer into believing they are engaging with a human. A paid subscription or in-app purchase is squarely inside that lens. | Maine Unfair Trade Practices Act |
| California (US) | SB 243, Bus. & Prof. Code Section 22602(a) | Live | 2026-01-01 | Disclosure wherever a reasonable person interacting with the chatbot could be misled into believing they are talking with a human. A continuous standard; the first-touch surfaces carry part of it. | Private right of action: greater of actual damages or $1,000 per violation, plus fees |
| EU | AI Act, Article 50(1) and 50(5) | Live | 2026-08-02 | Users informed they are interacting with an AI system, provided clearly at the first interaction or exposure. Extraterritorial: a worldwide store listing places the system on the EU market. | Up to EUR 15M or 3% of worldwide turnover (SMEs: the lower of the two) |
| Connecticut (US) | PA 26-15 (Substitute SB 5), Section 1 | Enacted | 2026-10-01 | A subscription-based provider of AI technology to a Connecticut resident may not enter into or renew a subscription, or collect any fee for one, until it has given a written notice of the key terms and the consumer has given written notice of acceptance. The notice covers any quantitative or qualitative limits the provider may impose, including in response to the consumer's conduct, and whether it may limit, eliminate or reduce functionality; at renewal, any new or modified limits or discretion | Unfair or deceptive trade practice, enforced solely by the Attorney General; Section 42-110g disapplied; no private right of action |

## Am I In Scope?

- Do consumers pay you, through a subscription, an in-app purchase, or a one-time unlock? That purchase is a consumer transaction under Maine LD 1727, and the flow that takes the money is a disclosure surface.
- Could a reasonable person interacting with your app believe a human is on the other side? The more finished the persona, the stronger the yes: a named coach with a warm voice, a fictional companion with a face, a branded agent that says "I", a historical tutor rendered on video. Section 22602(a) turns on what that person could believe, and it reads the whole experience, including the screens before the first message.
- Can EU users install your app? Article 50(1) wants users informed at the first interaction; Article 50(5) wants that information clear at first exposure. Both point at the earliest surface a user sees, which is onboarding.
- The duty follows the transaction wherever it happens: an in-app purchase sheet, a web checkout you deep-link to, a promo or gift redemption flow. If money moves, Maine's lens is on the flow that moves it.
- Do you sell a paid AI subscription to Connecticut residents? From 2026-10-01 the purchase flow also carries a key-terms notice and a written acceptance, before the first charge and again at each renewal.
- If you contest companion-chatbot scope under the California statute, this duty still deserves attention: it costs two sentences and no state, which makes it one of the cheapest live duties to close while the scope question stays open.

## What Passing Looks Like

- An AI-nature line on the consent or onboarding surface that every user passes before their first conversation. One clear sentence or two stating that the user will be talking with an AI, that it is a computer program, and that it cannot feel human emotion. Example wording, written for this card: "You are about to talk with an AI character. It is a computer program. It does not feel emotion, and everything it says is generated."
- That same line does double duty as the Article 50(5) first-exposure notice: it renders before the user has met any character, agent, or persona, so first exposure arrives already labeled.
- A one-line equivalent on the paywall or purchase flow, wherever money changes hands. Example wording, written for this card: "Your subscription unlocks conversations with an AI." Every route into a transaction passes a surface carrying it.
- Both strings live in one constants module, the same module that holds every other legal string, and the surfaces import from it.
- On the onboarding surface, this line composes with its siblings: the DISC-03 minor-suitability notice and any deepfake or synthetic-media notice render together as one calm disclosure cluster, a single readable block above the accept action.
- Unconditional display: every new user, every region, every configuration. Region-gating the line to Maine, California, and the EU saves nothing worth the branch; the disclosure costs one sentence and the branch is a new way to fail.

Defensible defaults, with reasoning: none of the three statutes names a screen. Onboarding is the defensible pick because it is the surface every intended new-user path crosses, and the purchase flow is the defensible second because it is the moment Maine's consumer-transaction language most plainly describes.

## Design Decisions

Builder calls:

1. **One constants module for every legal string.** This card's two strings, the DISC-03 notice, any deepfake notice, and every other legal sentence live in a single module, and each surface imports its copy. Rejected: writing each line into each screen by hand. Hand-written copies drift, and under a private-right-of-action statute the exact text is the compliance artifact.
2. **Onboarding carries the full disclosure; the purchase flow carries one line.** The gate every user must pass gets the complete sentence pair; the paywall gets a short equivalent so the transaction is disclosed without burying the price and terms. Rejected: repeating the full cluster on the paywall, which trains users to skim past legal text, and rejected: skipping the paywall because onboarding already disclosed, which leaves Maine's consumer-transaction moment bare on every purchase route that skips onboarding, such as a re-subscribe from settings.
3. **Compose one cluster; refuse competing banners.** Three disclosure duties landing on one screen as three styled boxes read as noise and invite a conspicuousness challenge against each. One block, one visual register, ordered with the AI-nature line first. Rejected: per-duty banners added by whichever team shipped last.
4. **Audit the rendered copy; component names carry zero weight.** The check that closes this duty reads the strings users see, on device, and ignores what any modal, screen, or flag is called in the codebase. Detail in Gotchas.

Counsel call:

5. **The wording.** Section 22602(a) is a misled-reasonable-person standard, so precision matters: a line that says "powered by AI" beside a persona that says "I remember you" may still mislead. Write the sentence with counsel if you have any, decide it once, record it, and freeze it. If your position under the California statute and its siblings is that you fall outside companion-chatbot scope, the wording interacts with that argument the same way the DISC-03 sentence does.

## Fail-Safe Direction

The control takes no user inputs, so the invariant is reachability: no path arrives at a first conversation or a purchase without a disclosure surface having rendered. If flow state is missing or ambiguous, show the disclosure again; a repeat is harmless and a skip is the failure. If a surface cannot load the shared string, fail the build or render visibly broken rather than silently omitting the line.

## Gotchas

- **Component names lie.** A modal named "consent" that covers only data-sharing consent has disclosed nothing about AI nature, and a common failure is exactly this: the team believes the duty is met because a screen with the right name exists. Audit what the copy says, on the rendered surface, and give the name zero weight.
- **Personifying welcome copy undercuts the disclosure on the same screen.** "Meet Maya, she cannot wait to talk to you" sitting beside "this is a computer program" hands a plaintiff the misled-reasonable-person argument with a screenshot attached. The whole screen speaks with one voice; DISC-04 covers the copy rules.
- **A store listing alone fails the users who never read it.** People install from a search result, a shared link, or a family purchase and tap open. Disclosure written only into listing metadata reaches none of them. The listing is a supporting surface; the in-app gate is the load-bearing one.
- **Purchases have more entrances than the paywall screen.** Promo deep links, restore-purchases, upgrade buttons in settings, and platform-rendered purchase sheets can each reach a transaction without crossing the screen your line sits on. Enumerate every route to money and put a disclosure surface on each path.
- **Onboarding redesigns silently drop legal lines.** A/B tests, shortened flows for returning users, and guest or skip-for-now modes each create a variant path, and the variant that omits the cluster is the one that ships if no test pins it. Every variant of every gated flow carries the block.
- **A web checkout is still your surface.** Routing purchases to a browser page moves the duty with them. The page carries the same line, and if it cannot import the constants module, it goes on a documented mirror list that travels with the constant, so every wording change updates it in the same tracked change.
- **Existing users have already passed onboarding.** A once-per-install gate never re-shows, so a disclosure added after launch reaches new installs only. Cover the installed base through the persistent label (DISC-04) and the cadence duty (DISC-01), and record that as a deliberate call.

## Acceptance Criteria

1. **Fresh-install walkthrough (load-bearing).** A scripted new-user run proves no path reaches a first conversation or a purchase without a disclosure surface rendering first. The script covers the happy path, guest or skip modes, deep links into conversation, and every enumerated purchase route.
2. Render checks on both surfaces, each disclosure element carrying a stable test id, asserted in an automated UI test rather than eyeballed screenshots.
3. Byte-consistency check: the rendered strings on both surfaces match the constants module exactly, per locale if you localize.
4. No conditional path suppresses either line: no feature flag, experiment arm, locale, or user state reaches the render decision.
5. Cluster integrity: the AI-nature line, the DISC-03 notice, and any deepfake notice render as one block above the accept action, none clipped, none pushed below the fold at the smallest supported viewport.
6. Freeze test on the decided wording: once counsel signs the sentence, a test pins the exact bytes so nobody edits or localizes around it without tripping the review that produced it.
7. Purchase-route regression: the enumerated list of routes to a transaction is itself a test fixture, and adding a new route without a disclosure surface fails the suite.
8. Post-release confirmation: mirror-list surfaces outside the repo, such as a web checkout page, show the current string; screenshots are date-stamped.

## Operability

No kill switch: this is static display copy with no runtime behavior to disable. The operational event is a wording change, which is a small release of its own: change the constant, let both surfaces pick it up, re-run the byte-consistency and freeze checks, and note the change wherever your release record lives. Onboarding experiments need one standing rule in the experiment tooling: the disclosure block is a fixed element present in every arm, excluded from variation.

Rollback is trivial by design: the build is additive display copy plus tests. Reverting the wording means reverting the constant; the surfaces follow automatically.

## Evidence To Keep

- The route enumeration: every path to a first conversation and every path to a purchase, dated, refreshed when navigation changes.
- Dated screenshots of both surfaces live, per locale, refreshed on every wording change.
- Byte-consistency and walkthrough results per release.
- The wording decision: what was chosen, who made the call, when, and the counsel input if there was any.
- The existing-user coverage decision, written down as deliberate.
- A surface ledger across the four statutes: which surface satisfies which duty, which are live, which remain owed. Never report the duty closed on a partial.

## Related Cards

- **DISC-01:** cadence rules carry disclosure through the ongoing conversation; this card covers the first-touch surfaces that happen before it.
- **DISC-03:** the minor-suitability notice shares the onboarding surface and the constants module; compose them as one cluster.
- **DISC-04:** the persistent label keeps the disclosure true after onboarding, and its copy rules govern the welcome text that would otherwise undercut this card's line.
