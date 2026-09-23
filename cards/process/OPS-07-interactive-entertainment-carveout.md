# OPS-07: The Interactive-Entertainment Carve-Out Test

**Duty:** decide, in writing and per jurisdiction, whether your conversational character sits inside a video-game or interactive-entertainment exemption, because several companion-chatbot statutes carry one and several pointedly do not.
**Applies when:** your conversational character lives inside a game, a virtual world, an interactive story, a museum or exhibit experience, or any product a reasonable person would call entertainment rather than a chat app.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California (US) | SB 243, Bus. & Prof. Code Section 22601 | Live | 2026-01-01 | Three statutory exclusions from the companion-chatbot definition: customer-service and operational bots, video-game bots limited to game-related replies, and voice-activated speakers that do not sustain a relationship across interactions. A game character that can be steered off game topics loses the exclusion. SB 867 (Stats. 2026, Ch. 189, approved 2026-09-10) left the definition and all three exclusions unchanged word for word; it adds a toy definition and bars toys that include a companion chatbot (Section 22604.5, from 2027-01-01 until 2031-01-01) | Private right of action under Section 22605: greater of actual damages or $1,000 per violation, plus fees |
| New Hampshire (US) | HB 143, RSA 507:8-k | Live | 2026-01-01 | The broadest carve-out in the set: excludes anything "integral or incidental to a video game, television, streaming, movie, or other similar interactive experience", alongside a separate exemption for cloud, telecom and information service providers carrying third-party content | AG sole right of action after a 90-day cure period; liquidated damages of not less than $1,000 per violation, payable to the child or parent |
| Connecticut (US) | PA 26-15 (SB 5) | Enacted | 2027-01-01 for the AI companion duties; the act's other sections run from passage (approved 2026-05-27) to 2028-01-01 | A narrow three-part conditional carve-out: the chatbot is a game feature, it replies only on game-related topics, and it cannot discuss mental health, self-harm or sexually explicit conduct. All three must hold. Confirmed on the act text, Section 4(1)(B)(ii) | AG only: Sections 5(c) and 6(c) make a violation a CUTPA unfair trade practice enforced solely by the Attorney General, and 5(c) disapplies CUTPA's private action and bars a private right of action |
| Georgia (US) | SB 540, O.C.G.A. Section 39-5-6 | Enacted | 2027-07-01 | A three-prong "AI companion chatbot" definition with seven carve-outs. Two are read by name: non-player characters and narrow educational tools. Read the definition in full before claiming any of the other five | AG civil action, up to $10,000 per knowing violation, each day a separate violation for each user affected; a discretionary 30-day cure for a first non-knowing violation; no private right of action |
| Idaho (US) | SB 1297 | Enacted | 2027-07-01 | Regulates any publicly accessible "conversational AI service" that primarily simulates human conversation, with carve-outs for developer tools, narrow-topic outputs, business use, voice assistants and internal use. No game carve-out as such; a character confined to one subject may fall under the narrow-topic exclusion | AG only, $1,000 per violation capped at $500,000 per operator; express bar on a private right of action |
| Nebraska (US) | LB 525 | Enacted | 2027-07-01 | Same statutory family and the same five carve-outs as Idaho: a narrow-topic exclusion with no entertainment exclusion. The act is a two-part omnibus whose first ten sections are an unrelated agricultural data privacy act; the chatbot provisions are Sections 12 to 18 | AG enforcement, $1,000 to $500,000 per operator; express bar on a private right of action; no developer liability |
| Iowa (US) | SF 2417 | Live | In force 2026-07-01; duties apply from 2027-07-01 | Same family: narrow-topic outputs excluded, no game exclusion. **Confidence: Iowa's section-level text was not read at the last pass** | Attorney General enforcement, civil penalties |
| New York (US) | GBL Article 47 | Live | 2025-11-05 | No entertainment carve-out of any kind. A conversational character inside a game is an AI companion if it meets the definition | AG enforcement, up to $15,000 per day |

Status vocabulary: Live, Enacted (signed, future effective date), Pending, Vetoed.

## Am I In Scope?

- Does a user hold open-ended conversation with a character in your product? The carve-outs turn on the character's conversational range, so a scripted dialogue tree sits in a different position from a model-driven character.
- Is the conversation confined to the world of the game? New Hampshire's "integral or incidental" language is generous; Connecticut's version fails the moment the character can be steered off-topic.
- Can a user reach mental health, self-harm or sexually explicit territory by trying? Connecticut's carve-out closes on exactly that, and a general-purpose model behind a costumed persona usually can be steered there.
- Are you shipping to New York? Then the carve-out question is moot there and every disclosure and cadence duty attaches on the ordinary tests.
- Would you describe the product as a game to a store reviewer and as a companion to an investor? The statutes read behavior, so the inconsistency is the finding.

## What Passing Looks Like

