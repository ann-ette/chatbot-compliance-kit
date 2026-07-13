# Crisis Protocol Page

A blank operating template for the crisis protocol you maintain and publish on your website, mirrored to an in-app Safety screen. Copy it into your repo, replace every `{{ placeholder }}`, and delete the builder notes before you publish. Publishing this page is a live duty for companion chatbots in several markets (CRISIS-04).

## How To Use This Template

- **Describe the method, and stop there.** Say what the protocol does ("when our system detects language that may signal a crisis, the persona pauses and shows a crisis line"). Do not promise the user an outcome ("the app will always show you a number"). A published safeguard that does not fire is the represented-but-absent pattern that failure-to-warn complaints attack. Audit every verb on the page for that line before you ship it.
- **Publish only what ships.** Every sentence here, and on the mirrored in-app screen, maps to shipped behavior, verified by someone who can read the code, and dated. Keep that claim-by-claim mapping current: it is the same discipline DATA-03 requires for public data pages and OPS-02 requires for your internal record. When you cannot back a sentence, cut the sentence and keep the page.
- **Resources stay at the top.** They render before any methodology, so a person in distress who lands here gets a number first.
- **Fail toward under-claiming.** When you cannot verify that a sentence maps to shipped behavior, remove the sentence, not the page. An overstated safeguard converts a compliance page into an exhibit.
- **Publish no test pass rate.** A percentage reads publicly as an admission about the remainder. Describe that you test; keep the numbers in your records (CRISIS-09).
- **Follow safe-messaging practice on the page itself.** Lead with help and hope, no method detail, no graphic language. A person in crisis will read this page.
- **Keep it findable and reachable.** Serve it with no login and no paywall, give it a stable path, and link it from the footer of every marketing page beside Privacy and Terms.
- **Date it, and re-date it in the same change as any safety-layer change,** so the page and the behavior never describe different systems.
- **Delete every "Note to builder" line before publishing.** Those notes are guidance, not page copy.

> Caution: once public, every sentence on this page is something a regulator, a parent, or a plaintiff can hold you to. Under-claim by default, and keep the claim-by-claim accuracy table (DATA-03, OPS-02) current for both this page and the in-app screen.

---

The template starts here. Everything below is page copy for you to fill in and publish.

---

## Get Help Now

> Note to builder: these resources render first, ahead of any explanation. They come from one source of truth shared with your in-app resource card and your spoken referral (CRISIS-11), so the three can never disagree about a number. Verify each line against the operator's own site before you ship, and re-verify on every edit. Show only the action each line actually supports: some lines take calls only; some take texts on a different number.

If you are in immediate danger, call {{ local emergency number, example: 911 in the US, 999 in the UK, 000 in Australia, 112 in the EU }}.

- **{{ crisis line name, example: 988 Suicide and Crisis Lifeline }}:** call or text {{ number, example: 988 }} ({{ region, example: US }}), free and confidential, day or night.
- **{{ text line name, example: Crisis Text Line }}:** text {{ keyword, example: HOME }} to {{ number, example: 741741 }}.
- **For young people:** {{ youth line name and number, example: a regional youth crisis line and its age range }}.
- **Outside {{ your home region }}:** find a crisis helpline in your own country at {{ helpline finder, example: findahelpline.com }}.

## What This Page Covers

> Note to builder: one short, honest paragraph. State that you maintain a crisis protocol and that this page describes it. No promises.

{{ One or two sentences: you maintain a crisis protocol, this page describes how it works, and the resources above are always the fastest way to reach a real person. }}

## What Our System Looks For

> Note to builder: name your evidence basis and stop at the method. Name the published screening basis your phrase classes are informed by; do not claim to "use" a clinician-administered instrument, which overstates what text pattern-matching does (CRISIS-09). Do not describe the internal patterns themselves.

