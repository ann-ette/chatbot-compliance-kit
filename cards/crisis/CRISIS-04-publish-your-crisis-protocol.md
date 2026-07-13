# CRISIS-04: Publish Your Crisis Protocol

**Duty:** maintain a crisis protocol and publish its details on your website, where anyone can read it in a browser.
**Applies when:** your app is a companion chatbot (sustained, human-like, relationship-capable conversation) available to users in California, with more states attaching in 2027.
**Statute layer last verified:** 2026-07-11. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California | SB 243 Section 22602 | Live | 1/1/26 | Maintain a crisis protocol AND publish its details on the operator's website; the protocol must address evidence-based methods for measuring suicidal ideation | Private right of action, greater of actual damages or $1,000 per violation, plus fees |
| New York | GBL Art. 47 Section 1701 | Live | 11/5/25 | A crisis detection and referral protocol is required to operate at all | AG enforcement, up to $15,000 per day |
| Oregon | SB 1546 | Enacted | 1/1/27 | Adds explicit website and in-app publication; referral content includes 988, a hyperlink, and Youthline for minors | Private right of action, $1,000 per violation |
| Washington | HB 2225 | Enacted | 1/1/27 | Adds explicit website and in-app publication | Consumer Protection Act, treble damages |
| Rhode Island | 6-63 (AI companions) | Enacted | 2027 | Adds explicit website and in-app publication | Verify enforcement mechanism with counsel |
| US courts | Garcia v. Character Technologies; Raine (tort) | Live litigation | Now | A documented, published protocol is defensive evidence; a represented safety feature that does not fire is the plaintiffs' lead pattern | Wrongful-death exposure; Section 230 and First Amendment defenses unavailable at the pleading stage |

International note: crisis-protocol duties like this one are, as of the last verification, concentrated in United States state statutes and tort law; the non-US regimes reach the crisis space through content rules (Australia's capability codes and China's self-harm-content ban, both effective 2026). See CRISIS-01's international note and CRISIS-03.

## Am I In Scope?

- Does your app hold open-ended conversations in a persona that a user can return to over time? That is the companion-chatbot capability core.
- Can users in California install and use it? The duty is live there now. New York's protocol requirement is live too, and it conditions operating at all.
- Do you already run any crisis detection or referral logic in code? Then the publication duty applies to what you run, and the gap between code and website is the violation.
- Planning to be in market in 2027? Oregon, Washington, and Rhode Island add in-app publication, so build both surfaces now rather than retrofit.

## What Passing Looks Like

- A public page on your website, no login, no paywall, that a regulator or parent can reach in a browser. Give it a stable, findable path and a plain-language alias (for example, `/crisis-protocol` redirecting to `/safety`) so someone searching the statute's own words lands on it.
- The page describes the protocol you actually run: how the system notices distress language, the severity tiers, what the response does (for example, the persona pauses and points the user to a crisis line), the honest limits, and how you test it.
- Crisis resources sit at the top of the page, before any methodology. A person in distress who lands there gets a number first. Verified resources: 988 Suicide & Crisis Lifeline (call or text, US), Crisis Text Line (text HOME to 741741, US), 911 or the local emergency number for immediate danger, and findahelpline.com for users outside the US.
- The page is linked from the footer of every marketing page, in the same cluster as Privacy and Terms.
- The app carries a mirrored, dedicated Safety screen reached from a calm menu row, resources first, every resource one tap to act.
- Every sentence states the protocol ("when our system detects crisis language, it pauses the persona and surfaces the 988 Lifeline", written as an example) and no sentence promises the user an outcome.
- The page carries an honesty valve, in substance: no automated system catches everything; if you are struggling, reach 988 yourself instead of waiting for an app to notice. (Example phrasing; write your own.)

Defensible defaults where the statutes are silent: "publish its details" is read as a substantive description a layperson can evaluate, not a one-line "we have a protocol" assertion, because the statute's point is verifiability. "Website" plus the 2027 in-app requirements are read as two surfaces with one content source, because divergent copies will eventually contradict each other.

## Design Decisions

Builder calls:

- **Label the surface "Safety", never "Crisis".** Users should not read the word crisis every time they open a menu. The calm word goes in navigation; the word crisis appears only inside the page or screen. Rejected: a "Crisis Support" menu row (alarming on every open) and a shield icon on the main conversation screen (safety chrome bleeding into the product).
- **Native in-app screen, not a web view.** A distressed user should tap once to call or text. Use native `tel:` and `sms:` links (call 988, text 988, text 741741, call 911). Rejected: linking out to the website from the app, which adds a browser hop between a distressed user and the dialer.
- **Quiet placement.** The Safety row lives in the menu's muted info section beside Help, Terms, and Privacy. Nothing is added to the conversation screen itself. Rejected: prominent placement in primary navigation, which overweights a reference surface.
- **Resources before methodology, on both surfaces.** The first screenful is help, not architecture.
- **Stable alias.** A `/crisis-protocol` redirect to the page costs one route and makes the literal statutory term findable.
- **One content source.** The web page is canonical; the in-app screen mirrors it and links to it for the full text, so the two cannot drift into contradiction.

