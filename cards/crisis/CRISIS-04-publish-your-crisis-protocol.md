# CRISIS-04: Publish Your Crisis Protocol

**Duty:** maintain a crisis protocol and publish its details on your website, where anyone can read it in a browser.
**Applies when:** your app is a companion chatbot (sustained, human-like, relationship-capable conversation) available to users in California, with more states attaching in 2027.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California | SB 243 Section 22602(b) | Live | 2026-01-01 | Maintain a crisis protocol and publish its details on the operator's website. The "evidence-based methods for measuring suicidal ideation" duty sits in Section 22603(d), which carries no date of its own and has applied since 2026-01-01; only the Section 22603(a) annual report waits for 2027-07-01, and that first report counts referrals issued in calendar 2026 (see CRISIS-09) | Private right of action under Section 22605, greater of actual damages or $1,000 per violation, plus fees |
| New York | GBL Art. 47 Section 1701 | Live | 2025-11-05 | A protocol taking "reasonable efforts" to detect and address suicidal ideation or expressions of self-harm is a condition of operating at all | AG enforcement, up to $15,000 per day |
| Oregon | SB 1546 Section 1(3)(c) | Enacted | 2027-01-01 | Publish the protocol on the operator's website (website only; in-app is Washington's duty). Referral content includes 988, contact information and a hyperlink, with a youth line for users the operator identifies as under 25 as a permitted alternative. The annual report is a website posting by December 31 for the preceding calendar year, so the first substantive one is 2028-12-31 for 2027 | Private right of action, $1,000 per violation |
| Washington | HB 2225 Section 5(3) | Enacted | 2027-01-01 | Publish on the website and in-app | Consumer Protection Act; treble damages discretionary, capped at $25,000 |
| Rhode Island | 6-63 (AI Companion Models, P.L. 2026 ch. 375 and 376) | Enacted | 2027-01-01 | A crisis protocol covering suicidal ideation and physical harm to others, with referral as soon as those expressions are detected, and annual reports to the AG from 2027-07-01. **No operator publication duty**: the AG publishes aggregated data, and the operator publishes nothing. An earlier version of this card said website and in-app | AG only, civil penalties up to $15,000 per day, fines directed to suicide prevention |
| Georgia | SB 540, O.C.G.A. Section 39-5-6(f) and (g) | Enacted | 2027-07-01 | A mandatory crisis protocol for all operators, covering severe harm and eating-disorder related self-harm, with 988 referral, measures against normalizing content and escalation procedures; a published protocol plus annual publication of aggregate crisis-referral counts | AG civil action, up to $10,000 per knowing violation, each day a separate violation for each user affected; no private right of action |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法, Article 13 | Live | 2026-07-15 | An affirmative crisis protocol: on detecting extreme emotion, generate content that comforts and encourages help-seeking; where a user faces major financial loss or clearly states an intent to self-harm, take necessary intervention measures and contact the user's guardian or emergency contact. No United States statute in this deck requires that third-party call | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000 |
| US courts | Garcia v. Character Technologies (settled 2026-01-07); Raine v. OpenAI (live) | Live | Now | A documented, published protocol is defensive evidence. The Garcia order credited missing age confirmation and reporting mechanisms, human mannerisms, and no way to exclude indecent content; Raine pleads repeated ideation met with continued engagement | Wrongful-death exposure; the First Amendment defense did not end Garcia at the pleading stage |

International note: crisis-protocol duties of this shape now run outside the United States too. China's Order No. 21 carries an affirmative protocol with a guardian-contact element, Australia reaches the space through capability codes, and Brazil's Decreto 12.880 art. 11 requires algorithmic risk assessment for services minors are likely to reach. See CRISIS-01's international note and CRISIS-03.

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

- **The evidence-based measurement element.** California Section 22603(d) says an operator "shall use evidence-based methods for measuring suicidal ideation", a duty with no date of its own, in force since 2026-01-01. Confirm whether describing an ongoing testing method satisfies the live standard, or whether the evaluation must actually have been run and recorded first. See CRISIS-09; do not describe a method you do not run.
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
- Element tracking for the California statute: maintenance of the protocol and publication of its details (Section 22602(b)) and the evidence-based measurement element (Section 22603(d)), all in force since 2026-01-01, are separate obligations. Track each; never call the statute closed on a partial.

## Related Cards

- CRISIS-09: the evidence-based measurement program this page's "how we test it" section must describe truthfully.
- CRISIS-11: region-aware referrals; list only numbers a user can actually reach, and route unknown regions to a helpline finder.
- The delivery-side cards in this group (deterministic referral delivery, the in-conversation resource card): publishing this page raises their priority, because a described safeguard has to fire.
