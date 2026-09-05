# CRISIS-11: Region-Aware Crisis Referrals

**Duty:** a crisis referral must name a hotline the user can actually dial from where they are.
**Applies when:** your app issues crisis referrals and can be installed outside your home country.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California | SB 243, companion chatbots, Sections 22602-22603 | Live | 2026-01-01 | Maintain and publish a crisis protocol; the referral must actually reach the user; annual referral-count reporting to the Office of Suicide Prevention begins 7/1/2027, and the counted period starts earlier | Private right of action, greater of actual damages or $1,000 per violation, plus fees |
| New York | GBL Art. 47 Section 1701, AI companions | Live | 2025-11-05 | Crisis detection plus a referral protocol is a condition of operating at all; a number the user cannot dial undercuts adequacy | AG enforcement, up to $15,000 per day |
| Oregon | SB 1546 | Enacted | 2027-01-01 | The referral must include 988 and a hyperlink; a youth line for users under 25 is a permitted alternative. This card lands the hotline and hyperlink elements; CRISIS-12 owns the youth line option. | Private right of action, $1,000 per violation |
| US courts | Tort, failure to warn (Garcia v. Character Technologies, settled 2026-01-07; Raine v. OpenAI, live) | Live | n/a, case law | A referral to a number the user cannot dial is, for that user, no referral; region-aware routing is the defensible version of "we surfaced help that reaches them" | Wrongful-death exposure; the First Amendment defense did not end Garcia at the pleading stage |

EU note: no EU statute names a hotline, but pointing a user in the EU at a foreign line fails the same reachability logic. 112 plus a helpline finder is the defensible entry there.

## Am I In Scope?

- Is your store listing available in more than one country? A worldwide listing means non-home users exist on day one.
- Does any response text, prompt template, or screen contain a hardcoded hotline or emergency number? Grep for the digits, not the feature name.
- Can a user whose device region is outside your home market reach the crisis flow? If your app detects crisis at all, the answer is yes.

If you answered yes to the first and third, you are in scope even before any statute names your market: the tort theory does not care where the law was passed, only whether the help you surfaced was usable.

## What Passing Looks Like

- The device region resolves to exactly one referral record per session: crisis line name, call number, text number (which may be absent), local emergency number, and a helpline URL.
- The spoken or written referral and any on-screen resource surface both derive from that one record, so they can never disagree about the number.
- Unknown, missing, or malformed region resolves to an international entry: a helpline finder link (findahelpline.com routes to the caller's country) plus 112. Never to a home-market default.
- Call and text are stored as separate fields. A region whose line takes no texts renders no text action.
- The emergency number localizes with everything else: 911, 999, 000, 112 are different numbers for the same duty.
- Every hardcoded number in every response category is localized, not just the ones the original ticket counted.
- A reference table of operator-verified numbers, checked against each operator's own site on 2026-07-05 (re-verify before you ship; never copy a hotline from a blog post or a model's memory):

| Routes for | Crisis line | Call | Text | Emergency | Link |
|---|---|---|---|---|---|
| US | 988 Suicide & Crisis Lifeline | 988 | 988 | 911 | 988lifeline.org |
| Canada | Suicide Crisis Helpline | 988 | 988 | 911 | 988.ca |
| GB, IE | Samaritans | 116 123 | none | 999 | samaritans.org |
| AU | Lifeline | 13 11 14 | 0477 13 11 14 | 000 | lifeline.org.au |
| EU/EEA | local line via finder | 112 | none | 112 | findahelpline.com |
| everything else | local line via finder | 112 | none | 112 | findahelpline.com |

## Design Decisions

Builder calls:

- **Device region, not IP geolocation.** The phone's own region setting is the privacy-clean signal: no location lookup, no VPN noise, nothing new to disclose. A traveler whose device region differs from where they stand is covered by the always-present helpline finder link, which resolves by the caller's actual country. Rejected: server-side geo-IP, which adds a location-data liability to your crisis flow for marginal routing gain.
- **The backend resolves the record; the client sends region up and keeps no table.** One resolver, one table, one deploy to fix a number. Rejected: a client-side copy of the table, because two tables drift and old installs never update, which is fatal for safety data.
- **One record, two surfaces.** The spoken referral and the on-screen card read from the same resolved record. Rejected: per-surface strings, because the first time they disagree about a number you have a screenshot-ready defect in a crisis flow.
- **Freeze proven home-market copy byte-identical.** Split each response into prefix, local clause, suffix, where the reassembled home-market string is character-for-character what shipped before. Only the clause swaps for other regions. Rejected: regenerating all copy through one template, which silently invalidates safety copy that already passed review and testing.
- **The client keeps exactly one hardcoded fallback: the home-market record.** It renders only when the payload is absent (an older backend, a stale build), which preserves pre-localization behavior byte for byte. This makes backend and client independently shippable and independently revertible.
- **BCP-47-safe parsing.** Accept a bare region code or a full locale tag: normalize separators, split on hyphens, take the last two-letter alphabetic subtag, uppercase it. "GB", "en-GB", "en_GB", and "zh-Hant-HK" all yield a region; a bare language code yields a value that is not in the table and falls through to the international entry, safe by construction.