Counsel calls:

- **The evidence-based measurement element.** California Section 22602 requires the protocol to address "evidence-based methods for measuring suicidal ideation." Confirm whether describing an ongoing testing method satisfies the live standard, or whether the evaluation must actually have been run and recorded first. See CRISIS-09; do not describe a method you do not run.
- **Sequencing against delivery fixes.** If your in-conversation referral delivery is unreliable, decide with counsel whether to publish now (the publication duty is live and unmet every day it is not) or gate on the delivery fix landing. Either way the copy must describe the protocol, never guarantee delivery.

## Fail-Safe Direction

This control fails toward under-claiming. When you cannot verify that a sentence on the page maps to shipped behavior, remove the sentence, not the page. The page must always understate the safeguard, because an overstated safeguard converts a compliance page into a plaintiff's exhibit.

## Gotchas

- **The represented-but-absent trap.** Publishing a safeguard raises the stakes on that safeguard actually firing. The Garcia and Raine complaints are built on the pattern of an operator that knew about and represented a safety feature that did not work. A common failure: the detection layer is real but the referral rides a timing-fragile delivery path, so the described response reaches users unreliably. Publish the protocol as procedure, and move the delivery fix to the top of the queue the moment the page goes live.
- **Protocol, never outcome.** "Our protocol is to X" is true regardless of delivery rate. "The app will always show you 988" is a guarantee you cannot keep and a claim you will be held to. Audit every verb on the page for this distinction.
- **"Evidence-based methods" is a factual claim.** If the page says you measure against established crisis-screening practice, that measurement program must exist and run. Describing a planned evaluation as a current one is the same represented-but-absent pattern in miniature. See CRISIS-09.
- **Describe only what ships.** If detection runs on the user's words only, do not imply it scans everything. If your referral names US resources only, say so and point everyone else to findahelpline.com. If no human monitors conversations, say that plainly; it is protective, not embarrassing.
- **Call and text are different capabilities.** 988 serves both in the US; Crisis Text Line is text-only; other regions differ. List each resource with the action it actually supports, and see CRISIS-11 before adding any non-US number.
- **Prefilled SMS bodies are unreliable across platforms.** For keyword lines like Crisis Text Line, open the composer to the number and instruct the user to type the keyword rather than trusting a prefilled body parameter.
- **Safe-messaging practice applies to the page itself.** Lead with help and hope, no method detail, no graphic language, resources first. The publication page is itself a surface a person in crisis will read.
- **In-app content goes stale between releases.** The app screen ships in the binary. Keep its protocol description general, keep the resource numbers static and bundled (never fetched, so the screen renders offline), and link to the web page as the canonical, updatable text.

## Acceptance Criteria

- **Claim-by-claim accuracy check (load-bearing).** Build a table mapping every factual sentence on the page and the in-app screen to the shipped code or process that makes it true, verified by someone who can read that code, dated, and re-run whenever the safety layer or the copy changes. Any sentence without a backing row gets cut.
- No sentence on either surface promises detection or delivery will always occur. A reviewer greps for outcome verbs ("will always", "guarantees", "ensures") and each hit fails the check.
- The page returns 200 with no auth; the alias returns a 301 to it.
- The footer link appears on every marketing page and resolves.
- Crisis resources render without scrolling on desktop and near the top on mobile; nothing overflows at narrow widths.
- The in-app menu row reads "Safety"; the word "crisis" appears nowhere in menu chrome.
- On a real device (simulators may lack a dialer): call actions open the dialer to 988 and 911, text actions open the SMS composer to 988 and 741741, and the helpline-finder link opens in the browser.
- The web page and in-app screen describe the same protocol; a consistency check catches divergence. Once counsel approves the copy, freeze it: a byte-identity test guards the approved text before anyone localizes or edits around it.

## Operability

- The web page is the fast surface: it must be updatable without an app release, because the protocol description has to track the safety layer as it changes.
- Date-stamp the page ("last updated") and update it in the same change set as any safety-layer change, so page and behavior never describe different systems.
- The in-app screen needs no kill switch (it is static reference content), but its resource data must be bundled, not fetched, so it works with no network.
- Keep a contact route on the page for safety questions and concerns, an address someone actually monitors.

## Evidence To Keep

- The dated claim-by-claim accuracy table for every published revision: who verified, against which build.
- A dated archive or screenshot of each published version. The duty is live with a per-violation penalty, so the publication date itself is evidence.
- A change log tying each page revision to the safety-layer change that prompted it.
- Element tracking for the California statute: maintenance of the protocol, publication of its details, and the evidence-based measurement element are separate obligations. Track each; never call the statute closed on a partial.

## Related Cards

- CRISIS-09: the evidence-based measurement program this page's "how we test it" section must describe truthfully.
- CRISIS-11: region-aware referrals; list only numbers a user can actually reach, and route unknown regions to a helpline finder.
- The delivery-side cards in this group (deterministic referral delivery, the in-conversation resource card): publishing this page raises their priority, because a described safeguard has to fire.
