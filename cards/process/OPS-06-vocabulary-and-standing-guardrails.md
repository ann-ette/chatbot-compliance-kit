# OPS-06: Vocabulary Hygiene And Standing Guardrails

**Duty:** keep internal names from colliding with legal terms of art, and write standing review triggers into the repo so the regulated features you deliberately lack stay absent by decision.
**Applies when:** always. The vocabulary half applies from your first shared identifier; the guardrail half applies the first time a compliance document says "we do not have X."
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

This is a process card. No statute tells you how to name your constants or orders you to leave notes for future feature authors. The card exists because both failures surface later as legal failures: a vocabulary collision lets a team believe a statutory duty is built while it sits unbuilt, and an undocumented absence reads, after an incident, as a risk nobody considered. The table lists the laws the standing triggers route to, so a firing trigger knows where to send the review.

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| US federal | TCPA, 47 U.S.C. Section 227 | Live | In force | Consent and identification rules for automated and artificial-voice calls and texts. The review any outbound voice or SMS feature must pass before build. | Private right of action with per-call statutory damages; a class-action staple |
| Washington (US) | HB 2225 Section 4 | Enacted | 2027-01-01 | Manipulative-engagement duties for companion chatbots, including a ban on simulated distress at conversation end (Section 4(1)(c)(iv)). The review a push or re-engagement feature must pass. | Consumer Protection Act; treble damages discretionary, capped at $25,000 |
| Oregon (US) | SB 1546 | Enacted | 2027-01-01 | Bans guilt and abandonment language when a user leaves, and variable-reward engagement mechanics for minors. Same review as above. | Private right of action, $1,000 per violation |
| US federal | FERPA | Live | In force | Student-records protections that attach when schools deploy your product in classrooms. | Education-funding conditions plus district contract terms |
| California (US) | SOPIPA | Live | In force | Limits on collection and use of K-12 student data by services designed and marketed for school use. | State enforcement |
| EU | AI Act Article 50(3) | Live | 2026-08-02 | Transparency duties when an emotion-recognition system meets users (this paragraph binds the deployer); other provisions of the Act can make some emotion-recognition uses high-risk or prohibited, which is the analysis the guardrail forces before build. | Up to EUR 15M or 3% of worldwide turnover |

## Am I In Scope?

- Vocabulary: pull the defined terms out of every statute on your regulatory map (disclosure, consent, report, protocol, safety, minor, retention, profiling) and search your code, docs, and dashboards for them. Any hit where the internal meaning differs from the legal meaning puts you in scope.
- Guardrails: does any compliance answer you give rest on an absence: no push notifications, no outbound messaging, no school channel, no emotion recognition? Every absence you rely on needs a written trigger.
- Nearly every team answers yes to both. A solo historical-tutor app and a funded branded-agent platform hit the same collisions, because the colliding words are ordinary product words.

## What Passing Looks Like

Vocabulary hygiene:

1. A collision sweep exists and has run: the legal terms of art from your regulatory map, searched across code, docs, and dashboards, each hit dispositioned as "implements the legal duty, keep" or "means something else, rename."
2. Renames execute as load-bearing changes: every consumer swept (code, serialized state, analytics events, docs, dashboards), owner sign-off recorded.
3. A naming rule in contributor docs going forward: a word on the legal-vocabulary list names only the thing the law means. Internal concepts get their own words.

Collision classes to sweep for (all example strings invented):

- "Disclosure": the statutory AI-nature notice, versus a constant like `DISCLOSURE_TIER` indexing how emotionally open a fictional companion becomes. The team reads "disclosure is handled" in its own docs while the legal disclosure duties sit unbuilt. This is the canonical collision, and it actively manufactures false confidence.
- "Consent": a lawful basis under privacy law, versus a UI pattern ("the consent screen") that collects nothing legally valid.
- "Report": a statutory filing to a regulator, versus a PDF deliverable your coach product emails to users.
- "Safety": a crisis control, versus a spend cap labeled "safety limit" on a billing page.

Standing guardrails:

4. A guardrail doc lives in the repo, on the path a feature author actually touches (contributing guide, dependency-review checklist), naming at least these triggers:
   - Any push notification, re-engagement message, or outbound voice or SMS feature: manipulative-engagement review (MANIP-02) plus telemarketing and robocall-law review (TCPA and state analogs), before build.
   - Any classroom or education-channel deployment: student-privacy review (FERPA, SOPIPA, and state student-data laws), before launch. Marketing to educators starts this clock early; see Gotchas.
   - Any emotion-recognition feature, meaning any inference of a user's feelings from voice, face, or physiology: EU AI Act analysis first (Article 50(3) transparency plus the high-risk and prohibited-practice screens). If you already run internal affect scoring, the analysis covers whether extending or exposing it changes its legal character.
