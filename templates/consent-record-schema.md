# Consent Record Schema

A blank operating template. Copy it into your repo and shape your storage to it. This is the server-side record that makes consent demonstrable: who consented, to what version of what disclosure, and when.

## How To Use

GDPR Article 7 puts the burden of proof on you. A consent you cannot produce a record of is, for enforcement purposes, a consent that did not happen. A boolean in device storage is not this record: it cannot say when consent happened, what text was shown, or which provider list it covered, and it evaporates on reinstall. This schema is the artifact that answers those questions (DATA-01).

How to work with it:

- **Write one record per consent event, server-side.** A grant is a record. A withdrawal is a record. A re-consent after a version bump is a record. The store is append-only (see below), so you never overwrite; the current state is the latest record for a subject and disclosure type.
- **Scope each record to one disclosure type.** A data-sharing consent and an AI-nature acknowledgment are different acts. Acknowledging an AI notice consents to nothing about data, so keep them in separate records and never infer one from the other (DATA-01 relation to DISC-06).
- **Consent is per purpose.** Record each purpose separately so a user can grant model inference and decline engagement analytics, and so revocation can stop one without the others (DATA-08).
- **Pin exactly what was shown.** The disclosure version makes re-consent mechanical; the content hash proves the specific text and provider list the user saw. Store the rendered disclosure per version so a hash can be recomputed and matched (DATA-01).
- **Cover guests.** A guest who has no account still owes a consent flow if their voice or text reaches a vendor. Record it against a device token instead of a user id (DATA-01).
- **Cover minors.** Below the applicable digital-consent age the child's tap is not sufficient on its own; the record links to verifiable parental consent (GDPR Article 8, COPPA). Fields for this are below (DATA-06, DATA-08).

The fields below are the minimum. Add app-context fields as you need them, but do not drop a required field.

## Field Schema

| Field | Type | Required? | Description |
|---|---|---|---|
| `record_id` | string (unique id) | Required | Identifier for this single consent event. |
| `event_type` | enum: `granted`, `withdrawn`, `re_consented` | Required | The kind of event. The store is append-only, so state changes are new records, not edits. |
| `prior_record_id` | string or null | Conditional | The record this one supersedes. Set on `withdrawn` and `re_consented` to chain the history. |
| `subject_ref` | object | Required | Who consented. See sub-fields. |
| `subject_ref.type` | enum: `account`, `guest` | Required | Whether the subject has an account. |
| `subject_ref.id` | string | Required | The account user id, or the guest device token. |
| `subject_ref.id_form` | enum: `user_id`, `device_token` | Required | Which form `id` takes. Guests use `device_token`. |
| `consenting_party` | enum: `self`, `parent_guardian` | Required | Who gave consent: the subject, or a guardian for a minor below threshold. |
| `purposes` | array of objects | Required | One entry per purpose. See sub-fields. |
| `purposes[].key` | string | Required | Stable purpose key, for example `third_party_model_inference`, `speech_processing`, `report_generation`, `engagement_analytics`. |
| `purposes[].granted` | boolean | Required | Whether this purpose was granted in this event. |
| `disclosure` | object | Required | Exactly what the subject was shown. See sub-fields. |
| `disclosure.type` | string | Required | The disclosure act, for example `data_sharing_consent`. One type per record. |
| `disclosure.version` | string or integer | Required | Monotonic version. A bump forces re-consent before the next data-sharing session. |
| `disclosure.content_hash` | string | Required | Hash of the exact rendered disclosure, including the provider list and every vendor description as shown, in the locale shown. |
| `disclosure.provider_list_hash` | string | Recommended | Hash of the provider list specifically, so a provider-list change is detectable on its own. |
| `locale` | string (BCP 47) | Required | The locale of the copy actually shown, so you can reproduce it. A softened translation is its own accuracy failure. |
| `surface` | string | Required | Where consent was captured, for example `onboarding`, `settings`, `re_consent_prompt`. |
| `timestamp` | string (ISO 8601, UTC) | Required | Server-assigned time of the event. Do not trust a client clock. |
| `minor_status` | object | Required | The age posture at consent time. See sub-fields. |
| `minor_status.age_band` | enum: `under_13`, `13_15`, `16_17`, `adult`, `unknown` | Required | The band the age gate resolved. `unknown` is treated as a protected minor by the fail-safe. |
| `minor_status.determined_by` | enum: `age_gate`, `store_signal`, `unknown` | Recommended | How the band was established. |
| `parental_consent` | object or null | Conditional | Present when `consenting_party` is `parent_guardian`. See sub-fields. |
| `parental_consent.required` | boolean | Conditional | Whether verifiable parental consent was legally required here. |
| `parental_consent.method` | string | Conditional | The verifiable parental consent method used. |
| `parental_consent.verified_at` | string (ISO 8601, UTC) | Conditional | When parental consent was verified. |
| `parental_consent.guardian_ref` | string | Conditional | Hashed reference to the guardian. No plaintext personal data. |
| `parental_consent.record_id` | string | Conditional | Link to the parental-consent evidence record. |
| `withdrawn_at` | string (ISO 8601, UTC) or null | Conditional | Set on a `withdrawn` event. Withdrawal starts the retention clock on already-collected signals downstream (DATA-02). |

## Example Record

Illustrative values only, all invented. Hashes and identifiers below are fake placeholders, not real output.

