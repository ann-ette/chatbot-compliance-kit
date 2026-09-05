# DISC-04: The Persistent AI Label

**Duty:** a standing on-screen marker tells the user the character is an AI, from the first frame, on every conversation surface.
**Applies when:** your app renders an AI character a user can converse with, especially live responsive video or voice of a real or realistic person, and it is installable in the EU, South Korea, or Utah. A worldwide store listing places you on the EU market.
**Statute layer last verified:** 2026-09-05. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| EU | AI Act Art 50(1) | Live | 2026-08-02 | Inform users they are interacting with an AI system unless that is obvious from context; a live conversational character of a real person is the non-obvious case | Up to EUR 15M or 3% of worldwide turnover (SMEs: the lower of the two) |
| EU | AI Act Art 50(4), definition in Art 3(60) | Live | 2026-08-02 | Label generated content that resembles existing persons and would falsely appear authentic (deepfake labeling). This paragraph binds the deployer. Where the content forms part of "an evidently artistic, creative, satirical, fictional or analogous work", the duty reduces to disclosing existence "in an appropriate manner that does not hamper the display or enjoyment of the work", which is the clause a persona product is most likely to be arguing about | Same as above |
| EU | AI Act Art 50(5) | Live | 2026-08-02 | The disclosure must be clear and distinguishable, delivered at the latest at first exposure | Same as above |
| South Korea | AI Framework Act (Act No. 20676) | Live | 2026-01-22; fines suspended for at least a year under an MSIT grace period | Generative-AI notice plus labeling of AI-generated output; at least one human-facing notice is required even where machine-readable marking is used, which this label supplies | Up to KRW 30M (about US$21,000), suspended during the grace period |
| Utah | AI Policy Act (SB 149 / SB 226; sunsets 2027-07-01 via SB 332) | Live | In force until the 2027-07-01 sunset unless extended | Truthful AI disclosure on a clear and unambiguous ask; persistent, conspicuous labeling is the safe-harbor posture | $2,500 per violation |

## Am I In Scope?

