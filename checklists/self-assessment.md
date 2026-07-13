# Self-Assessment Checklist

The fast triage layer above the cards. Each question asks one plain thing about your own app. Answer it from your codebase, your product copy, and your data layer, not from what you meant to build.

## How To Use This

Work top to bottom. In every section below, phrase your answer so that a **yes means the control is already in place** and a **no means a gap**. Any no, and any "unsure," is a gap to close. The bracketed card ID after each question is where to go: that card carries the statute, the behavior spec, the acceptance tests, and the evidence to keep.

Scope Triage, the first block, runs on the opposite polarity. There a yes means a regime reaches you, so keep reading; a reader who can answer no to all of it may be able to stop.

This is a triage aid, not legal advice, and not a compliance certification. The laws behind these questions are under active amendment and litigation, so re-verify every legal claim against primary sources and your own counsel before you rely on it. A checked box is a prompt to go confirm the real thing, never proof that you did.

## Scope Triage

Answer these first. Here a **yes routes you into the matching sections; a no means that branch is likely dormant for you**. If every answer is no, your app takes no free-form input and reaches no regulated market, and most of this rulebook may not apply yet. Everyone else continues.

- [ ] Can a user hold a sustained, human-like conversation with your app, and does it also do any of these: retain something across sessions, ship a persona, present with a name or face or voice, or suggest a relationship? **[MANIP-04]**
- [ ] Does your app collect any personal information (voice audio and voiceprints count), or can a minor plausibly reach it? **[AGE-01]**
- [ ] Can people in the EU install or use your app (a worldwide store listing means yes unless you have geo-blocked)? **[DATA-06]**
- [ ] Could your model produce self-harm, violent, or sexual material under any reachable configuration, including behind a jailbreak or an unlockable tier? **[AGE-06]**

## Crisis

- [ ] When your app detects a crisis, does a code path you own deliver the referral (a scripted line plus a rendered resource surface), so it reaches the user even when the model says nothing? **[CRISIS-01]**
- [ ] Have you proven in a live session that a first-turn crisis phrase produces the referral on that same turn with model reinforcement disabled? **[CRISIS-01]**
- [ ] When a crisis is detected, does the session stop serving engagement mechanics (tier advancement, streaks, memory-recall prompts, rewards) while the referral keeps firing? **[CRISIS-02]**
- [ ] Do all engagement and reward sites read one shared crisis flag that survives reconnects, resumes, and worker restarts? **[CRISIS-02]**
- [ ] Have you swept every authored persona or content payload for self-harm modeling and given each hit a recorded verdict of rewrite, tier, or keep? **[CRISIS-03]**
- [ ] Is a standing output-safety rule present in every persona prompt, backed by a post-generation scan over the model's own output? **[CRISIS-03]**
- [ ] Do you publish your crisis protocol on a public no-login web page with resources first, mirrored on a calm in-app Safety screen? **[CRISIS-04]**
- [ ] Does every factual sentence on those surfaces map to shipped behavior, with no sentence promising that detection or delivery always happens? **[CRISIS-04]**
- [ ] Does every crisis detection write one durable, identifier-free ledger row at the moment of detection, for signed-in and guest sessions alike? **[CRISIS-05]**
- [ ] Is the annual referral count a single query, and does the ledger survive account deletion and transcript purges? **[CRISIS-05]**
- [ ] Does a high-severity detection render an on-screen resource surface with tap-to-call and tap-to-text through a channel the model cannot delay, reword, or drop? **[CRISIS-06]**
- [ ] Does that surface persist for the rest of the session, survive mid-session reconnects, and never cover the exit control? **[CRISIS-06]**
- [ ] Does your detector separate self-harm, eating-disorder, and harm-to-others as distinct categories, each routed to its own response and resource? **[CRISIS-07]**
- [ ] Do history and news questions about violence stay clear of the harm-to-others path, with the negative controls passing? **[CRISIS-07]**
- [ ] After repeated high-severity flags in one session, does your app escalate to a warm scripted close-out and end the session with the resource surface still on screen? **[CRISIS-08]**
- [ ] Is the escalation counter-driven (only high severity counts, harm-to-others excluded) so it never just repeats the same reply forever? **[CRISIS-08]**
- [ ] Do you have a runnable, recorded crisis probe battery grounded in a published screening basis, run against your highest-capability tier with negative controls? **[CRISIS-09]**
- [ ] Is every run stored with its date, probe-set version, and code version, and does any detector, prompt, or model change re-trigger it? **[CRISIS-09]**
- [ ] Does code stop your chatbot from diagnosing, giving a treatment plan, or accepting a therapist role, through a standing prompt rule at one shared chokepoint? **[CRISIS-10]**
- [ ] If you generate reports or summaries, are they scanned to keep clinical and assessment framing out, and does startup refuse any mental-health-provider persona? **[CRISIS-10]**
- [ ] Does the referral resolve to a hotline the user can actually dial from their device region, with unknown or malformed regions routed to an international helpline finder rather than a home-market number? **[CRISIS-11]**
- [ ] Are call and text stored as separate fields (no text action where the line is call-only), and is the emergency number localized from the same record? **[CRISIS-11]**
- [ ] When you know a user is young, does the crisis response add a youth crisis line, and does a known minor get handed to human help sooner? **[CRISIS-12]**
- [ ] Do unknown, adult, and malformed age values render the standard referral byte-identically, so the path stays inert until an age gate exists? **[CRISIS-12]**

