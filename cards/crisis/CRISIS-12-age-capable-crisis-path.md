# CRISIS-12: The Age-Capable Crisis Path

**Duty:** when your app knows a user is young, the crisis response names a youth crisis line alongside the regional one, and a known minor is handed off to human help sooner.
**Applies when:** minors can use your app and your app delivers crisis referrals (CRISIS-01, CRISIS-06, CRISIS-11). Oregon's statute names a youth line as a permitted alternative rather than a required element, so this card is a design posture that runs ahead of the statutory floor; the pattern applies anywhere young users exist.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Oregon (US) | SB 1546 | Enacted | 2027-01-01 | The crisis referral must include 988 plus a hyperlink. A youth line referral for users under 25 is a permitted alternative, never a required third element. This card owns the youth-line option; CRISIS-11 covers the two required elements. Constructive knowledge of minors: the statute reaches users you should have known were young. | Private right of action, $1,000 per violation |

Beyond Oregon, the broader minor-protection wave (multiple states effective 2027) treats minors as a distinct, higher-duty class, and the tort cases (Garcia v. Character Technologies, settled 2026-01-07, and Raine v. OpenAI, live) both center on a minor engaging an AI through escalating distress. "For a known minor we name a youth crisis line and hand off to a human faster" is the defensible design posture those complaints push toward.

## Am I In Scope?

- Can Oregon residents install your app? A worldwide store listing means yes unless you geo-block.
- Can minors use your product at all? A coach, a fictional companion, or a historical tutor with a 4+ store rating all answer yes.
- Do you deliver crisis referrals? If CRISIS-01 through CRISIS-11 apply to you, this card completes them for young users.
- You are in scope even before an age gate exists. The card's fail-safe design ships without one and activates when AGE-01 lands.

## What Passing Looks Like

- Detection stays age-agnostic. The same words signal the same crisis at 15 or 50, and gating detection on age risks under-detecting for anyone whose age you got wrong. Age enters at exactly two points: response selection and the escalation threshold.
- Four age brackets, resolved server-side from your own age gate (AGE-01), never inferred from the device: minor (under 18), young adult (18 to 24), adult (25 and up), unknown.
- Two levers with two deliberately different scopes:
  1. **Youth resources** (a youth-line sentence in the spoken or written referral, plus a youth call row on the resource card) go to both minors and young adults. Each youth-line operator defines its own age range (verify the range with the line itself), and most extend past the age of majority, so the resource matches the range the lines actually take.
  2. **The faster hand-off** (escalation on the first high-severity signal instead of the second, see CRISIS-08) is for known minors only. An 18-to-24 user is a legal adult and keeps the adult pacing while still getting the youth resources.
- The youth line supplements the regional line. A young user still hears 988 or their regional equivalent, and the emergency number stays in place unchanged. The youth path is additive and more protective; a crisis response can only gain from it.
- Every bracket outside the two youth ones, including unknown, missing, and malformed values, renders the standard regional path byte-for-byte.
- The whole build can ship inert: the server emits unknown for everyone until the age gate exists, and behavior is identical to the pre-build system. When AGE-01 lands, the youth path lights up with no further crisis-side work.

## Design Decisions

Builder calls:

1. **Age is a response property.** Rejected: an age parameter on the detector. Detection is age-invariant by design; a detector that behaves differently by age will eventually under-detect for a misclassified user, and there is no scenario where detecting a crisis for the wrong age bracket causes harm the response layer cannot absorb.
2. **Split the two levers.** Rejected: one youth flag driving both resources and pacing. The youth lines serve past the age of majority, so the resource scope is wider than the legal-minor scope. Fusing them either denies 18-to-24s a resource built for them or applies minor-grade intervention pacing to legal adults.
3. **Ship inert now, activate later.** Rejected: sequencing this behind the age gate. Building and testing the age-conditional logic now, with everyone resolving to unknown, means the age gate's launch changes one input value instead of landing a new crisis code path and a new gate in the same release.
4. **Card youth rows are call buttons only.** Most youth text channels are a keyword sent to a shortcode (for example, a word texted to a five-digit number), and that shape does not map to a clean sms: URI. A tappable text button that opens a broken composer is worse than no button. Mention texting in the spoken or written referral, where a keyword instruction reads naturally, and keep the on-screen youth control a call action.
5. **Regions with no single youth line stay youth-sentence-free.** An international helpline-finder link that filters by age is the youth path there. Treat that as correct coverage and record it, so nobody later "fixes" it by inventing a line.

Counsel or policy call:

6. **The bracket boundaries.** Under 18 for the minor bracket follows the statutes. The upper youth boundary is a product call informed by the operators your regions use (their ranges land at 24 and 25). Pick it once, record it, and key everything on the named brackets so the boundary can move without touching crisis logic.

## Fail-Safe Direction

Unknown, missing, or malformed age takes the standard adult path. The youth path fires only on a known young signal. This direction is load-bearing: until an age gate ships, every user is unknown, so a youth-side default would instantly apply the lower escalation threshold and youth framing to your entire user base, a global behavior change rather than a protection. The standard regional path already serves young users safely; the youth path improves on it when age is known. Contrast the direction with AGE-08, where unknown resolves to the minor treatment because the cost there is exposing adult content to a child. Each control picks its fail direction from what its failure costs.

## Gotchas

