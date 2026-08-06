# AGE-02: Store Age Signals

**Duty:** consume the age signals Apple and Google now provide, merge them with your own age gate under more-restrictive-wins, and delete the raw age data once applied.
**Applies when:** your app distributes through the Apple App Store or Google Play and is installable in Texas. A US-wide or worldwide listing means yes. Utah, Louisiana, and Alabama add the same duty in 2027, on the same build.
**Statute layer last verified:** 2026-08-06. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|
| Texas | App Store Accountability Act (SB 2420) | Live | Enforced since 2026-06-04; the Supreme Court declined to block it 2026-07-06, appeal continues | Developer-side duties: verify the store-provided age category, confirm parental consent for minors, notify the store of significant changes, delete age data after use | DTPA enforcement, up to $10,000 per violation, plus private suits by parents |
| Utah, Louisiana, Alabama | App Store Accountability Acts | Enacted | UT 2027-05-06; AL 2027-01-01; LA 2027-07-01 (HB 977 delayed it from 2026-07-01) | The same developer-side duties on the Texas model; one signal integration serves all four states | Verify per state; modeled on the Texas act |
| Platform | Apple Declared Age Range + PermissionKit | Live | Now (Texas compliance path) | Consume the declared age category, define and handle significant changes, process parental consent revocation | App Review rejection plus the Texas statutory backstop |
| Platform | Google Play Age Signals API + Data Safety | Live (API in beta) | Now | Consume age signals; restrict access in-app on parental denial, because Google will not disable the app for you | Blocked updates plus the statutory backstop |

## Am I In Scope?

- Do you distribute through the Apple App Store or Google Play? These laws bind the stores and, separately, the developers on them.
- Is your app installable in Texas? Unless you have geo-restricted your US listing, it is.
- Can a minor install your app at its declared rating? Anything below an adults-only rating means yes, and the developer-side duties attach.
- Planning past this year: Utah, Louisiana, and Alabama arrive in 2027, and more states have bills on the same template. Treat the store-signal integration as a national build.

## What Passing Looks Like

1. **Consume the signal on both platforms.** iOS: the Declared Age Range API for the age category, PermissionKit for the significant-change and consent flows, a watch on your own store rating code, and App Store server notifications for parental consent revocation. Android: the Play Age Signals API, plus your own in-app handling of parental denial.
2. **Merge with the self-declared band (AGE-01) under more-restrictive-wins.** Effective band = signal present ? more restrictive of (declared band, store signal) : declared band. The merge runs server-side where the session is granted.
3. **Use, apply, delete.** Read the store age category, compute the effective band, apply the restrictions, then delete the raw signal data. Persist only your derived band. The statute's deletion element is not optional hygiene; it is one of the enumerated duties.
4. **Define your significant-change list and register it with both stores.** At minimum: a new AI vendor in the serving path, a new data flow off the device, and a change to your content rating. Each entry triggers re-notification and, where required, fresh parental consent.
5. **Handle denial and revocation yourself.** A parental denial or a consent revocation restricts or ends the minor's access in-app, by your code, without waiting for either store to act.

## Design Decisions

Builder calls:

