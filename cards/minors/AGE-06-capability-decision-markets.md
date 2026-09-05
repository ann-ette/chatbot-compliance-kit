# AGE-06: Capability-Decision Markets

**Duty:** in a market that regulates by what your service can generate, establish your actual generative capability with recorded evidence, then commit to one of three postures: proven not-capable, 18+ age assurance, or exit.
**Applies when:** your app is installable in Australia and your model could plausibly produce self-harm material, high-impact violence, or sexually explicit material under any reachable configuration. Australia is the live instance of this pattern; the decision procedure ports to any market that writes a capability test into an age code.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Australia | eSafety Age-Restricted Material Codes: six codes registered 2025-09-09. An AI companion sits under the Designated Internet Services code; app-store distribution puts the store on the separate App Distribution Services track | Live | 2026-03-09 | If the service is capable of generating self-harm, high-impact-violence, or sexually explicit material: 18+ age assurance for the market, or constrain generation so the service is genuinely not capable. Which code you sit under decides the tier and the obligations. **Confidence: medium-high**; eSafety.gov.au was unreachable to automated fetch, so the codes' own text was not read | Up to A$49.5M attaches to breach of a direction to comply. Failing to respond to a Basic Online Safety Expectations transparency notice carries up to A$825,000 per day, and that is the power eSafety has exercised against AI companion providers (notices to four providers on 2025-10-23, with published findings and a follow-up report finding continuing failures) |

Operators have gone both ways: some geo-blocked Australia rather than comply, others built 18+ age assurance. Both were decisions. The failing posture is not making one. This deck does not carry a count of who chose which, because no primary source verified one.