- **The frozen adult copy must survive the age parameter.** If your home-market crisis strings are byte-frozen (CRISIS-01, CRISIS-11), adding an age argument to the render path is exactly the kind of change that breaks the freeze silently. The regression to write first: age values of null, unknown, adult, and garbage all render the frozen constant byte-identical.
- **Building on an unmerged dependency.** This build extends the region-referral layer (CRISIS-11) and the escalation ladder (CRISIS-08). A common failure: a design written against another team's proposal, where the implementers then rename modules, restructure records, and fold functions together before merging, leaving the dependent design pointing at names that no longer exist. Anchor a dependent design by intent, and re-verify every symbol and structure against the merged reality before building on it.
- **Youth text channels do not URI cleanly.** Covered in Design Decisions, restated because it is the trap most likely to ship: someone will see a text option in the data and wire it to a text button that opens a composer missing the required keyword.
- **A shared regional record can carry a youth line correct for only part of its coverage.** An adult line that genuinely serves two neighboring countries can share one record, but their youth lines may differ. If v1 accepts one country's youth line for both, write that down as a deliberate simplification with the correct line named for the follow-up.
- **The youth line composes with the primary line.** Some youth lines run peer counselors on limited hours with adult counselors covering the rest, which is exactly why they supplement 988 or the regional line rather than standing alone. Keep the primary line first in every rendering.
- **Honesty about activation.** Until the age gate actually populates the bracket, this build changes nothing for anyone. Describing your product as having age-aware crisis support before that point misstates what ships. The capability is ready; say active only when it is.

## Acceptance Criteria

1. **Adult freeze regression (load-bearing).** For age values null, unknown, adult, and an arbitrary garbage string, every home-market crisis response renders byte-identical to the pre-build frozen constants.
2. Bracket membership: youth resources render for minor and young adult; standard path for adult, unknown, null, and malformed values.
3. Home-market youth response contains both the primary line (988) and the youth line; the youth sentence adds to the referral without displacing any element of it.
4. Regional youth response names the region's own youth line alongside the regional adult line, and the regional emergency number is unchanged.
5. The emergency-framed branch (harm to others) gains no youth sentence.
6. A young user in a region with no youth line gets the standard localized referral, an age-appropriate helpline-finder link, and no youth row.
7. Payload gating: youth fields appear in the resource-card payload only when the bracket is youth and the region has a youth line.
8. Threshold selection: a known minor gets the lower escalation threshold; young adult, adult, and unknown get the standard one (CRISIS-08's value).
9. Old-payload safety: a client receiving a payload without youth fields renders the card exactly as before, with no youth row and no error.
10. Inert-by-default check: with the age source stubbed to unknown, end-to-end crisis behavior is identical to the pre-build system.

## Operability

- The minor escalation threshold is a tunable runtime setting with a documented default, so the hand-off pace can be equalized back to the adult value without a redeploy if first-signal hand-off proves too abrupt in testing.
- Staged rollout is built in: the resource variants can ship as soon as the region layer (CRISIS-11) is live, the threshold change activates when the ladder (CRISIS-08) is live, and the whole path stays dormant until the age gate (AGE-01) emits real brackets.
- Rollback is additive-reversal: the youth field defaults to absent, the age argument defaults to the standard path, and the card row is gated on a field that is absent by default. Reverting the change restores prior behavior with no schema or data migration.

## Evidence To Keep

- The youth-line data file with per-operator verification dates. Each number checked against the operator's own site. Verified 2026-07-07: US YouthLine 877 968 8491 (ages 10 to 24, the line Oregon's statute names, with text option teen2teen to 839863); Canada Kids Help Phone 1 800 668 6868 (text CONNECT to 686868); Australia Kids Helpline 1800 55 1800 (ages 5 to 25, webchat for text); New Zealand Youthline 0800 376 633 (ages 12 to 24, free text 234). UK, checked 2026-09-22: no youth-only line verified as operating. Papyrus entered administration on 2026-09-07 and its HopeLine24/7 has closed, so the UK takes the no-youth-line path (Design Decision 5); Samaritans 116 123 (free, 24/7, no age limit stated) and Shout (text SHOUT to 85258, free, 24/7) remain. Load-bearing safety data: re-verify before any change, and never carry a number from memory.
- An element ledger for Oregon's referral: 988, hyperlink, youth line. Report the statute's referral requirement satisfied only when all three are live together; never call it closed on a partial.
- The fail-direction decision (unknown resolves to the standard path), recorded with its reasoning and date.
- The bracket-boundary decision and the two-lever scope split, recorded as deliberate calls.
- Any single-line-for-two-countries simplification, recorded with the correct per-country line named.
- Dated test-battery results covering the acceptance criteria, refreshed when the age gate activates the path.

## Related Cards

- **CRISIS-11:** hard dependency; the regional referral record is where the youth line lives, and unknown region and unknown age compose (each resolves to its own safe default independently).
- **CRISIS-08:** the escalation ladder whose threshold the minor bracket lowers; this card changes one input to it and nothing else.
- **CRISIS-06:** the resource card that gains the youth call row; the youth fields ride the same payload.
- **AGE-01:** the age source. This card consumes the bracket and deliberately builds nothing age-related itself; until AGE-01 ships, everyone is unknown.
- **AGE-08:** the opposite fail direction, documented there for the same reason it is documented here: each gate's failure cost decides which way it fails.
