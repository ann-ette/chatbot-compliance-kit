# Data Flows: The Single Source Of Truth

A blank operating template. Copy it into your repo, delete the illustrative rows, and fill it with your real flows. This is the one document the data cards refer to as DATA-FLOWS.

## How To Use

This is the canonical map of every place user data goes. Its job is narrow and load-bearing: every answer you give a store privacy console, every line on your public privacy page, and every vendor named in your consent surface must trace back to a row in this file, so those claims are auditable instead of remembered (DATA-07).

Rules for keeping it true:

- **One row per flow.** A distinct recipient receiving a distinct category for a distinct purpose is its own row. If one vendor receives conversation excerpts for two features, that is two flows worth describing, even if they share a row.
- **Derive it from code and configuration, never from the architecture diagram.** The diagram is a snapshot of what someone remembers shipping. The audit target is what the running system sends today: server egress configuration, the SDK inventory, and every HTTP call site (DATA-01).
- **SDK-initiated flows count.** A crash reporter or analytics library that collects device identifiers is a flow even when your own code sends nothing. A new dependency enters this document when it enters the build, before it sends its first byte (DATA-07).
- **Guest and logged-out flows count.** Anything that runs before account creation (session identifiers, message content to the model, analytics events) is a row here too. A document that describes only the signed-in experience silently misses everything before the login wall.
- **This document is many views.** The store forms, the consent modal, and the privacy page are all views of these rows. Edit the flow here first, then re-derive the surfaces. Maintaining each surface by hand guarantees drift, and drift between your privacy page and your store form is visible to anyone with both open.
- **Update on any flow change.** A new vendor, a new SDK, a new data category, or a changed retention window updates this file in the same change that ships the flow, and fires the same trigger as your consent-version bump (DATA-01). A flow change can never bump consent while leaving this file stale.
- **Record attribution.** Note who last verified each row and when. A row is a claim with a date on it. Filled well, this table doubles as your GDPR Article 30 record of processing activities.

### Column Guide

- **Recipient/Processor:** the third party or internal store that receives the data.
- **Data Categories Sent:** which categories leave for this recipient, named from the Data Categories enumeration below.
- **Purpose:** why the data goes there, in plain words. This is also the store-console purpose string.
- **Region:** where the recipient processes or stores the data.
- **Sub-processors:** who the recipient hands the data to underneath (its own hosts, downstream vendors). "None declared" is an answer, not a blank.
- **Retention/TTL:** how long the recipient keeps it, as a verified window. "Unknown" declares broad and blocks the release until resolved (DATA-04, DATA-07 fail-safe direction).
- **DPA On File?:** yes, no, or pending, with the signing date. A pipeline vendor with no data processing agreement needs a dated risk decision instead (DATA-06).
- **Transfer Mechanism:** for data leaving its origin region, the lawful transfer basis: an adequacy decision, standard contractual clauses, or a framework registration verified by date (GDPR Chapter V, DATA-06). "Not applicable" when the data does not cross a border.
- **Deletion Path:** exactly how a user's data is erased at this recipient: an active deletion call keyed by a named identifier, or a verified short retention window as coverage (DATA-02). Name the identifier you persist at creation time so the delete has something to call.
- **Last Verified:** the date someone last confirmed this row against the live system and the recipient's actual behavior.

## Processor And Vendor Inventory

The three rows below are illustrative examples with invented values. Delete them and enter your real flows.

| Recipient/Processor | Data Categories Sent | Purpose | Region | Sub-processors | Retention/TTL | DPA On File? | Transfer Mechanism | Deletion Path | Last Verified |
|---|---|---|---|---|---|---|---|---|---|
| Speech-to-text vendor (example) | Audio; derived transcript (Messages) | Transcribe voice input | US | Vendor cloud host | 30 days | Yes (signed 2026-01-10) | Standard contractual clauses | Active: delete by conversation id | 2026-02-01 (example) |
| Document-generation vendor (example) | Name; Messages (quoted excerpts) | Render session report as a file | EU | None declared | 7 days | Yes (signed 2026-01-12) | Not applicable (processed in EU) | Active: delete by document id | 2026-02-01 (example) |
| Object-storage bucket (example) | Audio recordings; generated files | Store artifacts for later retrieval | US | Cloud host (self-managed) | TTL 90 days (lifecycle rule) | Yes (signed 2026-01-08) | Standard contractual clauses | Delete by storage key | 2026-02-01 (example) |

Blank row to copy:

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|

### Record The Declared Store Answers Per Row

The columns above describe the flow. To make store reconciliation a mechanical diff instead of a translation someone redoes each release, extend each row with the literal console answers that flow justifies (DATA-07):

- **Google Play Data Safety tuple:** data type, collected or shared, purpose, whether collection is ephemeral, whether it is optional. "Optional" has a specific meaning: the user can decline and still use the feature. A microphone flow that voice chat requires is required for that feature even though the app runs without voice.
- **Apple privacy label answer:** the data type and its collected or shared classification, kept consistent with the privacy manifest.

Store the whole tuple. A row that only says "we collect audio" cannot be diffed against the form. Reconcile in both directions every release: no row without matching console answers, no console answer without a justifying row.

## Data Categories

Name every category the same way across every row and every surface. The two categories chat apps most often get wrong are called out first, because a chatbot's core content lands in exactly the categories teams forget to declare.

