# MANIP-04: The Companion-Scope Self-Audit

**Duty:** determine, on auditable facts, whether your product meets the statutory definitions of a companion chatbot, and deliver that fact pattern to counsel as one bundle.
**Applies when:** your app holds adaptive, human-like conversation and any of the following is true: it retains anything about a user across sessions, it ships personas, its presentation is anthropomorphic, or its copy suggests a relationship. That covers most products this deck addresses, whether the product presents as a coach, a fictional companion, a branded support agent, or a historical tutor.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California (US) | SB 243, Bus. & Prof. Code Section 22601 (definitions) | Live | 2026-01-01 | Its capability definition decides whether every SB 243 duty attaches: disclosure, a published crisis protocol, the Section 22604 minor-suitability notice, known-minor duties. Three statutory exclusions: customer-service and operational bots, video-game bots limited to game-related replies, and voice-activated speakers that do not sustain a relationship across interactions (OPS-07). SB 867 (Stats. 2026, Ch. 189, approved 2026-09-10) left this definition and its three exclusions unchanged word for word; it adds a toy definition and bars toys that include a companion chatbot (Section 22604.5, from 2027-01-01 until 2031-01-01) | Private right of action under Section 22605: greater of actual damages or $1,000 per violation, plus fees |
| New York (US) | General Business Law Article 47, Section 1700(4)(a) | Live | 2025-11-05 | Its conjunctive three-element definition decides whether the disclosure cadence and the crisis-protocol operating condition attach | Attorney General only, up to $15,000 per day |
| Hawaii (US) | SB 3001 CD1 (Act 248), new section in HRS chapter 481B | Live | 2026-07-14, effective on approval | Its conjunctive three-element "AI companion" definition, like New York's, decides whether the AI notice, crisis-protocol and known-minor duties attach: the system retains information on prior sessions and user preferences, and asks unprompted emotion-based questions, and sustains dialogue on matters personal to the user. "User" means a person who "has or generates an account or profile" | Unfair or deceptive practice under HRS 480-2; express bar on a private right of action |
| Washington (US) | HB 2225 | Enacted | 2027-01-01 | The broadest companion-specific definition: California's test without the social-needs element | Consumer Protection Act; treble damages discretionary, capped at $25,000 |
| Idaho, Nebraska, Iowa (US) | ID SB 1297, NE LB 525, IA SF 2417 | Enacted (Iowa: in force, applies 2027-07-01) | 2027-07-01 | A distinct statutory family with no companion gate at all: any publicly accessible "conversational AI service" that "primarily simulates human conversation and interaction through textual, visual, or aural communications", with carve-outs for developer tools, narrow-topic outputs, business use, voice assistants and internal use. Broader than Washington | AG only; Idaho and Nebraska $1,000 per violation up to $500,000 per operator, with an express bar on a private right of action |
| Oregon (US) | SB 1546 Section 1(1)(a)(A) | Enacted | 2027-01-01 | A conjunctive test across emotion recognition, sustained-relationship design, and all three of retention, unprompted emotional questions and sustained personal dialog: arguably the narrowest in the set | Private right of action, $1,000 per violation |
| Georgia (US) | SB 540, O.C.G.A. Section 39-5-6 | Enacted | 2027-07-01 | A three-prong definition with seven carve-outs, including non-player characters and narrow educational tools (OPS-07) | AG civil action, up to $10,000 per knowing violation; no private right of action |
| Connecticut, Colorado, Rhode Island (US) | CT PA 26-15, CO HB 26-1263, RI 6-63 | Enacted | 2027-01-01 (Connecticut's companion duties, Colorado, and Rhode Island) | Companion definitions not yet read against the poles above; each decides whether that state's duties attach. Connecticut adds a three-part game carve-out (PA 26-15 Section 4) | Varies by state; Connecticut AG only (Sections 5(c) and 6(c)), and 5(c) disapplies CUTPA's private action and bars a private right of action; Rhode Island AG only, up to $15,000 per day |
| China | Order No. 21, 人工智能拟人化互动服务管理暂行办法 | Live | 2026-07-15 | Its own scope test: services simulating a natural person's personality, thinking, and communication style to provide continuous emotional interaction. Excludes customer service, knowledge Q&A, and productivity assistants. One more definition to run your product against | Warning, ordered correction, suspension order; fines RMB 10,000 to 200,000; the safety-assessment filing is the chokepoint |

## Am I In Scope?

This card is the deck's routing question. Whether your product is a companion chatbot decides which of the other duties attach, and the statutes answer that question with capability and behavior tests. Your category intentions appear nowhere in the text: no test asks what you meant to build, and none of the live definitions carves out education, coaching, or entertainment.

The tests, as the statutes write them:

- **California SB 243 (live).** A capability test: an AI "capable of meeting a user's social needs, including by exhibiting anthropomorphic features and being able to sustain a relationship across multiple interactions." The statute contains no education exemption.
- **New York General Business Law Article 47 (live).** A conjunctive behavior test, all three elements together: the system retains information from prior interactions, and it asks unprompted emotional questions, and it sustains ongoing dialogue about personal well-being.
- **Hawaii Act 248 (live 2026-07-14).** A conjunctive behavior test like New York's, all three elements together: the system retains information on prior sessions and user preferences, and it asks unprompted emotion-based questions, and it sustains ongoing dialogue on matters personal to the user. Its crisis-referral and known-minor duties run to a "user", meaning a person who has or generates an account or profile, so whether the people using your product hold one is part of the fact pattern.
- **Washington HB 2225 (2027).** Broader than California's test: it drops the "social needs" element.
- **The 2027 band (OR, CT, CO, GA, NE, ID, IA, RI).** Definitions that sit between the California and Washington poles. Scope is a per-statute answer; a product can meet some definitions and miss others.

The audit questions, answerable from your codebase and shipped copy:

1. **Memory.** Does the product retain anything about a user across sessions: transcripts, summaries, preferences, greeting state, personalization signals? Count every store, including the ones nobody calls memory.
2. **Unprompted emotional questions.** Do your personas or prompts ever ask about feelings, wellbeing, or the user's life without the user raising it first? Read the actual prompt text and every scripted opener; the answer lives there.
3. **Anthropomorphic presentation.** Does the product present a name, a face or avatar, a voice, first-person speech? These stack, so assess the combined presentation, including UI framing such as a typing indicator attributed to a character.
4. **Engagement mechanics.** Does anything deepen emotional engagement over time: warmth that unlocks with use, streaks or meters tied to the relationship, content that grows more intimate as engagement rises? Several statutes describe such mechanics closely (Nebraska's 2027 law bans "statements simulating emotional dependence" toward minors; Connecticut's live CTDPA amendment bans design features that "significantly increase, sustain or extend" a minor's use).
5. **Marketing claims.** What does your public copy say the product does? A store listing line such as "your mentor remembers every conversation" (invented example) is an input to the analysis, whoever wrote it and whether or not the feature matches it.

## What Passing Looks Like

- Every audit question answered in writing, each answer citing the artifact that supports it: a code reference, a prompt excerpt, a screenshot, a copy string.
- One sweep covers all copy surfaces: both store listings, the marketing site, active ads, social posts, press materials.
- The answers assemble into a single dated fact pattern, and that bundle goes to counsel once (OPS-01), so one memo answers the definition question across every statute at the same time.
- The memo that comes back governs three downstream builds at once: the wording of your minor-suitability notice (DISC-03), the shape of your under-18 mode (AGE-04), and the fixes from your marketing sweep.
- Nothing waits on the memo. The duties that are cheap regardless of the answer ship while the question is open: DISC-03's notice is unconditional display copy, and the crisis layer (CRISIS-01 and siblings) is owed under multiple theories whatever your classification turns out to be. The audit routes work; it never blocks it.

Defensible default, with reasoning: while the memo is pending, plan as if the answer is yes. The duties a yes implies are mostly cheap or product-good, and a wrong planning assumption of no sits under statutes with private rights of action.

## Design Decisions

Builder calls:

1. **Answer from artifacts.** Every answer cites code, config, prompt text, or shipped copy. Rejected: answering from the team's understanding of what the product is for. No statutory test reads purpose, and the artifacts are what discovery would read.
2. **One bundle, one counsel pass.** Assemble all the answers and send them together (OPS-01). Rejected: asking about scope statute by statute as each deadline nears. The same facts answer all of them, and piecemeal opinions drift apart.
3. **Marketing copy is first-class audit input.** The sweep includes every public claim about memory, relationships, or emotional connection. Rejected: scoping the audit to engineering artifacts. Copy is evidence of capability and of how the product presents itself.
4. **Ship the hedges in parallel.** Rejected: sequencing cheap unconditional duties behind the memo, which converts a routing question into a schedule blocker.

Counsel call:

5. **The classification itself, per statute, on your fact pattern.** This card assembles the inputs and carries the tests faithfully; it draws no conclusion. The card ends where your answers begin: your facts go to your counsel.

## Fail-Safe Direction

An unknown or contested answer resolves toward scope for planning purposes: if you cannot show the artifact that supports a no, record a yes until counsel resolves it. The asymmetry drives the direction: the duties a yes implies are mostly cheap, and the cost of a wrong no includes private-right-of-action statutes.

## Gotchas

- **Intent appears in no test.** An educational, coaching, productivity, or entertainment framing changes none of the statutory elements. The live definitions read capability and behavior, and California's contains no education exemption.
- **Scope is per statute.** New York's test is conjunctive, so each of its three elements needs its own evidenced answer. California's test is capability language with different elements. A single yes or no scrawled across the whole deck is a category error; keep a per-statute record.
- **"Capable of" is capability language.** California's test asks what the system can do. Whether a flag-gated memory feature or an unused persona mode counts is exactly the kind of question this audit exists to surface, so record dormant capabilities alongside live ones and let counsel weigh them.
- **Memory accretes where nobody calls it memory.** Cross-session state shows up in greeting templates that reference last time, cached preferences, personalization signals derived from analytics, and recap features. A common failure: teams audit the feature named memory and miss the other stores that also retain prior-interaction information. Answer the memory question from the data layer and from what the model's context can see, then reconcile against the feature list.
- **Copy testifies.** "She'll never forget your birthday" (invented example) sits in the record whether the underlying feature is a database or a bluff. Marketing surfaces get audited with the same seriousness as code, and copywriters need to know that lines about memory and relationships are compliance inputs before publishing them.
- **The answers rot.** A memo dated before your memory feature, your new persona set, or your latest engagement mechanic shipped does not cover it. The statutes move too: the 2027 band adds definitions an older memo may never have analyzed. Re-run triggers live in Operability.
- **Anthropomorphism is cumulative.** Name, face, voice, and first person each contribute, and California's test names anthropomorphic features expressly. If your product ships personas with biographies: include the biography and its emotional register in the fact pattern, and assess the presentation a user actually meets, including marketing renders of the character.

## Acceptance Criteria

1. **Evidence-backed answers (load-bearing).** Every audit question has a written answer citing at least one artifact; an answer with no citation fails the audit review.
2. The memory answer enumerates every cross-session store by name, verified against the data layer and the model's prompt context.
3. The persona and prompt review covered the full shipped set: every system prompt and every scripted opener, checked for unprompted emotional questions.
4. The copy sweep covered both store listings, the marketing site, active ads, and social templates, with dated screenshots.
5. The fact pattern is one dated document, and its delivery to counsel is recorded with date and recipient (OPS-01).
6. A per-statute record exists: each statute in the Legal Basis table has a row awaiting or holding counsel's answer, and no surface reports a single global classification.
7. The hedge duties have shipped or have named owners; the audit's open status blocks none of them.

## Operability

The audit is a living document with re-run triggers. Re-run it, and route material changes back to counsel, when any of these move: a new persona or character ships, memory or personalization behavior changes, an engagement mechanic is added or retuned, marketing launches a new claim about memory or relationships, a statute in the table takes effect or is amended, or a new state enacts a companion definition. Put the statute effective dates on your compliance calendar (OPS-03) so the 2027 wave re-opens the question on schedule.

## Evidence To Keep

- The dated, versioned audit document with its artifact citations inline.
- The counsel bundle: what was sent, when, to whom, plus the memo that came back with its date and the statutes it covered.
- The per-statute answer record, so a partial (memo covers the live statutes, 2027 band still open) reads as a partial; never call the question closed on a partial.
- The re-run trigger log: which trigger fired, when the audit refreshed, what changed.
- Proof the hedge duties shipped independently, so the record shows the open question never suspended safety work.

## Related Cards

- **OPS-01:** the counsel engagement this audit feeds; one fact pattern, one memo, every statute answered at once.
- **DISC-03:** the minor-suitability notice ships as a hedge while this question is open, and its wording decision reads this audit's memo.
- **MANIP-01:** the engagement-mechanics audit produces the detailed answer to audit question 4; run them together.
- **AGE-04:** the under-18 mode takes its required shape from the memo this audit produces.
- **CRISIS-01:** the crisis layer is owed under multiple legal theories regardless of classification, so it never waits on this audit.
