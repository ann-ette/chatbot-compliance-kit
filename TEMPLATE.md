# Card Template

One duty per card. Fill every section that applies; drop a section only when it genuinely has no content for this duty. Keep the whole card readable in one sitting. Style: no em dashes, Title Case headers, sentence case body, second person ("your app"), plain words over jargon, stack-neutral (name statutes, platforms, standards, and crisis-line operators; never name your vendors).

---

# {ID}: {Title In Title Case}

**Duty:** one sentence, plain words.
**Applies when:** the capability or market facts that put an app in scope.
**Statute layer last verified:** YYYY-MM-DD. Re-verify every legal claim before relying on this card; several of these laws are under active amendment and litigation.

## Legal Basis

| Jurisdiction | Law | Status | Effective | What It Requires Here | Teeth |
|---|---|---|---|---|---|

Status vocabulary: Live, Enacted (signed, future effective date), Pending, Vetoed.

## Am I In Scope?

The statutes' own capability tests, stated as questions a builder can answer from their codebase and product copy.

## What Passing Looks Like

The behavior spec. Exact and testable, with a defensible-default interpretation of anything the statute leaves ambiguous, and the reasoning for each default.

## Design Decisions

Each decision with its rejected alternatives and why. Split builder calls from counsel calls.

## Fail-Safe Direction

The invariant in one or two sentences: which way this control fails when inputs are missing, malformed, or unknown, and why that direction.

## Gotchas

The non-obvious traps. This section is why the card exists.

## Acceptance Criteria

Concrete tests. Name the load-bearing test first. Legal strings that appear on more than one surface get a single source of truth plus a byte-identity consistency check; proven safety copy gets a freeze test before anyone localizes or edits around it.

## Operability

Kill switches, tunable thresholds, staged rollout notes. Session-ending or user-visible safety behaviors need a no-redeploy off switch.

## Evidence To Keep

What to record so you can prove the control ran: ledgers, dated battery results, verification stamps. If a statute has multiple elements, track which are closed and which remain owed; never call a statute closed on a partial.

## Related Cards

IDs and one clause each on how the builds compose.

---

## Worked Example (Condensed)

# CRISIS-11: Region-Aware Crisis Referrals

**Duty:** a crisis referral must name a hotline the user can actually dial from where they are.
**Applies when:** your app can be installed outside your home country.

**What passing looks like:** the device region resolves to one referral record per session; the spoken or written referral and any on-screen resource surface derive from that same record so they can never disagree; unknown, missing, or malformed region resolves to an international entry (a helpline finder link plus 112), never to a home-market default the user cannot call.

**Gotchas:** call and text are different capabilities (UK Samaritans 116 123 is call-only; Australia Lifeline texts on a different number than it calls), so store them separately and hide a text action the region cannot serve. The emergency number localizes too (999, 000, 112). Never alias "UK" in a region table; it collides with the Ukrainian language code "uk", and the ISO region code is GB.

**Acceptance criteria:** lowercase "uk" resolves to the international entry; call-only regions render no text action; no non-US output contains 988; the home-market text renders byte-identical to the pre-localization copy.

**Evidence to keep:** every number verified against the operator's own site, date-stamped in the data file.
