# DISC-03: The Minor-Suitability Notice

**Duty:** disclose, at the platform level, that your service may not be suitable for some minors.
**Applies when:** your app is a companion-style chatbot available to California users. The duty is unconditional: it is owed whether or not you know any given user is a minor.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California (US) | SB 243, Bus. & Prof. Code Section 22604 | Live | 2026-01-01 | A disclosure that companion chatbots may not be suitable for some minors, on "the application, the browser, or any other format that a user can use to access the companion chatbot platform", which is wider than a single platform-level notice. Unconditional: no knowledge-of-minor trigger, no age-gating precondition. SB 867 (Stats. 2026, Ch. 189, approved 2026-09-10) left the Section 22601 companion-chatbot definition this duty hangs on, and its three exclusions, unchanged word for word; it adds a toy definition and bars toys that include a companion chatbot (Section 22604.5, from 2027-01-01 until 2031-01-01) | Private right of action under Section 22605: greater of actual damages or $1,000 per violation, plus fees |

## Am I In Scope?

- Can California residents install and use your app? A worldwide store listing means yes unless you geo-block.
- Does your app present an AI that holds adaptive, human-like conversation and can meet a user's social needs, including sustaining a relationship across sessions? That is the statute's companion-chatbot capability territory. Probes that inform the answer: do your characters ask unprompted emotional questions, does cross-session memory personalize for engagement, do your product tiers exist for skill-building or for relationship simulation.
- If you contest the companion label, this duty still deserves attention: it needs no age detection, no stored state, and no new logic, which makes it usually the cheapest live duty on the list, and many teams ship it as a hedge while the scope question stays open. The wording of the notice interacts with that contest, though. See Design Decisions before you write the sentence.

## What Passing Looks Like

- One canonical sentence stating that the service may not be suitable for some minors.
- Conspicuous on four surfaces at minimum:
  1. The in-app consent or onboarding gate, placed above the accept action. This is the load-bearing surface: a user can install without ever reading a store listing, so the listing alone fails.
  2. Your marketing site, on a persistent element such as the footer.
  3. Both store listings (Apple App Store and Google Play descriptions).
  4. The terms and privacy pages your app links to.
- Unconditional display: every user, every session state, every region. No age gate, no detection, nothing feeds it.
- Byte-identical text on every surface.
- Display copy only: the notice adds no handlers, no stored state, and no change to any consent or purchase flow it sits inside.

Defensible defaults, with reasoning: the statute says platform-level and does not enumerate surfaces, so cover everywhere a user meets the product. The in-app gate carries the weight because it is the one surface every new user must pass through.

## Design Decisions

Builder calls:

1. **Single source of truth plus a mirror list.** Define the sentence once, as a constant in your app code. Surfaces that cannot import that constant (server-rendered pages, store metadata, an externally hosted legal site) go on a documented mirror list that travels with the constant, and every wording change updates all of them in one tracked change. Rejected: hand-writing the sentence into each surface independently. Hand-written copies will drift, and under a private-right-of-action statute the text itself is the compliance artifact.
2. **Ship now, decoupled from age work.** The statute has no knowledge trigger, so the notice needs no age gate, no detection, and no state. Rejected: sequencing it behind an age-assurance build. That converts the cheapest duty on the list into a dependent of one of the most expensive.
3. **Cover existing users through the persistent surfaces** and record that as a deliberate call. Detail in Gotchas.
4. **Store listings: use the full description field.** Google Play's short description is capped at 80 characters, which is too tight for a legal sentence plus context; append the sentence to the full description instead. On Apple, the description works, and the promotional text field is a valid above-the-fold spot if you want it more prominent. Listing edits are metadata-only: they take effect on the next listing save on Play, and on a metadata update or the next review on Apple, with no app build required. The listing pairs with the in-app gate; it never replaces it.

Counsel call:

5. **The wording.** The statute's own phrase is "companion chatbots may not be suitable for some minors."
   - Republished verbatim on your most prominent surfaces, that sentence can function as self-designating your product a companion chatbot, which matters if your position under this statute and its siblings is that you are not one.
   - Departing from the statutory phrase carries the opposite risk: an argument that your notice did not track the statute's language.
   - There is a real tradeoff either way, so treat the sentence as a deliberate decision, made once, recorded, and made with counsel if you have any.
   - This card teaches that the trap exists. It does not pick your words.

