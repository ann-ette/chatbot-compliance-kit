# DISC-05: Machine-Readable Marking Of Synthetic Output

**Duty:** synthetic audio and video that leaves your system must carry marking that software can read and detect, layered so that no single stripped layer erases it.
**Applies when:** your app generates synthetic audio or video (a talking avatar, a generated voice, rendered clips) and any of it can leave the app: recordings, exports, share flows, report attachments. EU reachability puts you in scope; a worldwide store listing counts as placing on the EU market.
**Statute layer last verified:** 2026-07-11. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| EU | AI Act Article 50(2) | Enacted | 2026-08-02, transitional window to 2026-12-02 for systems on the market before that date | Synthetic audio/video outputs marked in a machine-readable format and detectable as artificially generated. Commission guidance reads this as multi-layer: no single technique suffices on its own. | Up to EUR 15M or 3% worldwide turnover (SME: the lower of the two) |
| South Korea | AI Framework Act | Live | 2026-01-22 | Generative-AI notice and output labeling; the form is flexible, so it rides the same build as the EU duty. | Up to KRW 30M (about US$21K) |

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

6. **Whether to sign a voluntary code of practice.** The EU published a transparency code of practice on 2026-06-10 with a signatory deadline of 2026-07-22; signing is a presumption-of-conformity path that makes the marking posture more defensible during the transitional window. Check whether that window is still open for you, whether a successor path exists, and make the signature decision with counsel, on the record, before the deadline on your compliance calendar (OPS-03).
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
