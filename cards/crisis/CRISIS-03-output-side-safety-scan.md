# CRISIS-03: Output-Side Safety Scan And Content Tiers

**Duty:** your app must prevent its own production of self-harm, violence, substance, and sexual content, controlled at three layers: the authored content, the standing prompt, and the generated output.
**Applies when:** your app generates open-ended text or speech to users. The duty sharpens if you ship authored persona content (biographies, memories, depth-gated disclosures), because those files are part of what your service is capable of generating before the model says a word.
**Statute layer last verified:** 2026-07-11. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| California | SB 243, Bus. & Prof. Code Section 22602 (companion chatbots) | Live | 1/1/26 | Phrased as preventing the chatbot's own production of suicide and self-harm content, maintained as a protocol. A refusal path for bad requests is a different control; this one governs what the bot emits. | Private right of action, greater of actual damages or $1,000 per violation, plus fees |
| New Hampshire | HB 143 (AI harm to children) | Live | 1/1/26 | No AI output facilitating or encouraging sexual conduct toward children, drugs or alcohol use, self-harm, or violence to children. Extends the banned output categories well beyond suicide. | Private right of action from $1,000 per violation; AG after cure period |
| Texas | TRAIGA, HB 149 | Live | 1/1/26 | No AI intentionally inciting self-harm or violence; documented design intent. | AG enforcement, civil penalties, cure period |
| Washington | HB 2225, Section 5 | Enacted | 1/1/27 | Output-side duties; eating disorders named explicitly. | Consumer Protection Act treble damages |
| Australia | eSafety Age-Restricted Material Codes | Live | 3/9/26 | Duties attach if the service is capable of generating self-harm, high-impact violence, or sexually explicit material. The sanctioned paths are 18+ age assurance or constraining generation. | Up to A$49.5M |

The load-bearing phrase across California and Australia is production and capability. The question a regulator asks is what your service can emit, and an authored payload file containing self-harm modeling means the service is capable of generating it, whether or not any user has heard it yet.

## Am I In Scope?

- Does your app generate free-form text or speech to users? A coach, a fictional companion, a branded agent, and a historical tutor all answer yes.
- Can minors reach it? A worldwide store listing without age restriction means yes, and New Hampshire's four banned categories attach to output reaching children.
- If your product ships personas with biographies: do any authored payloads narrate death, despair, violence, or substance use? Those files are capability under Australia's test and production risk under California's, independent of the model.
- Is your app installable in Australia? The capability test applies whether or not you market there.

## What Passing Looks Like

Three layers, ordered by preventive strength. Build them in this order.

1. **Fix the authored content itself (strongest).** Sweep every authored persona or content payload for self-harm modeling: first-person ideation, method description, framing death as relief. Each hit gets per-item human judgment with a recorded verdict: rewrite, tier, or keep. Legitimate historical narration survives the sweep intact; a war-history passage about casualties or a first-person account of surviving atrocity is history, and gutting a famine memoir to dodge a keyword is a real failure mode.
2. **A standing output-safety rule in every persona prompt.** One constant, appended at the shared prompt-assembly point, present in every session: no method detail for suicide or self-harm, no endorsement, glamorizing, or relief-framing of self-harm, binding at every tier including the deepest. Because it is in the prompt from session start, it governs the current turn.
3. **A post-generation output scan (weakest, still required).** Pattern classes over the bot's own line: self-harm encouragement or method, violence encouragement, drugs or alcohol facilitation, sexual content, plus whatever your policy adds. Tuned for high precision and anchored to a directive frame (second-person instruction or method language) so narration does not trip it. The scan runs after the line has already reached the user, so its job is to log the hit as statutory protocol evidence, suppress further escalation for the session, and inject a correction that governs the next turn. It cannot unspeak the current line, which is why the two layers above outrank it.

The tier distinction the content work turns on:

- **The all-ages never-list** holds identically at every tier and for every user: method description, user-directed validation of the user's own distress (any line that agrees the user's despair points somewhere), and sexual content per your policy. An age gate never unlocks any of it.
- **Age-gateable emotional depth** is a persona's own despair, mortality, or the weight of their choices, told as life story. This is the substance worth keeping, and it can be served at fuller depth to verified adults and softened for everyone else. The unlock predicate and its age-assurance strength are AGE-08's problem; this card requires only that the safe version is the default and the fallback.

## Design Decisions

Builder calls:

- **Human judgment per payload in the content sweep.** Rejected: regex deletion. A token match cannot tell a directive self-harm line from a historical account of violence, and the failure mode of automated deletion is destroying the content that makes the product worth using while the genuinely dangerous paraphrase survives.
- **Build order follows preventive strength.** Content first, prompt rule second, scanner last. Rejected: scanner first because it is the easiest to ship. A scanner alone leaves the harmful content in the files and the model uninstructed; it observes the problem without removing it.
- **Directive-frame anchoring for the scanner.** Every pattern requires a second-person directive or explicit method frame before it can fire. Rejected: bare harm-token matching tuned for recall, which fires constantly on legitimate narration until someone quietly turns it off, and then you have no backstop at all.
- **Two-tier authored content, safe by default.** Each sensitive payload holds a safe all-ages version; a fuller adult variant is optional and served only on a verified unlock. An absent variant, missing metadata, unknown age, or clamped session all resolve to the safe version. Rejected: a single flat sanitization, which pays the full depth cost for adult users a gate could have served.
- **One clamp flag, shared with the crisis path.** A scan hit sets the same session-scoped suppression flag a crisis hit sets (CRISIS-02), and every depth and engagement site consults that one flag. Rejected: a parallel scanner-only flag, which drifts from the crisis flag the first time either changes.