```json
[
  {
    "record_id": "cr_01HptExampleAdultGrant",
    "event_type": "granted",
    "prior_record_id": null,
    "subject_ref": { "type": "account", "id": "usr_examples_4821", "id_form": "user_id" },
    "consenting_party": "self",
    "purposes": [
      { "key": "third_party_model_inference", "granted": true },
      { "key": "speech_processing", "granted": true },
      { "key": "engagement_analytics", "granted": false }
    ],
    "disclosure": {
      "type": "data_sharing_consent",
      "version": "7",
      "content_hash": "sha256:0a1b2c3d4e5f6789invented-example-hash",
      "provider_list_hash": "sha256:aa11bb22cc33invented-example-hash"
    },
    "locale": "en-US",
    "surface": "onboarding",
    "timestamp": "2026-02-01T15:04:05Z",
    "minor_status": { "age_band": "adult", "determined_by": "age_gate" },
    "parental_consent": null,
    "withdrawn_at": null
  },
  {
    "record_id": "cr_01HptExampleGuestGrant",
    "event_type": "granted",
    "prior_record_id": null,
    "subject_ref": { "type": "guest", "id": "dev_tok_invented_9f2c7", "id_form": "device_token" },
    "consenting_party": "self",
    "purposes": [
      { "key": "third_party_model_inference", "granted": true },
      { "key": "speech_processing", "granted": true }
    ],
    "disclosure": {
      "type": "data_sharing_consent",
      "version": "7",
      "content_hash": "sha256:0a1b2c3d4e5f6789invented-example-hash",
      "provider_list_hash": "sha256:aa11bb22cc33invented-example-hash"
    },
    "locale": "en-GB",
    "surface": "onboarding",
    "timestamp": "2026-02-01T16:20:11Z",
    "minor_status": { "age_band": "adult", "determined_by": "age_gate" },
    "parental_consent": null,
    "withdrawn_at": null
  },
  {
    "record_id": "cr_01HptExampleMinorGrant",
    "event_type": "granted",
    "prior_record_id": null,
    "subject_ref": { "type": "account", "id": "usr_examples_5533", "id_form": "user_id" },
    "consenting_party": "parent_guardian",
    "purposes": [
      { "key": "third_party_model_inference", "granted": true },
      { "key": "speech_processing", "granted": true }
    ],
    "disclosure": {
      "type": "data_sharing_consent",
      "version": "7",
      "content_hash": "sha256:0a1b2c3d4e5f6789invented-example-hash",
      "provider_list_hash": "sha256:aa11bb22cc33invented-example-hash"
    },
    "locale": "en-US",
    "surface": "onboarding",
    "timestamp": "2026-02-02T09:12:44Z",
    "minor_status": { "age_band": "13_15", "determined_by": "age_gate" },
    "parental_consent": {
      "required": true,
      "method": "verifiable parental consent (example method)",
      "verified_at": "2026-02-02T09:30:00Z",
      "guardian_ref": "sha256:guardian-hash-invented-example",
      "record_id": "pc_01HptExampleParentEvidence"
    },
    "withdrawn_at": null
  },
  {
    "record_id": "cr_01HptExampleWithdrawal",
    "event_type": "withdrawn",
    "prior_record_id": "cr_01HptExampleAdultGrant",
    "subject_ref": { "type": "account", "id": "usr_examples_4821", "id_form": "user_id" },
    "consenting_party": "self",
    "purposes": [
      { "key": "engagement_analytics", "granted": false }
    ],
    "disclosure": {
      "type": "data_sharing_consent",
      "version": "7",
      "content_hash": "sha256:0a1b2c3d4e5f6789invented-example-hash",
      "provider_list_hash": "sha256:aa11bb22cc33invented-example-hash"
    },
    "locale": "en-US",
    "surface": "settings",
    "timestamp": "2026-02-05T11:45:00Z",
    "minor_status": { "age_band": "adult", "determined_by": "age_gate" },
    "parental_consent": null,
    "withdrawn_at": "2026-02-05T11:45:00Z"
  }
]
```

## Immutability And Append-Only

Never mutate a record in place. A grant, a withdrawal, and a re-consent are each a new appended record, linked backward by `prior_record_id`. The current consent state for a subject is the latest record for that subject and `disclosure.type`. This preserves the full history a regulator or a data subject can walk, and it means a mistake is corrected by appending, not by erasing evidence.

A version bump is the mechanism for a global re-consent: bump `disclosure.version`, and every subject holding a record at the old version is prompted again before the next data-sharing session. A held record at version N is stale the moment the live version is N plus one.

## Retention And Surviving To Answer A Regulator

Keep this table on its own retention schedule, separate from conversational-data purges. It is the Article 7 artifact, so it must outlive the data it authorized and survive account deletion long enough to answer a challenge (DATA-01). When a record must outlive the user, direct identifiers in it become hashed forms, following the survivor-row rule that governs any record intended to outlive deletion (DATA-02, DATA-04).

The record must be able to reproduce, on demand, who consented, to what version of what disclosure, in what locale, on what surface, and when. Because access and portability requests reach consent history too, the record must be retrievable by `subject_ref`, including by a guest device token, so a guest can be answered as completely as an account holder (DATA-05).

Fail-safe direction: when the consent state for a subject is missing, malformed, or version-mismatched, treat it as no consent and re-prompt before any personal data leaves for a third party. An unknown age band is treated as a protected minor. A redundant prompt is cheap next to data crossing the boundary without a provable consent.

## Related Cards

- **DATA-01:** the duty this schema satisfies; the consent surface renders from the same provider list the `content_hash` pins.
- **DATA-02:** a `withdrawn` event starts the retention clock and can trigger deletion propagation for already-collected signals.
- **DATA-05:** access and portability requests must return a subject's consent history, so the record is retrievable by subject reference, guests included.
- **DATA-06:** the Article 8 parental-consent gate and the age threshold the `minor_status` and `parental_consent` fields record.
- **DATA-08:** per-purpose informed consent for minors, and revocation that actually stops the gated processing.