- Can a user hold a real-time conversation with your AI character? If yes, Art 50(1) attaches regardless of art style. Interaction transparency does not depend on how the character is drawn.
- Does your app render generated image, audio, or video that resembles a real person, living or dead? The Art 50(4) test, via Art 3(60), is whether the content "would falsely appear to a person to be authentic or truthful." It is not a photorealism test. Stylized, illustrated, or painterly rendering is a mitigating factor, not an exemption: motion plus live conversational response manufactures the impression of authenticity independent of surface texture, individual characters may sit closer to photoreal than your house style (a fictional character drawn from a living actor's likeness, an illustrated coach persona modeled on a real trainer), and the Commission's draft guidance reads "deep fake" broadly, covering persons who "could have existed."
- Is the app installable in Korea or Utah? Korea's labeling rule and the Utah safe harbor ride the same pixels as the EU build; one label satisfies all three.
- Planning to rely on Art 50(1)'s "obvious from context" carve-out? A character presented as a named person, speaking back in real time, is the case where AI nature is least obvious. That carve-out is for surfaces no reasonable user could mistake, not for immersive character products.

## What Passing Looks Like

- A small persistent AI marker on screen, visible from first exposure, on every surface where the character appears: the idle character screen and the live call, through connecting, reconnecting, and captions-on states. Art 50(5) wants the disclosure at the latest at first exposure; a marker present from the first frame clears that by construction.
- The marker sits at the screen level of your app, not inside the media view that renders the character. That way it shows even when the media fails to load.
- A legibility floor. "Clear and distinguishable" is a legal bar, not a style preference. Thin and handwriting faces fail at small sizes; hold the marker at roughly 18 to 20 points with a contrast treatment (text shadow or scrim) over bright and dark artwork. Do not shrink it to look subtle. Leave system font scaling on: a legal disclosure that grows with accessibility settings is more clear, not less.
- Transcript speaker labels carry the AI mark in both places transcripts exist: the rendered bubble (for example "Cleopatra (AI)") and the copy or share export string. Shared transcripts travel; a mark that lives only in the rendered view dies at the share sheet.
- Permission-dialog strings name the AI nature where you author them. Example, marked as an example: "AppName needs microphone access for voice conversations with AI characters." On Android the OS supplies the runtime-permission dialog text, so there is no equivalent developer-authored string to fix there.
- An AI-nature line on the first-exposure surface, usually the first-run modal, so Art 50(5) has a home on the genuine first screen. Example, marked as an example: "Everyone you meet here is an AI."

**Boundary: recorded and exported media.** A live UI overlay drawn by your app is not burned into recorded or exported video, and this card does not claim it is. Marking synthetic audio, image, video and text that leaves the app is machine-readable marking under EU Art 50(2): a C2PA-style manifest on egress and export paths, layered with other techniques on the widely held reading that no single technique suffices, with a transitional window (to 2026-12-02 for systems on the market before 2026-08-02, set by Regulation (EU) 2026/1744) that covers the build for a fixed time. That is DISC-05. Do not let the on-screen label create the impression exported clips are covered.

## Design Decisions

**Builder calls:**

- **Overlay at the app layer, not inside the media view.** The app layer wins on three counts: one implementation covers every platform your UI framework covers, the marker survives a media-view load failure, and there is no coupling to a vendor's rendering page. Rejected: injecting the label into the media or video layer, which is per-platform, fragile, and can be obscured by the video itself.
- **Brand-integrated marker over a generic chip.** Rendering the marker in your own wordmark style makes it read as part of the product rather than bolted-on chrome, which helps it survive design review and stay shipped. The constraint is the legibility floor above: if your brand face is thin, size and contrast compensate, never the reverse.
- **Anti-nag scope.** The persistent marker, the transcript labels, and the first-exposure line carry the duty. Do not pepper "(AI)" onto every string in the product; loading and flavor copy stays clean. Over-labeling reads as nagging and trains users to ignore the disclosure that matters. Rejected: marking every character-adjacent string, which adds noise without adding legal coverage.
- **Corner placement.** Art 50(5) does not require the label to be centered or to cover the character. A corner position clear of your other overlays and the system home indicator satisfies "clear and distinguishable" without degrading the product.

**Counsel calls:**

- Whether your rendering style keeps a given character outside Art 50(4)'s deepfake definition, or whether real-time responsive video of a real person pulls it back in regardless of texture. This does not block the build: the label satisfies 50(4) if it attaches and is harmless if it does not. The answer only affects how the disclosure is described in your compliance file.

## Fail-Safe Direction

The marker's presence must not depend on anything that can fail: not the media view, not the network, not a vendor page, not a custom font load. If the brand font fails to load, fall back to a system face and render anyway. The label fails toward showing.

## Gotchas

- **The deepfake test is authenticity, not photorealism.** Teams read "our characters are stylized" as an exemption from Art 50(4). Art 3(60) turns on whether content would falsely appear authentic, and a moving, talking, responsive video of a real person manufactures authenticity whatever the render texture. Treat style as mitigation for counsel to weigh, not a reason to skip the label.
- **Subtle fails.** The instinct to shrink the label until it disappears into the design defeats Art 50(5). If a reviewer squinting at your brightest character art cannot read it, it is not clear and distinguishable.
- **The export string is a separate code path.** A common failure: the rendered transcript bubble carries the AI mark, the copy or share export builds its lines from a different string and does not. Audit both.
- **Permission dialogs are disclosure surfaces.** A permission string like "voice chats with your favorite fictional characters" (example) that never says AI is a real gap on a surface every user sees before their first call.
- **First-run copy that personifies.** Welcome copy like "she remembers everything you tell her" (example) reads the character as a person on the one screen where first-exposure disclosure must land. Keep the poetry, add the plain AI-nature line.
- **Stacking order.** Give the marker its own place in your overlay stack, distinct from neighbors, and keep it below safety-critical surfaces. A crisis resource card (for example one showing 988 in the US) must never be able to sit under an AI marker. System-level modals win natively; the ones to check are your own positioned views.
- **A spoken disclosure alone leaves a standing gap.** A voice line at first meeting satisfies the interaction-notice moment but nothing carries AI nature for the hours of use after it. The persistent label is what covers the continuous standard between spoken disclosures.
- **Large accessibility text sizes.** Use positive-flow spacing around the first-run disclosure line, never negative margins; at the largest system text size a negative-margin hack pulls the line into the copy above it.

## Acceptance Criteria

- Load-bearing test first: the marker is visible on every conversation surface from the first frame, idle and in-call, through connecting, reconnecting, and captions-on states, and it remains visible when the media view fails to load (simulate the failure; do not assume).
- The marker is legible at the floor size over your brightest and your darkest character art.
- The marker intercepts no touches; every control beneath and beside it still works.
- Character transcript bubbles render the name plus the AI mark; user bubbles stay unmarked.
- A copied or shared transcript renders the AI mark on every character turn in the exported string.
- The AI-nature sentence that appears on more than one surface (marker accessibility label, first-run line) has a single source of truth, with a byte-identity consistency check across surfaces.
- A fresh install shows the updated permission-dialog string.
- The screen reader announces the AI nature on the marker.
- At the largest accessibility text size, the first-run disclosure line does not collide with the copy above it, and the marker does not crowd the character name or the home indicator.

## Operability

This control inverts the usual off-switch rule: no remote flag, config value, or experiment arm may be able to remove the marker, because its absence is the non-compliant state. Tunables (size, opacity, position) move only within the legibility floor. The EU deadline passed on 2026-08-02, so in the EU the label is overdue. Korea's duty has bound since 2026-01-22 with fines suspended for at least a year under the MSIT grace period, and Utah's is live until its 2027-07-01 sunset; treat the label as owed now in all three.

## Evidence To Keep

- Dated screenshots of the marker on every surface and state, bright and dark art, smallest and largest text sizes.
- The counsel memo recording the Art 50(4) scope question and its answer.
- Per-element tracking for Art 50: 50(1) interaction notice, 50(4) label, 50(5) first exposure, 50(2) machine-readable marking. The on-screen label closes the first three and does not touch 50(2); never call Art 50 closed on the label alone.
- The single-source-of-truth string file and the dated run of the byte-identity check.

## Related Cards

- **DISC-01:** the spoken and session-cadence disclosure; the persistent label carries the continuous burden between spoken lines, which is what lets the cadence stay anti-nag.
- **DISC-05:** machine-readable marking of recorded and exported synthetic media (full card later); this card's overlay does not mark exports, DISC-05 exists so that gap is owned.
- **DISC-06:** onboarding and purchase-flow disclosure; the consent and paywall surfaces carry their own first-exposure-grade notice, and the persistent label pairs with them for ongoing conspicuousness.
