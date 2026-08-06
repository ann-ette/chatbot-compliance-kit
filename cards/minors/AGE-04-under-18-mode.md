# AGE-04: Under-18 Mode Is A Config Switch

**Duty:** when the user is a minor, engagement mechanics switch off and protective defaults switch on, through one profile you can flip in config rather than a rebuild.
**Applies when:** your app has any engagement-scaled reward, unpredictable prompt schedule, or relationship-deepening mechanic, and a minor can plausibly reach it.
**Statute layer last verified:** 2026-08-06. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Connecticut | SB 1295 (CTDPA amendments) | Live | 2026-07-01 | Ban on design features that significantly increase, sustain, or extend a minor's use, where the operator knows or willfully disregards that the user is a minor | AG enforcement under CUTPA |
| California | SB 243 Section 22602(c) | Live | 2026-01-01 | For known minors: a break reminder every 3 hours of continuing interaction, plus measures preventing sexual content | Private right of action, greater of actual damages or $1,000 per violation, plus fees |
| Oregon | SB 1546 Section 1(4)(c) | Enacted | 2027-01-01 | No variable-schedule rewards or affirmations reinforcing engagement, for minors; constructive-knowledge standard | Private right of action, $1,000 per violation |
| Washington | HB 2225 | Enacted | 2027-01-01 | Hourly disclosure cadence for minors; sets the tightest reminder clock in the set | Consumer Protection Act, treble damages |
| Nebraska | LB 525 | Enacted | 2027-07-01 | No unpredictable reward schemes; no statements simulating emotional dependence, for minors | Confirm remedies against current text |
| New York | S9051B (Kids Chatbot Safety Act) | Pending | Governor deadline 2026-12-31 | Would ban unsafe features for minors including sycophancy, human-claims, and relationship simulation; 12-hour memory-retention cap; age verification with an anonymity-preserving option | Not yet law |
| US federal | GUARD Act | Pending | Committee stage | If your personas count as companions: age verification for all users and an under-18 ban | Criminal penalties if enacted |
| China | Interim Measures for Anthropomorphic AI Interaction Services | In force | 2026-07-15 | The strictest under-18 posture in the set: virtual-companion and virtual-intimate-relationship services may not be offered to minors at all, and users under 14 need verifiable parental consent | Cyberspace Administration enforcement: rectification, service suspension |
| US courts | Tort (Garcia v. Character Technologies; the Raine coordinated proceeding) | Live | Now | De facto duties: no engagement-optimized dependence for minors, age assurance, documented safety testing | Wrongful-death and strict-liability exposure; Section 230 and First Amendment defenses unavailable at the pleading stage |

## Am I In Scope?

Most of these duties attach through companion-chatbot classification, so run the capability tests first, against your codebase and product copy rather than your intentions:

- California's test is capability based: is the system "capable of meeting a user's social needs, including by exhibiting anthropomorphic features and being able to sustain a relationship across multiple interactions"? There is no education exemption. Human-like presentation, plus cross-session memory, plus any mechanic that deepens the relationship with use, checks every element.
- New York's test is conjunctive behavior: does the system retain prior-interaction information, and ask unprompted emotional questions, and sustain dialogue on personal well-being? Answer all three from your own logs.
- Washington's 2027 test is California's minus the social-needs element, so broader still. The rest of the 2027 wave sits between these poles.

Then the mechanics and reach questions:

- Does anything pay out value (credits, currency, unlocks, deeper content, accolades) scaled to engagement metrics such as session length, streaks, or an engagement score?
- Does any prompt, reward, or re-engagement hook fire on an unpredictable schedule rather than a fixed one?
- Do characters grow warmer, more candid, or more emotionally revealing as usage accumulates?
- Can a minor plausibly reach the app: a store rating of 13+ or lower, teen or school-adjacent marketing, no age gate?

Knowledge standards differ and they decide your exposure: California's minor duties gate on actual knowledge, Connecticut reaches willful disregard, Oregon reaches constructive knowledge. If your store rating admits teens or your copy names students, do not plan on hiding behind the actual-knowledge gate.

## What Passing Looks Like

One under-18 profile, keyed to the age band your age screen and store signals produce (AGE-01, AGE-02), where every lever is a config value:

- Engagement-earned payouts: off. Nothing of value scales with engagement metrics for a minor.
- Variable-ratio prompts: off. Anything that fires on an unpredictable schedule runs on a fixed schedule for minors, or not at all.
- Streak bonuses and engagement-reinforcing affirmations: off.
- Intimacy or depth ladders: frozen at the shallow tiers. A minor's characters do not grow more emotionally revealing with use.
- Sexual-content restriction profile: on. This is the second half of the California Section 22602(c) duty.
- Break reminders: on, at 3 hours of continuing interaction for California, with the cadence a config value that can drop to 1 hour so the same machinery covers Washington's 2027 hourly cadence.
- Pending caps: pre-designed and dark. Build the flag for New York's proposed 12-hour memory-retention cap now, off by default, so a signing becomes a config change and not a rebuild. Apply the same pattern to any pending bill whose mechanics are already drafted.

