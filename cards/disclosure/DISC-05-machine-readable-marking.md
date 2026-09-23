# DISC-05: Machine-Readable Marking Of Synthetic Output

**Duty:** synthetic audio, image, video and text that leaves your system must carry marking that software can read and detect, layered so that no single stripped layer erases it.
**Applies when:** your app generates synthetic media or text (a talking avatar, a generated voice, rendered clips, chat transcripts) and any of it can leave the app: recordings, exports, share flows, report attachments. EU reachability puts you in scope; a worldwide store listing counts as placing on the EU market. California, Vietnam and China now carry their own marking duties, and Connecticut's starts 2026-10-01 (see the table), so the EU is one instance of the pattern. Text is in the EU statute too: an exported transcript is synthetic text under Article 50(2), the practical marking layers for text are thin (container metadata, a provenance line in the export), and Commission guidance on text could not be read at the last pass, so record text paths in the inventory with the layer you can support and the gap you cannot.
**Statute layer last verified:** 2026-09-05; the rows named in the 2026-09-22 hotfix (CHANGELOG) corrected 2026-09-22. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| EU | AI Act Article 50(2) | Live | 2026-08-02. Regulation (EU) 2026/1744 (the Digital Omnibus on AI, in force 2026-07-27) adds an Article 111 transition: systems placed on the market before 2026-08-02 must comply by 2026-12-02 | Synthetic audio, image, video or text outputs marked in a machine-readable format and detectable as artificially generated, subject to a proportionality qualifier and a carve-out for assistive editing that does not substantially alter the input. The duty falls on the provider (50(3) and 50(4) fall on the deployer). Commission guidance is widely read as multi-layer, with no single technique sufficing; **that attribution is unverified in both directions**, because the guidelines PDF could not be extracted at the last pass | Up to EUR 15M or 3% worldwide turnover (SME: the lower of the two) |
| South Korea | AI Framework Act (Act No. 20676) | Live | 2026-01-22; MSIT is running a grace period of at least one year in which fines and fact-finding are suspended except for fatal accidents or serious human-rights harm | Generative-AI notice and output labeling. The Enforcement Decree splits the method into human-perceptible and machine-readable, and even the machine-readable route requires at least one human-facing notice, so a metadata-only build does not clear Korea. **Confidence: medium**; the final Decree text was not reached | Up to KRW 30M (about US$21K), suspended for the grace period |
| California (US) | SB 942, the AI Transparency Act, Bus. & Prof. Code Section 22757.6 as amended by AB 853 | Live | 2026-08-02 (delayed from 2026-01-01 by AB 853). Large-online-platform provenance duties 2027-01-01; capture-device duties 2028-01-01 | Provenance and disclosure duties for covered providers with over 1,000,000 monthly visitors or users, publicly accessible in California. SB 1000 and AB 2713 both amend this act again and sit on the Governor's desk (presented 2026-09-02 and 2026-09-08), deadline 2026-09-30. SB 1000 carries an urgency clause, so it takes effect the day it is signed and deletes the 1,000,000-user threshold from the covered-provider definition | State enforcement; read the act for the schedule |
| Connecticut (US) | PA 26-15 (Substitute SB 5), Section 15 | Enacted | 2026-10-01 | A covered provider (one that produces a generative AI system for images, audio or video with more than 1,000,000 users a month, publicly accessible to Connecticut residents for personal use) must, to the extent commercially and technically reasonable, include provenance data in audio, image or video content its system creates or materially alters, and make that data difficult to tamper with, remove or disassociate, with the Coalition for Content Provenance and Authenticity standard named as one method. Business-to-business uses, products that solely provide video game or interactive experiences, and upscaling, noise-reduction or compression tools are excluded | Unfair or deceptive trade practice, enforced solely by the Attorney General; Section 42-110g disapplied; no private right of action |
| United States | TAKE IT DOWN Act | Live | FTC enforcement from 2026-05-19 | Covered platforms that primarily provide a forum for user-generated content must offer a removal process for non-consensual intimate imagery, including AI-generated forgeries, and remove the image and known identical copies within 48 hours. The one live federal synthetic-media removal duty | Up to $53,088 per violation; warning letters went to fifteen named companies |
| Vietnam | Law on Artificial Intelligence, No. 134/2025/QH15, with Decree 142/2026 on technical marking | Live | 2026-03-01 (decree 2026-05-01); legacy systems by 2027-03-01 | AI-generated audio, image and video must carry identifying marks in a machine-readable format, and users must be told when they are interacting with an AI system. Cite the substance; the article numbering in circulation came from commercial databases | Not captured at last verification |
| China | CAC Labelling Measures, 人工智能生成合成内容标识办法, with national standard GB 45438-2025 | Live | 2025-09-01 | Explicit and implicit (metadata) marking of AI-generated content; imported into Order No. 21 by its Article 18, so it binds any companion product in China. A concentrated enforcement sweep against non-compliant apps ran 2025-11-25 | Order No. 21 enforcement: warning, ordered correction, suspension order |