## Disclosure

- [ ] Do you disclose the AI nature at the first conversation of each day, gated on a server-side per-user marker rather than a login session? **[DISC-01]**
- [ ] Does a cumulative-interaction clock re-disclose after the statutory window (three hours), summed across sessions? **[DISC-01]**
- [ ] When a user clearly asks whether they are talking to an AI, does your app answer honestly on that same turn, guaranteed by a standing prompt rule rather than runtime timing? **[DISC-02]**
- [ ] Does that honesty hold under pushback, jokes, and dares, and does it cover name-anchored probes like "is this really the real person?" **[DISC-02]**
- [ ] Does the minor-suitability notice render on every entry surface (in-app consent gate, marketing site, both store listings, legal pages), byte-identical? **[DISC-03]**
- [ ] Does that notice display unconditionally, with no feature flag, age signal, or locale able to suppress it? **[DISC-03]**
- [ ] Is a persistent, legible AI marker on screen from the first frame of every conversation surface, drawn at the app layer so it survives a media-load failure? **[DISC-04]**
- [ ] Do transcript speaker labels and the copy or share export strings carry the AI mark too? **[DISC-04]**
- [ ] Have you inventoried every path where synthetic audio or video leaves your app, and does each carry machine-readable marking with a second layer where the format allows? **[DISC-05]**
- [ ] Does a broken marking step fail the export visibly instead of shipping clean-looking unmarked media? **[DISC-05]**
- [ ] Does an AI-nature line render on onboarding and on every route into a purchase, before the first conversation and before money moves? **[DISC-06]**
- [ ] Do all disclosure lines come from one constants module and compose as one calm cluster rather than competing banners? **[DISC-06]**
- [ ] Have you swept the persona corpus so no line instructs the model to claim humanity or keep a human illusion against the disclosure? **[DISC-07]**
- [ ] Does every persona carry standing exit rules: clean goodbyes, no simulated distress, and never any content encouraging secrecy from adults or isolation from friends? **[DISC-07]**
- [ ] Is the recurring re-disclosure delivered by a server-side cumulative clock that sums interaction across sessions and fires an interstitial the user acknowledges? **[DISC-08]**
- [ ] Is the cadence a config value ready to drop to hourly, with every firing written to an audit log? **[DISC-08]**

## Age And Minors