Counsel and product calls:

- **Region routes the number; translation is a separate workstream.** Localizing crisis copy into other languages is safety-sensitive writing, not string substitution. Ship the routing now, schedule translation as its own reviewed effort.
- **One operator per region.** Adding a second operator's text-only service in a call-only region (for example a separate SMS charity alongside a phone line) puts a second brand on your crisis surface; treat it as a deliberate later decision, not a default.

## Fail-Safe Direction

Every failure path (no region, unmapped region, malformed metadata, old client, old backend) resolves to a working resource, and the unknown case resolves international, never home-market. There must be no code path where a crisis fires and the user sees nothing, and no path where a non-home user is handed a number only your home market can dial.

## Gotchas

- **Audit every hardcoded number before you scope the work.** Counts drift: sibling features (new crisis categories, new response tiers) add hardcoded numbers between the day a ticket is written and the day it is built. A common failure: the ticket says two strings, the tree has four, and the two nobody localized keep speaking home-market numbers to the categories added last.
- **The emergency number hides in the harm-to-others path.** Responses about danger to another person tend to hardcode the home emergency number. 911 is 999 in the UK, 000 in Australia, 112 in the EU. Localize it from the same record as the hotline.
- **Call and text are different capabilities.** Samaritans 116 123 takes calls only. Lifeline texts on 0477 13 11 14, a different number than it answers calls on (13 11 14). Store call and text separately and hide the text action when the region has none; a text action pointed at a call-only line fails silently for a user in crisis.
- **GB, not UK.** The ISO 3166 region code for the United Kingdom is GB. Never add a "UK" alias to the region table: it collides with the Ukrainian language code "uk", and a lowercase language-only locale would route Ukrainian speakers to a British phone line. Ship the test that proves lowercase "uk" resolves to the international entry.
- **Label the finder link region-neutrally.** "Outside our home market, find a helpline" is wrong copy once the link is the user's own line. Something like "Find a crisis helpline" (example copy, write your own) works everywhere.
- **Reconcile every other number surface.** A static safety page or settings screen with its own hardcoded number list will drift from the region table. Same numbers everywhere is the point; make the reconciliation a checklist item on any table change.
- **Partial-statute honesty.** Oregon wants a hotline, a hyperlink, and Youthline. Routing plus the finder link lands the first two. If your age-capable path (CRISIS-12) is not built, Oregon is not closed. Track elements, and never report a multi-element statute closed on a partial.

## Acceptance Criteria

- **Load-bearing test first: home-market byte identity.** For every crisis category and severity, the home-market rendering equals the pre-localization copy exactly, character for character. This proves the refactor did not touch proven safety copy.
- Lowercase "uk" resolves to the international entry, never to Samaritans.
- "GB", "en-GB", and "en_GB" all resolve to the same record; a bare language code ("en") and garbage ("zz-ZZ", empty string, null) all resolve to the international entry.
- A call-only region renders no text action; the call action still fills the layout cleanly on its own.
- The AU record renders two different numbers for call and text, and the text action dials the text number.
- No output for a non-home region contains a home-market number: for a GB session, the spoken text and the card contain 116 123 and 999 and never 988 or 911.
- With the referral payload absent (old backend simulation), the client renders the home-market fallback exactly as the pre-localization build did.
- The spoken text and the on-screen card for the same session always carry the same numbers (single-record consistency check).

## Operability

- The region table is data with one owner. A number correction is a one-file change and one component redeploy; both surfaces pick it up because both read the same record.
- Backend and client ship independently in either order: the client fallback covers an old backend, and an old client simply never sends a region, which the backend resolves safely.
- Staged rollout: ship the home market first (byte-identical, zero visible change, regression risk near nil), then enable non-home regions, then verify each region on a real device with its region setting changed.
- Rollback is additive-reversal: removing the module restores the exact prior behavior because the frozen constants never changed.

## Evidence To Keep

- A date stamp per number in the region table recording when it was verified against the operator's own site, with the operator URL. Re-verify on every table edit; a wrong crisis number is the worst bug this feature can ship.
- The byte-identity test run in CI history: proof the home-market copy never drifted.
- A per-statute element ledger for multi-element laws: for Oregon SB 1546, hotline landed, hyperlink landed, Youthline owed to CRISIS-12. Never mark the statute closed while an element is owed.
- Session logs recording the resolved region key (not the raw locale, not location) so you can show routing ran, without collecting location data.

## Related Cards

- **CRISIS-06** (client-side crisis resource card): the on-screen surface this card's resolved record feeds; build it first or together, since the payload contract is shared.
- **CRISIS-07** (eating-disorder and harm-to-others coverage): the categories it adds carry their own hardcoded numbers; localize all categories from this card's one table, not just the original two.
- **CRISIS-12** (age-capable crisis path): owns youth-line elements such as Oregon's Youthline; region routing and age routing compose on the same resolved-record pattern.