## Fail-Safe Direction

This control takes no inputs, so the invariant is that nothing can hide it: the notice renders for every user in every state, region, and configuration. If a surface fails to load the shared string, fail the build or render visibly broken rather than silently omitting the notice.

## Gotchas

- **Conspicuousness is a CSS question.** Opacity multiplies down through nested containers: a notice styled at 0.75 opacity inside a footer block at 0.4 renders at 0.3 effective, dimmer than the copyright line beside it (illustrative math, and a common failure). A flex-row parent adds a second trap: it lays a block child beside its siblings rather than above them, and ignores the child's vertical margins. Place legal notices as siblings of dim containers, with their own styling, and in the consent flow place the notice above the accept action so it is read before consent.
- **Existing users never see a new in-app notice.** If your consent modal shows once per install, everyone who installed before this shipped already has the flag set and skips the modal forever.
  - Cover that cohort with the persistent surfaces (site, listings, legal pages) and write it down as a deliberate compliance call: the statute asks for conspicuous platform-level notice, and a persistent notice provides it without demanding re-consent.
  - Never reset an unrelated consent flag to force a re-show; that re-triggers whatever the flag actually governs, such as data-sharing consent, which is a worse outcome than the gap.
  - If you want existing users to see an in-app notice sooner, gate a lightweight one-time banner on its own separate seen-flag.
- **The statutory phrase can label you.** Covered under Design Decisions, restated here because it is the trap most likely to be walked into by whoever pastes the statute into the footer at 5 pm on a Friday.
- **Localization multiplies the surfaces.** If your app ships in more than one language, each locale needs its own canonical string with the same single-source treatment, and the byte-identity check runs per locale. The wording decision is also per language: a translation can reintroduce the label the source sentence was decided around, so freeze the decided source string first and route translations through the same review that produced it.

## Acceptance Criteria

1. **Byte-identity check (load-bearing).** Diff the sentence on every surface against the single source of truth; all copies must be byte-identical. Automate it for the surfaces in your repo; keep a release checklist step for store consoles and externally hosted pages.
2. Fresh-install flow renders the notice in the consent gate above the accept action. Give the notice element a stable test id so the check is automated, not eyeballed.
3. Conspicuousness is asserted, not assumed: the rendered notice's effective opacity and contrast are at least those of the adjacent legal links, verified as computed style in a browser test.
4. No conditional path can suppress the notice: no feature flag, age signal, locale, or experiment reaches it.
5. Consent-flow regression: the notice is display-only; accept and decline behavior are unchanged.
6. Freeze test on the decided string: once the wording decision is made, a test pins the exact bytes so nobody edits, "improves," or localizes around it without tripping the same review that produced it.
7. Post-publish confirmation: both store listings and both legal pages show the sentence; screenshots are date-stamped.

## Operability

No kill switch: this is static copy with no runtime behavior to disable. The operational event is a wording change, and it is a mini-release of its own: change the constant, re-paste the identical text to every mirror surface, re-run the byte-identity check, and keep the mirror list in the change description so a reviewer can confirm all surfaces moved together. There are no ordering constraints between surfaces; each ships on its own pipeline. Remember the client copy reaches users on your normal app release path, while the site and listings update immediately, so run the consistency check again once everything is live.

Rollback is trivial by design: the whole build is additive display copy, so reverting means deleting it. No schema, no migrations, no stored state, and nothing else should ever reference the constant.

## Evidence To Keep

- The mirror list: a documented enumeration of every surface carrying the sentence, stored next to the constant.
- Dated screenshots of each surface live, refreshed whenever the wording changes.
- The byte-identity check result for each release.
- The wording decision: what was chosen, who made the call, when, and the counsel input if there was any.
- The existing-user coverage decision, written down as deliberate rather than discovered later as an oversight.
- A surface ledger. This is one statute but four-plus placements: track which are live and which remain owed, and never report the duty closed on a partial.

## Related Cards

- **DISC-06:** other disclosure lines land on the same consent surface; keep them one calm disclosure cluster, with every legal string in the same constants module as this one.
- **AGE-01:** the age gate is deliberately decoupled from this notice; nothing here waits on it or reads from it.