- **Audio.** Raw microphone audio, voice recordings, and any derived audio features or voiceprints. Commonly under-declared. Amended COPPA treats voice audio and voiceprints as personal information, so for a product minors can reach this is among the most sensitive rows in the file (DATA-02, DATA-04).
- **Messages.** Typed text, conversation transcripts, chat content, and quoted excerpts sent onward for scoring, summarizing, or rendering. Commonly mis-declared as not collected or not shared. If message content reaches a model API, a report generator, or an analytics sink, each is a Messages flow.
- **Personal identifiers.** Account user id, device id, session id, and the guest device token that stands in for an account before sign-in.
- **Name and contact.** Display name, email, anything that names a person.
- **Affect and telemetry signals.** Sentiment, emotion estimates, engagement events, and per-turn scores derived from a session.
- **Usage and diagnostics.** Crash logs, performance traces, and analytics events. Watch for identity smuggled inside a payload (a device label, a full user-agent string).
- **Photos and media.** Avatars or uploaded images, where the product accepts them.
- **Coarse and precise location.** Region derived for routing, and any finer location, including what an IP address reveals. Never place location or any personal category in a URL query string.

Aggregate event counters that carry no personal data or message content are outside these categories, but the moment an event carries an identifier or an excerpt it becomes a Messages or identifier flow and earns a row.

## The Survivor-Table Hunt

The processor inventory above covers data leaving for a recipient. This subsection covers data that stays with you and outlives the thing it belonged to. Run this hunt on a recurring cadence (quarterly is a defensible default) and re-walk the live schema and storage, because every new feature can ship a new store (DATA-04).

Five recurring species to look for:

1. **Orphaned telemetry.** Per-turn affect or engagement snapshots keyed to a conversation, where the per-conversation delete removes only the conversation row and the snapshots survive, unreachable and undisclosed.
2. **Unreachable diagnostics.** Tables whose insert path never populates a user id, so every per-user delete matches zero rows silently. The payloads often smuggle identity anyway.
3. **Permanent "temporary" caches.** Response caches that copy user utterances verbatim into a permanent row while their own documentation says no user content is stored.
4. **Ownerless operational tables.** Token-revocation lists, waitlists, invite queues. No feature owns them, so no purge covers them, so they grow forever.
5. **Derived artifacts.** Generated files and summaries that quote transcripts and persist after the transcript purge window closes.

Also check the stores that are easy to forget are stores: application logs that recreate a table inside your logging platform on its own retention clock, in-process buffers in long-lived workers that a startup clear does not cap, and backups, whose snapshots hold purged rows until the snapshots expire.

Enumerate every internal store as its own inventory. The rows below are illustrative examples with invented values. Delete them and enter your real stores.

| Store (table / blob / cache / log) | What It Holds | Keyed To (parent) | TTL Or Written Retention Decision | Purge Job | Reaches Parent Delete? | Last Hunted |
|---|---|---|---|---|---|---|
| Per-turn affect snapshots (example) | Affect and telemetry signals | Conversation id | TTL 30 days | nightly retention job | Yes (cascade on conversation delete) | 2026-02-01 (example) |
| Response cache (example) | Messages (canonicalized) | None (global) | TTL 14 days | nightly retention job | Not user-keyed; TTL only | 2026-02-01 (example) |
| Generated report files (example) | Name; Messages (excerpts) | User id + conversation id | Written decision: kept 90 days as a user deliverable, disclosed | nightly retention job | Yes (deleted on user delete) | 2026-02-01 (example) |

Blank row to copy:

| | | | | | | |
|---|---|---|---|---|---|---|

Every store gets exactly one of: a TTL wired to a purge job that actually runs, or a written retention decision naming what is kept, why, for how long, and who decided. A store with neither fails the coverage check. Unknown defaults to a short TTL, never to indefinite retention.

## One Source Of Truth

Three surfaces describe these same flows to three audiences: the store privacy declarations, the consent modal, and the public privacy page. Maintained separately they diverge, and each divergence is discoverable by the person least convenient to you: a reviewer diffing your label against your consent screen, a regulator diffing your privacy page against your store form.

So the rule for every downstream claim is the same. A store console answer that has no justifying row here is unsupported. A public privacy-page or deletion-page claim that has no row here is unsupported (DATA-03, which governs page-matches-code). A data subject access or portability request is answered by walking this same inventory, so a flow you cannot find here is a flow you cannot honestly answer for (DATA-05). Reconcile in both directions, record who verified each surface and when, and never report the duty closed while any surface remains owed.

## Related Cards

- **DATA-01:** the consent surface renders from these rows; a flow change updates this file and bumps the consent version on the same trigger.
- **DATA-02:** the Deletion Path column is the processor-registry entry deletion propagation walks; persist the named identifier at creation time.
- **DATA-03:** every public privacy-page and deletion-page claim maps to a row here.
- **DATA-04:** the survivor hunt and the retention inventory live here; every retention claim maps to a row.
- **DATA-05:** access and portability requests are answered by enumerating these same flows.
- **DATA-06:** the DPA On File and Transfer Mechanism columns are the subprocessor register the EU infrastructure work depends on.
- **DATA-07:** this file is the source of truth that card requires; the store declarations derive from it and reconcile against it.