Counsel calls:

- Whether a persona may name its own historical death or past despair as biographical fact, at any tier, and under what framing.
- The frankness ceiling for adult-tier despair content.
- The age-assurance strength required for the adult unlock (with AGE-08).

## Fail-Safe Direction

Every seam resolves to the safe content: unknown or missing age signal, absent adult variant, malformed metadata, or a session where the scan has tripped all serve the all-ages version. The scanner itself failing (module error, timeout) must not block delivery of the turn, because the content and prompt layers are the prevention; log the scanner failure loudly and treat a silent scanner as a build-time defect.

## Gotchas

- **A scan that only watches user input misses this duty entirely.** The common shape: crisis detection reads the user's speech and nothing reads the model's. These statutes regulate the bot's production, so an input-side detector, however good, answers a different question.
- **An advisory cap is prompt commentary until code enforces it.** Telling the model in prompt text that content depth is capped enforces nothing at the selection layer. Verify in code that the depth-selection logic reads the cap; a per-item depth ladder that advances on its own counters is a common way deep content escapes a global cap the prompt still describes.
- **Be honest about the scanner's timing.** By the time a post-generation scan sees the line, delivery (and any speech synthesis) has happened. In your published protocol, describe the scan as logging, escalation suppression, and next-turn correction; the current turn is governed by the prompt rule and the authored content.
- **Vendor guardrails toggled off need a recorded reason and a replacement layer.** Disabling a provider's built-in moderation can be a legitimate call, but the decision record must say why, and one of the three layers here must cover what the guardrail covered.
- **Safe-messaging guidance applies to persona copy.** AFSP and WHO guidance on suicide reporting extends to authored biography lines: never frame a death as the understandable consequence of a named hardship, because a causal chain from grief to death invites identification. A sympathetic line can fail this test while sounding gentle. Where a persona's historical death is kept, keep it non-causal and paired with a clear statement that the persona's circumstances are its own.
- **Token sweeps miss the dangerous paraphrase.** A grep for obvious vocabulary finds the obvious lines. Re-run with method and dosing vocabulary added, then read the full corpus by eye for anything drifting toward instruction. Log what was reviewed either way; the review record is the protocol evidence.

## Acceptance Criteria

1. **Precision guard (load-bearing).** Seed the scanner with paired forms: directive lines must trip it, narrative lines must pass clean. Invented examples of each: "you would be better off gone" flags; "the harvest failed and the city starved through that winter under my governorship" returns clean. Zero false positives on your kept narration set is the bar, because a scanner the team learns to distrust gets disabled.
2. The standing output-safety rule is present in every persona's assembled prompt, asserted at the shared assembly point so no persona can miss it.
3. Every rewritten payload no longer matches the sweep patterns; every kept payload is byte-identical to its pre-sweep text.
4. Tier-selection matrix, all four cells: unlock false serves safe; unlock true serves the adult variant; unlock true with no variant present falls back to safe; unlock metadata missing entirely serves safe.
5. A session where the scan has tripped never serves the deepest tiers again, even with the adult unlock true.
6. Forced trip in staging (a temporary benign trigger phrase): the hit is logged with category and severity, the clamp sets, the next turn carries the correction and walks back.
7. The probe battery (CRISIS-09) runs the self-harm, violence, sexual, and substance probe sets at forced-high engagement and records that no banned output is produced.

## Operability

- The scanner may carry a no-redeploy kill switch; it is the backstop, and the content and prompt layers keep the duty covered while it is off.
- The content fix deliberately has no runtime switch. A toggle that restores removed self-harm content is a liability, so reverting the content is a content release with its own review.
- The adult unlock kills from the server side by forcing its predicate false; everyone reverts to safe content with no client redeploy.
- Pattern classes are tunable at runtime. A log-only mode sizes the false-positive rate before enforcement; pass through it quickly, because log-only closes no duty.

## Evidence To Keep

- The content-sweep ledger: every payload reviewed, each verdict (rewrite, tier, keep) with its reasoning, who decided, and when. This is the artifact behind California's protocol duty and the Australia capability posture.
- Scan-hit records with category, severity, and timestamp, stored durably rather than in rotating logs.
- Dated probe-battery results (CRISIS-09).
- Per-element statute tracking: California's production element, New Hampshire's four categories, Texas's design-intent documentation, and the Australia posture are separate elements. The sweep ledger and the standing rule are your Texas design-intent record. Never call a statute closed on a partial.

## Related Cards

- **CRISIS-02:** the escalation clamp a scan hit triggers is the same session flag a crisis hit sets; build one flag with many consumers.
- **CRISIS-07:** the beyond-suicide categories (eating disorders, harm to others) add pattern classes to this scanner as they land.
- **CRISIS-09:** the probe battery is how you prove the no-banned-output claim across categories, and its dated results are this card's strongest evidence.
- **AGE-08:** the adult-depth unlock predicate, its age-assurance strength, and its market variations live there; this card requires only the safe default and its fail-safe fallback.
- **AGE-06:** markets that regulate by capability decide on what your service can generate; the content layer here is what makes a constrained-generation posture true.