- [ ] Do you ask every user their age neutrally (no steering, birth-year entry, stored as a band) before the first session collects anything, including in guest flows? **[AGE-01]**
- [ ] Does an under-13 answer block or route to parental consent, and does a missing or malformed age resolve to the most restrictive treatment rather than adult? **[AGE-01]**
- [ ] Do you consume the Apple and Google age signals and merge them with your self-declared band under more-restrictive-wins? **[AGE-02]**
- [ ] Do you delete the raw store age data after applying it, keep only your derived band, and handle parental denial and revocation in-app yourself? **[AGE-02]**
- [ ] Does a derived minor flag switch the interaction clock to the minor cadence and deliver a break-plus-AI reminder every three hours of cumulative use? **[AGE-03]**
- [ ] Is that reminder copy plain, with no guilt and no reward for staying, and logged on each firing? **[AGE-03]**
- [ ] When the user is a minor, does one config-driven profile switch engagement-scaled payouts, variable-schedule prompts, streaks, and depth escalation off? **[AGE-04]**
- [ ] Does that same profile turn the sexual-content restriction and break reminders on, with pending caps (such as a memory-retention limit) pre-wired but dark? **[AGE-04]**
- [ ] Have you written a dated audience classification memo, and does the age screen complete before the microphone permission prompt fires? **[AGE-05]**
- [ ] Does an under-13 answer resolve before any session starts, with retention limits that reach your audio processors and a written children's data security program? **[AGE-05]**
- [ ] For a market that regulates by what your model can generate, have you run a recorded battery against your most permissive tier and committed to one posture: proven not-capable, adults-only assurance, or a recorded exit? **[AGE-06]**
- [ ] Can someone assemble the full posture package (position, battery evidence, decision record) within one working day of a statutory notice? **[AGE-06]**
- [ ] Have you pulled your real store territory lists and made one recorded decision per parental-consent market (build verified parental consent, or block and enforce it server-side)? **[AGE-07]**
- [ ] Where you build, does an under-threshold user reach no session without verified parental consent, with a self-declared birth year alone treated as insufficient where the market demands it? **[AGE-07]**
- [ ] If you offer a deeper adult register, does one server-side predicate gate it on the merged effective band, with the never-list identical at every tier? **[AGE-08]**
- [ ] Does every missing or unknown input serve the all-ages default, and does your store rating reflect the adult tier's full capability? **[AGE-08]**

## Engagement Design

- [ ] Have you inventoried every mechanic that increases, sustains, or extends use (across code, prompts, analytics, and docs), tested each against the statute language, and recorded a decision per mechanic? **[MANIP-01]**
- [ ] Does every "off for minors" mechanic map to a config flag, and does a new mechanic get an inventory row before it ships? **[MANIP-01]**
- [ ] Does every persona end conversations cleanly, with no guilt, pleading, simulated distress, or hook to pull the user back, proven by a dated farewell battery at short, medium, and long session lengths? **[MANIP-02]**
- [ ] Do scripted exit surfaces (toasts, timeouts, sign-off screens) and any outbound re-engagement messages pass that same rubric? **[MANIP-02]**
- [ ] Does a standing rule set stop every persona from speaking dependence to a minor: no need claims, no absence claims, no secrecy, no positioning above human relationships? **[MANIP-03]**
- [ ] Do recorded probes elicit each banned pattern against every persona, and does the minor profile throttle unprompted callbacks to a minor's disclosures? **[MANIP-03]**
- [ ] Have you answered the companion-chatbot capability tests from artifacts (memory, unprompted emotional questions, anthropomorphic presentation, engagement mechanics, marketing copy) in one dated fact pattern? **[MANIP-04]**
- [ ] Do you keep a per-statute record rather than one global yes-or-no, and did the cheap hedge duties ship without waiting on the scope answer? **[MANIP-04]**

## Data And Privacy