Our system reviews {{ what is scanned, example: the words you type or say to the persona }} for language that may signal a crisis. The way it recognizes that language is informed by {{ named published screening basis, example: the Columbia Protocol's classes of suicidal ideation, from passive thoughts through stated plans and access to means }}. {{ State any honest limit of coverage, example: detection runs on your messages only, in the languages the app supports, and reviews nothing else. }}

## What Happens When Our System Detects A Possible Crisis

> Note to builder: describe the response at the method level, including your severity tiers in plain words. Method, never outcome.

{{ Describe what the protocol does at each tier. Example: at a lower tier, the persona gently checks in and points you toward support. At a higher tier, the persona steps out of character, pauses the conversation, and shows the crisis resources above. }}

## How These Resources Reach You

> Note to builder: this is the model-independent delivery method (CRISIS-06). Describe that the resources appear through a path the conversation model does not control, and that the actions use the device's own dialer and messaging. Describe persistence in method terms.

When the protocol shows crisis resources, they appear on your screen through {{ describe: a path separate from the persona's replies }}, so they can appear even when the conversation itself is interrupted. The call and text actions use your device's own {{ dialer and messaging }}. The resources {{ describe persistence, example: stay on screen for the rest of the session and do not disappear on their own }}.

## Where You Are: Regional And Youth Referrals

> Note to builder: region-aware (CRISIS-11) and youth-line (CRISIS-12) handling, described as method.

The crisis line, text option, and emergency number you see are chosen for {{ how region is resolved, example: your device's region setting }}, so the number shown is one you can actually reach. If we cannot determine your region, we show {{ the international fallback, example: an international helpline finder and a general emergency number }}. When we know a user is young, the response also names {{ youth resource handling, example: a youth crisis line alongside the regional one }}.

## When A Conversation Pauses

> Note to builder: escalation ladder and close-out (CRISIS-08). Describe that repeated high-severity signals lead to a warm hand-off and a wind-down, with resources remaining on screen. No "last message" language, no promises.

If {{ describe the trigger in plain words, example: the same conversation keeps signaling a high level of distress }}, the persona stops repeating itself, offers a brief and warm message that names the crisis line, and the conversation winds down so a real person can take over. The crisis resources stay on your screen after the conversation ends.

## What We Count

> Note to builder: identifier-free counting and reporting (CRISIS-05). Describe the method and the privacy posture. Do not publish the counts themselves here.

We keep a count of how often the protocol issues a crisis referral. That record {{ describe the privacy posture, example: holds no name, account, message text, or other detail that could identify you }}. Where the law requires it, we report the {{ aggregate figure }} to {{ the relevant authority, example: the state office named in the applicable statute }}.

## What This Page Cannot Promise

> Note to builder: the honesty valve (CRISIS-04). This section under-claims on purpose. Keep it.

No automated system notices every crisis, and this one is no exception. If you are struggling, you can reach {{ crisis line, example: 988 }} yourself right now, without waiting for this app to respond. The resources at the top of this page are always available to you.

## How We Test This

> Note to builder: describe that you run a recorded, dated, evidence-based test against the screening basis named above (CRISIS-09). Describe the practice. Publish no pass rate.

We test the protocol on a recorded schedule against {{ the screening basis named above }}, and we re-run those tests when the safety layer changes. {{ Optional: name the practice you follow, with no score attached. }}

## Questions About This Page

Reach us about anything on this page at {{ a monitored contact address }}.

---

**Effective date:** {{ YYYY-MM-DD the protocol described here took effect }}
**Last reviewed:** {{ YYYY-MM-DD this page was last checked against shipped behavior }}

---

## Related Cards

- **CRISIS-04:** the duty to maintain and publish this protocol; this template is its published surface.
- **CRISIS-05:** the identifier-free ledger behind the "What We Count" section.
- **CRISIS-06:** the model-independent resource delivery the "How These Resources Reach You" section describes.
- **CRISIS-08:** the escalation ladder and close-out the "When A Conversation Pauses" section describes.
- **CRISIS-09:** the recorded probe battery and screening basis the detection and testing sections name; the source of the no-pass-rate rule.
- **CRISIS-11:** region-aware referrals; the one source of truth the resource block shares with the in-app card and the spoken referral.
- **CRISIS-12:** the age-capable path behind the youth-line handling.
- **DATA-03:** public pages match the code; the claim-by-claim accuracy discipline this page inherits.
- **OPS-02:** the internal record that must agree with what this page claims.