## Am I In Scope?

- Does your system generate synthetic audio or video at all? A voice pipeline, an avatar renderer, or a clip generator each answers yes on its own.
- Can any of those bytes leave your system? Count every route: server-side session recording, user-facing clip export, a share sheet, a progress report with an audio attachment, an email digest with an embedded clip.
- The product shape changes which path bites, and every shape has one:
  - A coach that mails session recap clips is in scope through the mail path even if the app has no export button.
  - A fictional companion that lets users save voice notes is in scope through the save path.
  - A historical tutor with a talking avatar is in scope the moment any call video is recorded or shareable.
  - A branded agent that renders spokesperson videos for download is in scope through the download itself.
- If your product ships personas modeled on real people, living or dead, the marking question sits next to the separate deepfake-labeling analysis; the machine-readable duty here applies to the synthetic media either way.
- Are you reachable from the EU or Korea? If your store listing is worldwide and you have not geo-blocked, yes.
- Note the boundary with DISC-04: this card is about the exported bits themselves. The on-screen AI label is a separate duty and does not touch the exported file.

## What Passing Looks Like

- **An egress inventory first.** Enumerate every path where synthetic audio or video leaves your system before writing any marking code. Recording pipelines, clip exports, report attachments, share flows, support-tooling captures. The inventory is the deliverable that makes everything after it checkable.
- **A provenance manifest step on each egress path.** A C2PA-style manifest attached at the last point where the bytes are still under your control, asserting the content is AI-generated. One shared marking step that every path calls beats per-path implementations.
- **A documented multi-layer approach.** Container metadata (the manifest) plus watermarking where your pipeline can support it, alongside the visible human-facing disclosure layer that DISC-04 owns. Write down which layers each path carries and why.
- **Vendor capability confirmations.** If media originates from third-party generation vendors, ask each one in writing what provenance metadata it can emit natively, and record the answers. Native vendor marking is a layer you get cheaply; your own manifest step still wraps it.
- **A per-path coverage ledger** with three states: marked, planned, or not-applicable-with-reason. Every inventoried path lands in exactly one state.
- **During the transitional window,** a documented marking plan plus dated vendor confirmations is itself the defensible posture. The window ends on a date; the plan must show the build landing inside it.

Defensible defaults, with reasoning: the statute says machine-readable and detectable without naming a technique, and guidance says no single technique suffices, so the defensible reading is at least two machine-facing layers per path where the format allows it, with the gap recorded where it does not.

## Design Decisions

Builder calls:

1. **Inventory before implementation.** Rejected: marking the flagship export first and circling back. The flagship export is the path teams see; the recording pipeline is the path regulators find. The inventory converts an open-ended duty into a finite checklist.
2. **Mark at the egress boundary.** Attach the manifest at the last hop before bytes leave your control, on every path. Rejected: relying only on generation-time marks, because intermediate transcoding inside your own pipeline can strip them before the file ever ships.
3. **One shared marking step, called by every path.** Rejected: per-path marking code, which drifts and makes the coverage ledger unverifiable.
4. **Layer vendor-native provenance under your own manifest.** Take whatever metadata your media vendors emit, and add your own step regardless, since vendor capability varies and can change under you without notice.
5. **Keep this build separate from the on-screen label.** DISC-04's label is drawn by your app for the person watching; it lives outside the media pipeline and is absent from exported bytes. Budget and test the two as different controls that happen to serve neighboring clauses.

Counsel calls:

6. **Whether to sign a voluntary code of practice.** The EU published a transparency code of practice on 2026-06-10. The 2026-07-27 18:00 CEST cut-off was only for the published list of initial signatories (about 190 organisations by end of July); forms may be submitted at any time, so the window is open. Signing is a presumption-of-conformity path that makes the marking posture more defensible during the transitional window. Make the signature decision on the record, with counsel if you have any, and put the decision date on your compliance calendar (OPS-03).
7. **Which outputs count as synthetic under your architecture.** A rendered avatar clip is clearly synthetic; a screen recording a user takes themselves is the user's artifact. Where your product sits between those poles (an in-app recording feature that captures the synthetic stream) is a scoping call worth writing down.

## Fail-Safe Direction

Unmarked synthetic media does not leave the system: if the marking step fails on a path, the export fails visibly rather than shipping clean-looking unmarked bytes. When it is unknown whether a path carries synthetic media, treat it as synthetic and mark it, because the cost of an unneeded manifest is near zero and the cost of a missed path is the statute's headline fine.

## Gotchas

- **Teams mark the flagship export and miss the recording pipeline.** A common failure: the user-facing share flow gets a manifest while a server-side session recorder keeps writing unmarked synthetic video to storage, and that stored media later leaves through a support ticket or a report attachment. The inventory exists to catch exactly this.
- **Re-encoding strips manifests.** Container metadata dies at the first transcode, and most social platforms transcode everything on upload. This is the concrete reason guidance demands multi-layer: a watermark can survive a re-encode that deletes the manifest. Test the round trip; do not assume.
- **The on-screen label creates false confidence.** A persistent AI label rendered by the app reads as coverage to anyone eyeballing the product, and covers none of the exported bits. Say so explicitly in your compliance notes so nobody closes this duty by pointing at the screen.
- **The transitional window reads as a waiver and is a schedule.** Systems on the market before the applicability date get months, and the months are for building. Arriving at the window's end with neither marks nor a dated plan converts the grace period into evidence of delay.
- **New egress paths appear silently.** A feature that adds an email digest or a shareable highlight reel adds a marking obligation nobody flagged. Gate new media-writing code on a ledger entry so the inventory stays true after launch.
- **Vendor answers go stale.** A vendor that could not emit provenance metadata last quarter may ship it this quarter, and the reverse happens too. Date the confirmations and re-ask on a cadence.

## Acceptance Criteria

1. **Manifest validation per path (load-bearing).** For every path in the inventory marked as covered, export a real artifact and validate it with an independent C2PA-compatible verifier; the manifest must parse and assert AI generation.
2. **Round-trip survival test.** Re-encode an exported clip the way a hostile platform would; at least one machine-readable layer must survive, or the ledger records the loss as a known, reasoned gap.
3. **Inventory reconciliation.** Each release, sweep the codebase for media-writing and upload calls and reconcile the hits against the coverage ledger; an unledgered hit fails the check.
4. **Blocked-export test.** Force the marking step to fail and confirm the export fails visibly instead of producing unmarked media.
5. **Ledger completeness.** Every inventoried path is in exactly one state (marked, planned, not-applicable-with-reason), and no path has sat in planned past the transitional window's end date.
6. **Vendor file check.** A dated written confirmation exists for each media vendor in the pipeline, refreshed within the last two quarters.

## Operability

There is no kill switch on the duty itself, so the operational lever is per-path: any export or recording feature whose marking step is broken gets disabled rather than run unmarked, which means each egress feature needs an independent off switch that does not require a redeploy. Monitor the marking step's failure rate like any other pipeline stage; a silent fallback that ships unmarked bytes is the failure mode to design out. Stage the rollout by path volume, highest first, and keep the ledger as the rollout tracker.

## Evidence To Keep

- The marking-decision document: which layers, per path, and the reasoning, including where watermarking was infeasible and why.
- The egress inventory and the coverage ledger, dated at each revision.
- Vendor capability confirmations, in writing, dated, with the re-ask cadence noted.
- The code-of-practice decision: signed or declined, who decided, when, and the counsel input.
- Per-release validation outputs from the manifest verifier and the round-trip test.
- The transitional-window plan with its build dates, kept even after the window closes, because it proves the posture you held during it.

## Related Cards

- **DISC-04:** the persistent on-screen AI label; human-facing disclosure that never enters the exported file, which is why this card exists to own the exported bits.
- **OPS-03:** the compliance calendar carries this card's dates: the applicability date, the transitional end, and the code-of-practice signature deadline.
- **OPS-04:** if you exclude a market rather than mark for it, that is a geo-decision register entry with a recorded reason.