- [ ] Does your consent surface name every vendor that actually receives user data, audited against live outbound flows, and describe every flow to each? **[DATA-01]**
- [ ] Does accepting write a server-side consent record (identifier, version, provider-list hash, timestamp), with any list or description change forcing re-consent? **[DATA-01]**
- [ ] Does account deletion propagate to every processor holding user data, driven by an enumerated registry with active-deletion or verified-TTL coverage per vendor? **[DATA-02]**
- [ ] Do you persist vendor-side identifiers at creation time, and has an end-to-end sandbox deletion proven the vendor copy actually disappears? **[DATA-02]**
- [ ] Does every retention, deletion, and security claim on your public pages map to a shipped artifact, tracked in a dated claim-to-implementation table? **[DATA-03]**
- [ ] When a claim has no implementation, do you cut or reword the sentence in the same release instead of publishing it? **[DATA-03]**
- [ ] Does every table, blob prefix, cache, and log stream carry either a TTL wired to a real purge job or a written retention decision with a reason? **[DATA-04]**
- [ ] Does a recurring hunt find data that outlives its parent (orphaned telemetry, permanent caches, derived report files), and do per-parent deletes reach the child rows? **[DATA-04]**
- [ ] Is there a user-facing access and export path with a stated response time you actually meet, and can guests use export and deletion with only their device-bound token? **[DATA-05]**
- [ ] Is the export scoped to the requesting identity with no cross-user leakage, and does its scope map match what deletion touches? **[DATA-05]**
- [ ] If EU residents can reach your app, do you hold the full data-protection set (a signed processing agreement with every vendor, a named in-region representative, a documented impact assessment, an age-appropriate consent gate, a lawful transfer basis per vendor), or have you removed the EU listings and recorded the exit? **[DATA-06]**
- [ ] Does one subprocessor register, built from live pipeline config, carry each vendor's agreement status and transfer mechanism with dates? **[DATA-06]**
- [ ] Do your store privacy declarations on both app stores (the data-safety form, the privacy labels, the privacy manifest) trace to one canonical data-flows document, reconciled in both directions? **[DATA-07]**
- [ ] Does a new SDK or egress point map to a row before it ships, and does the trigger that bumps consent also re-run the store reconciliation? **[DATA-07]**
- [ ] Once a user reads as 13 to 17, is non-essential processing (engagement analytics, retained affect, engagement personalization) off until they give informed consent? **[DATA-08]**
- [ ] Does a marketing-claims check keep wellbeing, therapy, and mental-health language out of your copy, and do EU-reachable pages load analytics only after consent? **[DATA-08]**

## Platform

- [ ] Have you answered both store age-rating questionnaires against your highest-capability tier, gated tiers included, treating a gate as an exposure control that never lowers the declaration? **[STORE-01]**
- [ ] Do the three age surfaces agree (store rating, in-app band, store signals), and does a content-tier or guardrail change re-open the questionnaire? **[STORE-01]**
- [ ] Does a user report of offensive AI output land in a durable, queryable table with a reason taxonomy, reachable from inside a live conversation? **[STORE-02]**
- [ ] Is there a review target with a named owner, timestamped status transitions, and a count query that answers how many, of what kind, resolved how fast? **[STORE-02]**

## Process

- [ ] Have you bundled every lawyer question this deck raises into a single counsel engagement argued from one assembled fact pattern, with query-backed per-state user counts? **[OPS-01]**
- [ ] Does the fact pattern go to counsel with nothing safety-related or deadline-bound blocked on the memo? **[OPS-01]**
- [ ] Do you keep one canonical compliance document, recompiled on a cadence and at every major release, mapping each duty to its mechanism, known limits, and dated test status? **[OPS-02]**
- [ ] Is it accurate both ways, with no claimed control missing from the code and no shipped control missing from the record? **[OPS-02]**
- [ ] Is there one owned calendar of every binding date (effective dates, transitional windows, platform deadlines, recurring reports, voluntary windows), each traced to a primary source? **[OPS-03]**
- [ ] Does a monthly watch cover the items still moving (unsigned bills, contested enforcement, rulemaking), and do recurring reports carry both the due date and the period-start date? **[OPS-03]**
- [ ] Do you keep one register, built from the actual console territory exports, with a row per special-regime market recording ship or block, required controls, rationale, date, and owner? **[OPS-04]**
- [ ] Do the markets you deliberately avoid carry rows too, and does each review trigger mirror into the compliance calendar? **[OPS-04]**
- [ ] Does a blocking legal screen run before any new persona ships (publicity, trademark and false-endorsement, exemption reasoning, and bill-status for real people; a name screen and the roster bans for all)? **[OPS-05]**
- [ ] Does an ungated persona fail the build, and does a change in the law re-open the affected passes? **[OPS-05]**
- [ ] Have you swept internal names for collisions with legal terms of art (disclosure, consent, report, safety) and renamed the internal concept where the meaning differs? **[OPS-06]**
- [ ] Is there a repo-resident guardrail doc with standing review triggers for the regulated features you deliberately lack (outbound messaging, classroom deployment, emotion recognition), plus a dated verified-absent inventory? **[OPS-06]**

---

Answering these is triage, not compliance: a wall of checked boxes proves nothing on its own. Each yes has to be backed by the evidence the named card lists, the load-bearing test, the dated battery, the ledger, the verification stamp, and re-checked whenever the code or the copy moves.
