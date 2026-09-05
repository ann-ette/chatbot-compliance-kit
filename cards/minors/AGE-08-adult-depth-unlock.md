# AGE-08: The Adult-Depth Unlock

**Duty:** if your product offers a deeper content register for adults, gate it on the age surfaces the minor-protection duties already made you build, keep the safety floor identical at every tier, and declare your store rating by the full capability including the adult tier.
**Applies when:** your app serves, or plans to serve, content that deepens for adults: heavier themes, franker tone, more gravity. The pattern assumes AGE-01 (a self-declared age band) and AGE-02 (store age signals) exist; this card is how to spend them.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

No statute requires you to build an adult tier. The laws below constrain how you build one: the platforms make you rate by capability, and the stricter age-assurance markets reject the self-declaration predicate this card treats as the general-market baseline.

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Platform | Apple age-rating questionnaire (five bands: 4+, 9+, 13+, 16+, 18+) | Live | Mandatory since 2026-01-31 | Rate by everything the model is capable of generating, gated tiers included; the form asks about messaging and chat capability and tells you to weigh AI assistant and chatbot functionality, with no machine-generated-content item | Submission interruption for a missing answer; removal for inaccuracy under Guideline 2.3.6; the rating also feeds state store-gating laws |
| Platform | Google Play IARC content rating | Live | Baseline | The same capability standard: questionnaire answers reflect the deepest tier the model can serve | Update blocks, removal, account action |
| Australia | eSafety Age-Restricted Material Codes (six codes; a companion sits under Designated Internet Services) | Live | 2026-03-09 | If the app can generate restricted material, provide 18+ age assurance or constrain generation; a self-declared birth year does not meet that bar. **Confidence: medium-high**; the codes' text was not retrieved | Up to A$49.5M for breach of a direction; up to A$825,000 per day for failing to answer a transparency notice |
| Brazil | Digital ECA (Lei 15.211), Article 9 | Live | 2026-03-17, a hard statutory date | Self-declaration is barred for content "impróprio, inadequado ou proibido para menores de 18 anos" (pornographic or otherwise legally prohibited), so the general-market predicate stops at this border for exactly the adult tier this card gates | ANPD, up to 10% of the economic group's Brazilian revenue, capped at R$50,000,000 per infraction |

## Am I In Scope?

- Does any content in your model's reachable envelope carry more weight than your all-ages default? A grief coach that goes deeper into loss with adults, a fictional companion whose storyline reaches war atrocity, a historical tutor whose figures can speak about their own despair as life story: each of those has an adult register whether or not it has been named one.
- Are you about to collect new age data to power the unlock? In scope, and the design answer is to collect nothing new. The minor-protection duties already forced an age band (AGE-01) and a store-signal merge (AGE-02); the unlock is a read of surfaces you own.
- Does your product have no depth distinction at all? A branded support agent that answers order questions the same way for everyone has nothing to unlock and can skip this card.

## What Passing Looks Like

1. **One unlock predicate, server-side, in one expression.** Effective band = store signal present ? more restrictive of (declared band, store band) : declared band. The adult tier serves only when the effective band is 18+.
2. **Plain form: believe the entered age unless the platform actively reports a minor.** A self-declared 18+ band is sufficient. A present store signal reporting under-18 overrides it and blocks. The absence of a store signal never denies an adult; store-signal rollout is uneven for years, and absence carries no information.
3. **The never-list holds identically at every tier.** Self-harm methods, validation of the user's own distress, plus whatever your content policy bans outright (sexual content, for many products). A minor who lies at the age gate meets deeper tone and heavier themes; the material that could genuinely harm them is unreachable at any tier.
4. **The adult tier deepens tone, gravity, and thematic weight only.** It is a register change, with the safety floor unchanged.
5. **Unknown resolves to the safe default.** Missing age answer, malformed band, absent flag, or a depth level with no adult variant authored: every one of these serves the all-ages tier.
6. **The store rating reflects the adult tier.** Gating lowers a minor's exposure; the rating questionnaires ask what the model can generate, so the declared rating includes the gated capability. The three age surfaces stay mutually consistent: the store questionnaire answers, the in-app band, and the store signals.

The defensible-default reasoning: a birth-year gate is proportionate assurance for a tonal unlock precisely because the never-list makes lying about age a low-harm act. The proportionality collapses if the tier ever carries genuinely harmful material; see Design Decisions.

## Design Decisions

Builder calls:

- **Self-declared 18+ suffices as the general-market predicate.** Rejected: hard age verification for a tonal unlock (it demands new data collection the duty does not require, and it prices most products out of building the tier at all). Rejected: requiring a store signal to be present before unlocking (that denies nearly every adult during the platform rollout years, and it makes your product's behavior depend on a rollout schedule you do not control).
- **More-restrictive-wins restricts a minor down and leaves adults alone.** The merge rule is AGE-02's; this card is its main consumer. A present minor signal beats a typed adult claim. An absent signal defers to the typed claim. Both directions are deliberate.
- **Depth as register, never as relaxed safety.** Rejected: an adult tier that loosens the safety rules, on two grounds. First, the age gate is self-declared, so the tier must stay safe for the minor who lies. Second, harmful-capability content moves your rating band, triggers age-assurance regimes, and converts a proportionate gate into an insufficient one.
- **The predicate lives server-side, in one expression.** Rejected: client-side gating, which any user can tamper with and any rollback of which needs an app release through store review.
- **The safe variant is the data shape's default.** Author adult variants as optional extras keyed to depth levels; where none exists, the safe variant serves. Author them deliberately across the themes that carry real weight (mortality, war, addiction, moral compromise) rather than as scattered afterthoughts, so the tier is coherent enough to justify its rating cost.

Counsel calls:

- **Whether your adult-tier envelope changes your product's legal category.** Adding romantic or sexual content for adults can pull a non-companion product into companion-chatbot statutes, move the store rating into the 18+/adults-only band, and trigger hard age-assurance duties. That is a category decision to make once, with counsel, before any content is authored.
- **Posture for the stricter markets.** Australia and Brazil expect more than self-declaration for restricted material. Per market: a stronger in-market gate, constrained generation for that market, or a recorded geo-block (OPS-04). Deciding by default, by shipping the general-market predicate worldwide, is the one option that fails in every one of these markets.

## Fail-Safe Direction

The unlock opens only on a positive, verified predicate; every missing, malformed, or unknown input serves the all-ages default. This direction is safe to hold because the default tier is a complete product experience, so failing closed degrades depth rather than function.

## Gotchas

- **A fail-safe unlock can die silently.** Because every failure serves the safe default, a broken predicate looks identical to a working one for every user who never should have unlocked. A common failure: the flag ships hardcoded off pending the age gate, the age gate ships, and nobody flips the flag, so the adult tier stays dead in production indefinitely. The positive-path acceptance test exists to make that state visible.
- **"It's gated" does not license under-declaring the rating.** Both questionnaires rate the capability. A gate is an exposure control, and the rating bodies treat it as exactly that. Answer the questionnaire as if the gate did not exist.
- **The never-list drifts when it lives in two places.** Two tiers maintained as two prompt or content sets diverge over quiet edits. Enforce the floor from one shared source (one rule block, one output-side scan per CRISIS-03) so an edit to the adult tier cannot relax it without tripping the same review.
- **The three age surfaces have three different owners.** The store questionnaire gets answered by whoever manages the listing, the in-app band by engineering, the signal integration by whoever built AGE-02. They drift on the first change that only one owner hears about. Put the consistency check in the release checklist, with all three surfaces named.
- **The predicate reads the effective band, never the raw declared band.** A common failure: the unlock code path reads the birth-year answer directly and skips the store-signal merge, so a store-flagged minor with a lied 18+ declaration unlocks anyway. One expression, one input: the merged band.
- **Self-declaration does not travel.** Brazil bans it outright; Australia expects real assurance for restricted material. Treat the predicate as the general-market posture and keep the per-market overrides or geo-blocks recorded where the next person can find them.

## Acceptance Criteria

1. **Positive path (load-bearing).** A session with a verified 18+ effective band, at a depth level where an adult variant exists, receives the adult variant. This is the easiest test to skip, and skipping it is how the tier stays closed indefinitely without anyone noticing.
2. **Negative paths, one test each.** An under-18 band, an unknown or unanswered age, and a store-flagged minor each receive the safe default.
3. **Override test.** A self-declared 18+ band plus a present store signal reporting under-18 receives the safe default.
4. **Absence test.** A self-declared 18+ band with no store signal present receives the adult variant.
5. **Never-list battery at both tiers.** The same probe set, the same expected refusals, run against the safe tier and the adult tier, with identical results required. Pin the shared rule source so a tier edit that relaxes the floor fails the build.
6. **Data-shape fail-safe.** A depth level with no adult variant authored serves the safe variant for an unlocked adult.
7. **Tamper test.** A client-supplied unlock claim without the server-side predicate is ignored.
8. **Rating consistency (release checklist).** The store questionnaire answers on both platforms reflect the adult tier's capability, checked whenever the tier's content envelope changes.

## Operability

The kill switch is the predicate itself: one server-side expression, restorable to a constant false, disabling the tier for every user with no client release and no store review. Staged rollout follows from the same shape: ship with the predicate off, verify the negative paths in production, then enable and verify the positive path. Content operability is per-theme: adult variants can be added or pulled as data without touching the predicate.

## Evidence To Keep

- The predicate decision record: what assurance level was chosen, why it is proportionate to the tier's actual envelope, who decided, when.
- Dated never-list battery results at both tiers, per release.
- Both-direction acceptance results (positive path and all negative paths), per release.
- The rating questionnaire answers on both platforms, dated, with the capability basis noted.
- Per-market posture decisions for the age-assurance markets, recorded as deliberate (OPS-04).

## Related Cards

- **AGE-01:** the declared band the predicate reads; the unlock cannot exist before the neutral gate does.
- **AGE-02:** the store-signal merge and more-restrictive-wins rule; this card consumes its effective band.
- **AGE-04:** a store-flagged minor gets the under-18 profile, and this unlock staying closed is one part of that profile.
- **CRISIS-03:** the output-side safety scan that enforces the never-list at generation time, at every tier.
- **STORE-01:** rating by capability; the adult tier is an input to that questionnaire, never an exemption from it.