1. A written per-jurisdiction determination, one row per market you ship to, recording whether you claim a carve-out and on what statutory language. This lives in the geo-decision register (OPS-04) rather than in someone's memory.
2. The determination names the specific clause. "New Hampshire exempts games" is not a record; "RSA 507:8-k excludes conduct integral or incidental to a video game, and our character is integral to the play loop because X" is.
3. Where a carve-out is conditional, each condition gets its own evidence line. Connecticut's three conditions are three separate claims, and a card that closes two of three closes nothing.
4. **Build to the strictest market that reaches you, then treat the carve-outs as a reduction you can justify.** New York carries no exemption, so a worldwide store listing means the baseline build is the non-exempt one. Claiming a carve-out is then a documented narrowing in named jurisdictions.
5. A re-test trigger. Any change that widens the character's conversational range (a new model, a loosened system prompt, a new topic area, user-authored personas) reopens every conditional carve-out you claimed.

Defensible default, with reasoning: assume no carve-out applies until you have written down why one does. The exemptions are drafted narrowly and the penalty for guessing wrong is the whole duty set arriving at once, whereas the cost of over-building is the disclosure and crisis machinery you would want in a product with young users regardless.

## Design Decisions

Builder calls:

- **Baseline build assumes no exemption.** Rejected: building to the carve-out and adding the duties later, which puts the disclosure, cadence and crisis surfaces on the critical path of a compliance deadline instead of a normal release.
- **Topic confinement enforced in code where you rely on it.** If a carve-out rests on the character replying only on game-related topics, that confinement is an output-side control with a test battery (CRISIS-09), never a line in a system prompt. A prompt instruction is not evidence of confinement.
- **One determination per jurisdiction, not one per character.** Rejected: per-character determinations, which multiply as the cast grows and drift apart. Determine per market and apply the strictest character's behavior.

Counsel calls:

- **Whether an educational or museum experience reads as "similar interactive experience"** under New Hampshire's language. The phrase names video game, television, streaming and movie, so a spatial exhibit with conversational characters is an unsettled fit.
- **Whether a character who breaks frame to deliver a crisis referral has left the carve-out.** The safe reading is that the referral is the more protective behavior and does not forfeit the exemption, and that reading is untested.

## Fail-Safe Direction

An unresolved or undocumented carve-out question resolves to no carve-out, and the full duty set applies. A missing determination is treated as a determination against exemption, so silence never buys an exemption by default.

## Gotchas

- **A carve-out is a definitional exclusion, so it takes the whole statute with it or none of it.** Builders read these as a discount on individual duties. They are not: either the product falls outside the definition or every duty in that act attaches.
- **New York's silence is the load-bearing fact.** A deck of carve-outs invites the conclusion that games are broadly exempt. One large market with no exemption sets your baseline, and New York's disclosure cadence applies to adults as well as minors.
- **Narrow-topic carve-outs and game carve-outs are different animals.** Idaho, Nebraska and Iowa exempt by subject-matter narrowness, which a general-purpose model wearing a costume fails even when the product is unambiguously a game. New Hampshire exempts by context. Do not treat a hit on one as a hit on the other.
- **The carve-out can be lost by a feature.** Adding user-authored personas, opening a free-chat mode, or shipping a model upgrade that widens range can void a conditional exemption without anyone filing a ticket about compliance.
- **Store category is not a legal category.** Shipping under Games in a store does not establish that a statute's game exemption applies, and no statute in this set defers to store taxonomy.
- **Connecticut's carve-out is the one most likely to be misread**, because its first condition (the chatbot is a game feature) is the one builders check and its third (no mental health, self-harm or sexually explicit conduct) is the one a general model fails.

## Acceptance Criteria

The load-bearing test first: for every jurisdiction you ship to, a dated written determination exists and names the statutory clause it rests on. Then:

- Each conditional carve-out has one evidence line per condition, and a partially satisfied carve-out is recorded as not claimed.
- Where topic confinement is load-bearing, a dated probe battery shows the character declining off-topic subject matter across the most permissive reachable tier (CRISIS-09).
- A model change, prompt change or new persona surface triggers a recorded re-determination before release.
- The baseline build passes DISC-01, DISC-04 and the crisis cards with every carve-out assumed absent.
- No determination cites store category as its basis.

## Operability

- Carve-out claims are configuration, per jurisdiction, so withdrawing one is a config change plus a release rather than a re-architecture.
- The non-exempt build stays the default in every environment; the carve-out narrows behavior in named markets only.
- Keep the topic-confinement battery runnable on demand, because the question it answers changes with every model update.

## Evidence To Keep

- The per-jurisdiction determination register, with dates, the clause relied on, and who made the call.
- Dated probe-battery results for any carve-out resting on topic confinement.
- A change log of every event that reopened a determination, with the outcome.
- Per-condition status for conditional carve-outs. Never record a conditional exemption as closed on a partial.

## Related Cards

- OPS-04: the geo-decision register is where these determinations live; this card supplies the test they record.
- MANIP-04: the companion-scope self-audit decides whether the definition reaches you at all, and runs before this card.
- DISC-01 and DISC-04: the disclosure duties that attach when no carve-out applies.
- CRISIS-09: the probe battery that evidences topic confinement where a carve-out depends on it.