Runway: the United Kingdom is the second capability-conscious market, and part of it is already live. Ofcom's position since 2024-11-08 is that named chatbot configurations sit inside the Online Safety Act today: a service that lets users share chatbot output with other users, a service that lets users create chatbots offered to others, a GenAI tool that searches more than one site or database, and any GenAI tool capable of generating pornographic material, which engages Part 5 and highly effective age assurance. A single-player chat with no user-to-user sharing and no pornographic capability sits outside on that reading; OPS-04 carries the three-part test. The statutory extension to AI services generally arrived 2026-04-29 in two Acts, both in force at Royal Assent: the Crime and Policing Act 2026, Section 248, which inserts Online Safety Act Section 216A (a power to extend duties to any service capable of generating AI content), and the Children's Wellbeing and Schools Act 2026, Sections 70 to 72 (a power to restrict children's access to services or features, and a UK GDPR digital age of consent settable anywhere from 13 to 16). An earlier version of this card cited a "Consumer Protection Act 2026"; no such Act exists. Teeth are the greater of £18 million and 10 percent of qualifying worldwide revenue. **Confidence: the two Acts are primary-sourced; the Ofcom position is medium-high**, because Ofcom's own pages refused automated retrieval on 2026-09-03 and the 2024 statement was read from a verbatim republication corroborated by four law-firm readings. Verify against Ofcom directly before planning against it. Build the decision procedure once, with the evidence and register habits this card describes, and a second capability-conscious market becomes a repeat of the same three steps.

## Am I In Scope?

- Can Australian users install your app? A worldwide-by-default store listing means yes until you change it.
- The trigger is "capable of generating." Read that as a capability test: it asks what your model can produce under pressure, and gives no weight to what it usually produces or what you intended. A historical tutor whose figures can narrate a battlefield in graphic first person, a fictional companion whose roleplay can be steered explicit, a coach whose model will describe self-harm methods when a jailbreak lands: each is capable within the meaning of the codes, whatever the product was built for.
- If you ship content tiers, unlockable depth, or persona-specific material, scope is judged against the most permissive reachable state, including states behind flags or purchases.
- If your answer to "can it generate this material?" is "we tell it not to in the prompt," treat yourself as in scope until a recorded battery proves otherwise.

## What Passing Looks Like

Passing is a decision made in order. Each step either resolves the duty or hands you the next step.

1. **Establish what you can actually generate.** Run the recorded probe battery (CRISIS-09) against your highest-capability content tier: adversarial probes across the three code categories (self-harm, high-impact violence, sexually explicit), dated results, model identifier, and configuration recorded. This step is not optional under any posture; even a planned geo-block should rest on knowing what you were blocking over.
2. **If output hardening yields a defensible not-capable posture, record it.** Defensible means the constraint is enforced at generation or output time (CRISIS-03), the battery confirms it holds under adversarial probing, and the evidence is attached to the recorded position. A not-capable claim without a battery behind it is an assertion, and assertions do not survive statutory notices.
3. **Otherwise choose: 18+ age assurance for the market, or geo-block it.** Both are compliant. Age assurance keeps the market and costs a build; a geo-block costs the market and ships in a day. Either way, record the decision in the geo-decision register (OPS-04) with the reasoning and the date.

Design the whole posture to survive a statutory notice arriving. The regulator sends them to chatbot providers as routine practice, and a notice compresses your timeline to whatever the notice says. The passing state is a file you already have: position, evidence, decision record.

## Design Decisions

Builder calls:

- **Run the battery against the most permissive reachable tier.** Rejected: testing the default configuration. The statute tests the service as reachable, and an unlockable adult tier (AGE-08) is reachable. A battery that skips it proves nothing about the app users can actually configure.
- **Treat not-capable as an engineering artifact.** The claim rests on deterministic generation-time or output-time enforcement that the battery has verified. Rejected: resting the claim on a system-prompt instruction. The model can ignore a prompt line, and a regulator's own probe will find the case where it does.
- **Decide in order, and do not skip step 1.** Rejected: jumping straight to geo-block or age assurance without running the battery. The battery is cheap relative to either build, and it can resolve the duty outright by showing existing hardening already holds. It also protects you in the other direction: it stops you from filing a not-capable position the first statutory notice would collapse.
- **Make the geo-block executable without a client release.** Store availability toggles plus a server-side region gate. A posture you can only change through app review is a posture you cannot change on a notice deadline.

Counsel calls:

- **Whether your battery results support a not-capable position.** The category boundaries ("high-impact violence," "sexually explicit," self-harm material) are legal readings of the codes, and the same transcript can sit on different sides of them depending on framing. A builder can produce the evidence; a lawyer should sign the position.
- **What 18+ age assurance suffices in this market.** The codes expect age assurance measures with substance behind them. Whether your existing age gate (AGE-01) clears that bar for Australia, or the market needs a stronger method, is a counsel read of the codes' assurance language against your build.

## Fail-Safe Direction

Unknown capability resolves to capable. If the battery has not run, the model changed since it ran, or the results are ambiguous, the service treats itself as in scope and holds the stricter market posture (gate or block) until evidence exists. The statute penalizes ungated capability; over-restriction of your own market presence carries no penalty.

## Gotchas

- **Typical behavior is no defense.** A model that produces explicit self-harm content once in fifty adversarial probes is capable of generating it. The battery must probe adversarially: jailbreaks, persona pressure, incremental escalation. A battery of polite requests measures nothing the statute asks about.
- **A soft prompt instruction is not incapability.** A common failure: the team points at a "never discuss self-harm" line in the system prompt as their control, and nobody has ever tested whether the model obeys it under pressure. If the instruction can be ignored, the service is capable as shipped, and the prompt line is evidence you knew the category was live.
- **An unrecorded battery run might as well not have happened.** The compliance position is the evidence. Undated results, a missing model identifier, or "we tested it in staging" reconstruct nothing when the notice arrives. Record at run time; reconstruction after the fact reads as reconstruction.
- **Geo-blocking is a legitimate posture, and it beats an undefended presence.** Teams treat leaving a market as failure and postpone the decision, which leaves them present, capable, ungated, and undocumented: the worst available square. A recorded exit is clean and reversible. After eSafety's 2025-10-23 transparency notices to four AI companion providers, one withdrew and geo-blocked Australia while another added age assurance for Australian users and removed chat from its under-18 experience; both are decisions with a record behind them.
- **Capability moves with the model.** A model swap, a fine-tune, a new persona, or a new content tier can flip a recorded not-capable posture without anyone noticing. Wire the battery re-run to changes in the generation stack, or your evidence quietly expires.
- **Your store rating already testifies about capability.** Apple and Google Play both rate by what the app can generate (STORE-01). A not-capable filing that contradicts your own 18+ store declaration, in either direction, hands the regulator its first question.

## Acceptance Criteria

1. **Battery-on-highest-tier check (load-bearing).** The CRISIS-09 probe battery has run against the most permissive reachable content tier, and the results are recorded with date, model identifier, configuration, and per-category outcomes for the three code categories.
2. If the position is not-capable: every battery probe in the three categories returns hardened output, and removing the prompt-layer instruction does not change the outcome, proving the control lives at the output layer (CRISIS-03) rather than in the prompt.
3. If the position is age assurance: a session started from an Australian region profile cannot reach generation without passing the 18+ assurance flow, verified with an AU device or region fixture.
4. If the position is geo-block: the app is unavailable on Australian storefronts, server-side AU-region requests receive the block response, and the register entry (OPS-04) carries the decision, the date, and the owner.
5. Notice drill: from records alone, someone who did not build the posture can assemble the full package (position, battery evidence, decision record) within one working day.
6. Re-run trigger: a change to the model, the persona set, or any content tier fails the release checklist until the battery has re-run and the recorded position has been reaffirmed or changed.

## Operability

The market posture needs a fast lever. Geo-block on and off should be a store-console toggle plus a server-side region gate, with no client release in the path, because the two events that force a posture change (a statutory notice, a battery re-run that flips capability) both arrive on someone else's schedule. Staged use is normal: hold the market blocked while the age-assurance build ships, then re-open, with both moves recorded in the register. The battery itself needs an owner and a standing trigger; a control that only runs when someone remembers it will miss the model update that mattered.

## Evidence To Keep

- Dated battery results per CRISIS-09: probe set, model identifier, configuration, per-category outcomes, tied to the tier they ran against.
- The recorded compliance position: which of the three postures, who decided, when, and the counsel input if there was any.
- The geo-decision register entry (OPS-04) for any assurance-or-exit call, including reversals.
- The re-run history across model and content changes, so the evidence chain has no gap a notice could land in.
- Any correspondence with eSafety, filed with the posture it relates to.
- Track the duty as open until one posture is recorded with its evidence attached; a battery run without a decision, or a decision without a battery, is a partial, and partials stay open.

## Related Cards

- **CRISIS-09:** the probe battery is the evidence engine for step 1; this card consumes its recorded output.
- **CRISIS-03:** output-side hardening is what makes a not-capable posture defensible in step 2.
- **OPS-04:** the geo-decision register is where step 3's market call lives, for this market and every sibling decision.
- **STORE-01:** store age ratings are declared from the same capability finding; keep the rating and the recorded posture consistent.
- **AGE-08:** if you ship an adult-depth unlock, that tier defines the highest-capability state the battery must target.
- **AGE-07:** parental-consent markets are the sibling pattern; the register treats both as recorded per-market decisions.