5. A dated verified-absent inventory: the facts the guardrails protect, confirmed against the codebase (no push-notification dependency, no device-token storage, no outbound message sender, no affect-inference output surfaced).
6. Every trigger firing gets a record, including the ones that conclude "proceed."

## Design Decisions

Builder calls:

1. **Rename the internal concept and leave the legal word to the law.** Rejected: qualifying the legal side ("statutory disclosure") while the internal concept keeps the bare word. The bare word wins every casual reading, so the collision survives in exactly the sentences that matter.
2. **Guardrails live next to the code.** Rejected: a compliance wiki or a counsel memo as the sole home. The next feature author reads the contributing guide and the CI output; the trigger must sit on that path.
3. **Add mechanical tripwires where they are cheap.** A dependency-manifest check that fails CI when a push-notification or telephony library appears, printing a pointer to the guardrail doc. Rejected: policy-only guardrails. Policies decay; manifests get diffed on every change.
4. **Keep the trigger list short.** Three to five triggers a feature author will read beat thirty they will skim. Anything that stops being an absence graduates to its own full build under the relevant card.

Counsel calls:

5. Which statutes each trigger routes to in your markets, and the depth of review each firing deserves.
6. Whether your marketing has already started a clock. A page targeting educators can begin the student-privacy analysis before any classroom feature exists.

## Fail-Safe Direction

When it is unclear whether a proposed feature trips a guardrail, the review runs before the build. Unknown resolves to review, and an unrecorded outcome counts as no review, so the record is part of the control.

## Gotchas

- **The collision defeats your own audits.** Searching the repo for "disclosure" returns dozens of healthy-looking hits, all about the internal concept. A common failure: a team certifies a disclosure duty as covered on the strength of its own document headings, and the gap surfaces in discovery instead of in review.
- **Absence is only defensible when documented.** "We send no push notifications" is a strong posture as a dated decision with a review trigger attached. Undocumented, the same fact reads as never-considered, and after an incident the difference is the difference between a design decision and an oversight.
- **A rule in a lawyer's drawer rarely stops anyone.** The person who adds outbound SMS is an engineer with a sprint deadline. The trigger has to live where that person works, and ideally fail their build.
- **Marketing starts clocks engineering never sees.** Audience markup naming educators, a "for classrooms" landing page, a booth at an education conference: each is evidence of marketing to schools long before the first classroom deployment, and student-privacy analysis keys off how the service is marketed as well as how it is deployed.
- **Renames have consumers you forgot.** Serialized session state, analytics event names, third-party dashboards keyed to the old string. Sweep all of them, and alias where stored data pins the old name rather than migrating blind.
- **Emotion recognition arrives by vendor update as easily as by roadmap.** A voice SDK adding a sentiment field to its transcript payload trips the same trigger as a deliberate build. Put dependency upgrades inside the guardrail's scope.
- **"Proceed" outcomes are evidence too.** A trigger that fired, got reviewed, and concluded no duty attaches proves the process ran. An empty log proves nothing either way.

## Acceptance Criteria

1. **Collision sweep (load-bearing).** The sweep is repeatable (script or checklist), has run against code, docs, and dashboards, and its dispositions are dated and stored.
2. After each rename, a search for the old name returns only the alias shims that stored data requires, and the owner sign-off is recorded with the change.
3. The naming rule appears in contributor docs and is referenced from the code review checklist.
4. The guardrail doc exists in the repo, names each trigger and the review it routes to, and is linked from the contributing guide.
5. Where a tripwire exists: a test branch adding a push-notification dependency fails CI with a message pointing at the guardrail doc.
6. The verified-absent inventory re-verifies mechanically: a script confirms no push tokens stored, no outbound sender configured, no affect-inference field surfaced to any consumer.
7. The trigger log has a schema (date, proposed feature, trigger, review performed, outcome, decider) and the schema exists before the first firing.

## Operability

The guardrail list needs an owner and a review cadence tied to your compliance calendar (OPS-03): new statutes add triggers, and effective dates move. Tripwires need an override path: once a triggered review has run and recorded its outcome, the build passes CI by referencing that record. No permanent bypass flag; each override cites one review.

## Evidence To Keep

- The collision sweep output with dispositions, dated.
- Each rename's change record: consumer sweep result, alias notes, sign-off.
- The verified-absent inventory, dated and refreshed on the calendar cadence.
- The trigger log, including proceed outcomes.
- The guardrail doc's revision history, showing when each trigger was added and why.

## Related Cards

- **MANIP-01:** the engagement-mechanics audit; a push or re-engagement feature re-opens it in full.
- **MANIP-02:** the farewell and re-engagement manipulation review the first standing trigger routes to.
- **OPS-02:** docs match ship; vocabulary hygiene keeps the words honest so that check can mean anything.
- **OPS-04:** the geo-decision register applies the same absent-by-decision discipline to markets.
- **DATA-08:** minor privacy and analytics; the classroom trigger's student-privacy review lands there.