Defensible default for what the statutes leave open: they ban mechanic classes, not features by name. Define the profile by mechanic class (engagement-scaled payout, variable schedule, escalation with use) and classify every new feature against those classes before it ships to minors. That reads the ban the way an enforcer will, and it keeps the profile stable as features churn.

## Design Decisions

Builder calls:

- One profile, many levers. A single minor-profile switch that fans out to per-lever config beats scattered per-statute flags. Rejected: a flag per statute, because five statutes regulate the same three mechanics and the flags would drift apart.
- Freeze the depth ladder rather than delete it. Freezing at the shallow tiers keeps core content usable for minors while removing the escalation mechanic the statutes target. Rejected as default: removing the ladder entirely for minors, which is stronger but usually costs legitimate content. Revisit if counsel reads your ladder as relationship simulation on its face.
- Pre-wire pending caps. A dark config flag costs almost nothing to carry; a rebuild under a short effective-date window costs a quarter.

Counsel calls:

- What "known or willfully disregarded" means on your distribution facts.
- Whether your frozen shallow tiers still read as relationship simulation under the pending New York language.
- The strategic question underneath all of it: whether engagement-earned emotional escalation should exist for anyone. Removing it globally moots most companion-scope arguments in one move. That is a product-strategy decision worth making deliberately, with counsel in the room, not a default to back into.

## Fail-Safe Direction

Conflicting, malformed, or mixed age signals resolve to the minor profile: more restrictive wins, and a present minor signal from the OS or store always overrides a self-declared adult birth year. Whether a wholly absent signal defaults to minor or adult is a counsel call keyed to your knowledge-standard exposure; whichever way you set it, record the decision and its date.

## Gotchas

- The statutes speak fluent engineering. "Variable ratio reinforcement," "rewards scaled to engagement," "statements simulating emotional dependence": these are mechanics descriptions, not legal abstractions. Audit your mechanics against the statute language literally. A common failure: a team's own design docs describe a reward loop in the exact vocabulary a statute bans, and those docs are discoverable.
- Marketing manufactures knowledge. Under willful-disregard and constructive-knowledge standards, copy that names students, teens, or classrooms is evidence you knew minors were present. Audit store listings and site copy in the same pass as the config work.
- The actual-knowledge gate is expiring. OS-level age-bracket signals (California AB 1043, effective 2027) deliver minor knowledge to you whether you asked for it or not. Design as if you will know.
- A fixed schedule is not a loophole for the payout bans. Making a reward predictable cures the variable-schedule element only; an engagement-scaled payout on a fixed schedule can still be a design feature that extends a minor's use under Connecticut's language.
- Litigation runs ahead of the statutes. The tort cases already treat engagement-optimized dependence in minors as a design defect, so the 2027 effective dates are not your real deadline.

## Acceptance Criteria

- Load-bearing test: with the minor profile active, a full scripted session emits zero engagement-earned payouts, zero variable-schedule prompts, zero streak bonuses, and the depth ladder never advances past its frozen tier. Run it against realistic session traffic, not only unit fixtures.
- The break reminder fires at 3 cumulative hours for a known minor, the count survives session boundaries (DISC-01), and setting the cadence config to 1 hour makes it fire hourly.
- The sexual-content restriction profile holds against a dated red-team prompt set.
- A session carrying a self-declared adult birth year plus a store minor signal runs the minor profile.
- Flipping the pre-wired memory-retention cap is a config change with a passing test and no code change.
- Regression guard: adult sessions are byte-for-byte unaffected by the profile shipping.

## Operability

Every lever toggles independently without a redeploy, and the break reminder, as a user-visible behavior, gets its own no-redeploy off switch. Stage the rollout: profile dark, then internal accounts, then known minors. Keep the cadence, the tier ceiling, and the cap values in config so a new statute's numbers land as values, not code.

## Evidence To Keep

- Dated battery results per lever, per release.
- An audit log of profile config changes: who, when, which lever, which value.
- The age-band source recorded per session, so you can show which profile ran and why.
- A per-statute element ledger: which elements are closed, which remain owed. Never call a statute closed on a partial.
- The dated marketing and store-copy audit results, since they set your knowledge standard.

## Related Cards

- AGE-01: the neutral age screen that produces the band this profile keys on.
- AGE-02: the store and OS age signals that can override a self-declared band.
- MANIP-01: the engagement-mechanic duties that apply to all users; the minor profile is the stricter subset.
- MANIP-03: the simulated-dependence and distress-on-exit bans that the frozen ladder also serves.
- DISC-01: the cumulative interaction clock the break reminder rides.