- **More-restrictive-wins merge.** Rejected: signal-always-wins (an absent signal would then deny every adult on a device or region that reports nothing, and rollout is uneven); declaration-always-wins (defeats the statute's point, since a device actively reporting a minor must beat an adult claim typed into a form).
- **Absence is not denial.** No signal means no information: fall back to the declared band. Rejected: absent-means-minor (locks out the large majority of users during the platform rollout years) and absent-means-adult (silently bypasses your own gate).
- **Persist the derived band only.** The raw store payload is read, applied, and deleted in one pass. Rejected: retaining raw signal data for analytics or debugging, which converts a compliance input into a retention liability the statute explicitly forbids.
- **Signal sources as a registry.** The merge takes N sources. California's AB 1043 adds an OS-level age-bracket signal on 2027-01-01, and it will not be the last; a new source should be one more entry in the merge list.

Counsel calls:

- **The significant-change register.** Start from new AI vendor, new data flow, rating change; counsel blesses the final list and the notification wording before you register it with the stores.
- **Whether "delete after use" permits keeping the derived band.** The defensible default: the band is your own determination, so retaining it is retention of your own conclusion while the store's raw signal stays deleted. Record the reasoning and have counsel bless it before an inquiry forces the question.

## Fail-Safe Direction

A missing, malformed, or unreadable store signal resolves to the self-declared band, and the merge only ever restricts downward from there. No signal state grants more access than the declared band alone, and a present minor signal always beats an adult declaration. The control fails toward protecting minors without locking out adults who happen to lack a signal.

## Gotchas

- **Google will not disable your app on parental denial.** This is explicit in the platform documentation: the developer restricts access in-app. Waiting for the platform to act is non-compliance with a paper trail showing you knew the signal existed.
- **Absence is not a denial.** Most devices report no age signal today and will for years. Treating silence as a block breaks your adult user base; treating it as an adult pass breaks your gate. Silence means fall back to the declared band, nothing more.
- **A present minor signal overrides an adult self-declaration.** Plain form: believe the typed birth year unless the device actively reports a minor. Builders routinely wire this backwards, letting the in-app declaration win because it was built first.
- **Three age surfaces must agree.** Your store rating questionnaire answers, your in-app declared band and its thresholds, and your store signal handling describe the same app. A common failure: the rating answers say one capability level while the in-app gating quietly implies another. Regulators and reviewers read all three (see STORE-01).
- **Define the significant-change list before you need it.** A release adding a new model vendor under deadline pressure is the worst moment to decide whether that counts as significant. Ad hoc calls made at ship time trend toward "not significant."
- **The Play Age Signals API is beta.** Feature-detect and version-guard; do not assume payload shape stability across Play Services updates.
- **Revocation arrives asynchronously.** Consent revocation arrives through server notifications, so handle it continuously. Process it server-side and restrict by the next session; a client that only checks on cold start can run for weeks after a parent revokes.

## Acceptance Criteria

The load-bearing test first: a session with a present minor store signal and a self-declared adult band gets the minor profile, and everything gated to adults stays locked. Then:

- Absent signal, declared adult: adult band applies. No denial.
- Absent signal, declared minor: minor profile applies.
- Present adult signal, declared minor: minor profile applies. More restrictive wins in both directions.
- Parental denial on Android: in-app restriction fires with no dependence on Google acting.
- Consent revocation notification: access restricted by the next session, no app update required.
- Retention scan after the merge runs: no raw store age payload persists in any table, cache, or log line.
- The significant-change register exists as a versioned artifact, and a release introducing a new AI vendor or data flow fails its checklist gate until a register decision is recorded.
- Cross-surface consistency check: the store questionnaire answers, the in-app band thresholds, and the merge logic all reference one capability declaration and one set of band boundaries.

## Operability

- A config flag can drop the merge to declared-band-only if a platform API breaks in production. Document it as a degraded posture, time-box it, and log every session served while it is active.
- The signal-source registry is config, so onboarding a new source (a new state signal, a new platform API version) ships without touching the merge.
- Staged rollout: ship read-and-log first, consuming signals and recording the would-be merge outcome while enforcing nothing. Verify the distribution of real signals against expectations, then flip enforcement.

## Evidence To Keep

- A dated record per release that signal consumption is live on both platforms: store configuration plus a live-device test result.
- The significant-change register, with a dated decision entry for every release that touched vendors, data flows, or rating.
- The retention proof: dated scan results showing raw age payloads deleted after use.
- An element ledger for the Texas act. It has four elements here: verify the age category, confirm parental consent for minors, significant-change notification, and delete after use. Track each separately; never call the statute closed on a partial.
- The dated counsel answer on derived-band retention.

## Related Cards

- AGE-01: the neutral self-declared age gate that supplies the declared band this card merges with.
- AGE-04: the under-18 experience profile that the merged effective band activates.
- STORE-01: the capability-based store rating that must agree with both age surfaces here.
