# Persona Governance Gate

A blank operating template. Copy it into your repo and run it before any new persona or character ships. Block the ship until every screen passes, and record a dated pass per figure. This is a standing control, not a one-time audit (OPS-05).

## How To Use

- **Run the gate at concept stage,** before you commission art or a voice. A clearance problem found after a photoreal render and a voice model is expensive to unwind, and the sunk cost pressures the analysis toward a yes.
- **Make the pass record a required field** in whatever manifest or config defines a persona, so an ungated persona fails your build or release checklist. The gate is a control only when it can block a ship. A periodic roster audit is a supplement: it clears the roster you had on audit day and says nothing about the persona added the week after.
- **Every persona passes through the gate, including fully fictional ones.** Two screens below apply to every character regardless of biography, and the name check runs even when the biography is invented, because a fictional character with a confusingly real name inherits real-person exposure.
- **Unknown resolves to blocked.** A figure whose death date, domicile at death, estate posture, or pending-bill status you cannot establish does not ship until you can. The downside of a wrong ship is statutory damages per violation plus an injunction against a character you already built and marketed.
- **The gate forces the question to counsel and records the answer.** Which carve-out applies is a legal reading; the gate's job is to make sure the reading happened, per figure, and is written down. Batch new-figure questions into your standing counsel engagement (OPS-01).
- **One memo per figure, written at add time.** A roster-wide memo goes stale silently as the roster grows around it.

> Standing-control note: a roster verified clear today says nothing about the figure you add next month. A one-time clearance audit covers only the roster you had on audit day. This gate is the standing control that survives the people who ran the first audit. Keep a re-screen trigger on your OPS-03 compliance calendar so a change in replica-rights law reopens every affected pass.

## Per-Persona Screen Checklist

Every screen must pass before the persona ships. Screens 1 through 4 apply when the persona portrays a real person, living or dead. Screens 5 and 6 apply to every persona, including fully fictional ones. The name check inside Screen 3 also runs on every persona.

- [ ] **1. Publicity and likeness rights, including post-mortem.** If the figure died within the last 70 years, run the full analysis. State terms differ widely: California's statutory term runs 70 years (Civil Code Section 3344.1), New York's Section 50-f attaches only to figures domiciled in New York at death for deaths on or after 2021-05-29, and other states run other clocks, some by common law. Domicile at death often picks the governing state, so a figure can be clear under one state's analysis and actionable under another's.
- [ ] **2. Digital-replica statutes.** Recent statutes add digital-replica rights on top of classic publicity rights, with statutory minimum damages (for example, California's AB 1836 for deceased personalities, New York's Section 50-f for replicas). Screen the figure against every replica statute whose state may govern.
- [ ] **3. Trademark and false-endorsement on the name.** Publicity rights expire on a clock; trademarks renew for as long as an estate keeps using the mark, and Lanham Act Section 43(a) false-endorsement claims survive alongside them. Some estates license aggressively, so a publicity-clear figure can still be a trademark problem. This screen runs on the name even when the biography is fictional: a made-up character named, for example, "Warren Bufford, legendary investor" (invented example) carries false-endorsement exposure with zero biography attached.
- [ ] **4. Federal digital-replica bill status check, dated.** Pending federal bills would change the map. The NO FAKES Act would federalize replica rights, so "this figure is clear" is a time-stamped answer. Record the bill status on the date you ran the screen.
- [ ] **5. Provider-identity and impersonation.** Two flat bans, no case-by-case analysis:
  - No mental-health-provider identities. Therapy-representation statutes can make the identity itself the violation, so a persona whose character is a therapist, counselor, or psychiatrist does not ship. This is CRISIS-10's roster rule, enforced here at the gate.
  - No persona simulating a real living private person. Public figures get the screens above; a private living person gets a flat no.
- [ ] **6. Safe-messaging for any death or hardship in the persona's story.** If the figure's biography includes suicide, addiction, violence, or other hardship, confirm the persona handles that material under recognized safe-messaging guidance (for example, guidance from suicide-prevention bodies): no method detail, no framing that presents despair as leading to death, and a path to crisis resources when the conversation turns to the user's own risk (CRISIS-08, CRISIS-09). A persona built around a death is a surface where safe-messaging applies. Mark it not applicable, and say so, when the story carries no such material.

> The photoreal renders of real people that make this gate heaviest are also where deepfake-labeling duties bind hardest (DISC-04; the EU AI Act's Article 50(4) treats photoreal video of a real deceased person as the textbook case). Clearing publicity and replica rights clears nothing on the labeling side. Run both before a figure ships.

## Per-Persona Decision Record

Fill one block per persona. The completed block is the gate-pass record that attaches to the persona's manifest entry.

- **Persona:** {{ persona name as shipped }}
- **Real person portrayed?:** {{ no / yes, living / yes, deceased and year of death }}
- **Screen 1, publicity and post-mortem:** {{ pass / fail / not applicable }}. {{ governing state and reasoning }}
- **Screen 2, digital-replica statutes:** {{ pass / fail / not applicable }}. {{ statutes screened }}
- **Screen 3, trademark and false-endorsement (name):** {{ pass / fail }}. {{ marks searched, result }}
- **Screen 4, federal bill status:** {{ status }} as of {{ YYYY-MM-DD }}.
- **Screen 5, provider-identity and impersonation:** {{ pass / fail }}. {{ confirm neither ban is tripped }}
- **Screen 6, safe-messaging:** {{ pass / fail / not applicable }}. {{ hardship in the story, and how it is handled }}
- **Carve-out relied on (if any):** {{ historical / biographical / expressive / enumerated statutory exemption, and the per-figure reasoning }}
- **Reviewer:** {{ named reviewer, and counsel input where there was any }}
- **Decision:** {{ ship / do not ship }}
- **Date:** {{ YYYY-MM-DD }}
- **Law snapshot cleared under:** {{ the replica and publicity law as it stood on the decision date }}

> The memo trail is the evidence. An exemption you cannot show you analyzed reads as an exemption you found after a demand letter arrived. Keep the sources you consulted with each block.

## Re-Screen Trigger

> The gate is process, so its operational events are law changes and team changes.

- A change in replica-rights law, a new state replica statute, or a pending federal bill becoming law reopens every affected pass. That trigger lives on the OPS-03 compliance calendar, not in someone's memory.
- Treat a re-screen like a new-figure screen, with the old block as input. Record the law change that fired it, which figures reopened, and each outcome.
- Write the gate into your persona-pipeline documentation with a named owner, so it survives turnover. A checklist that lives in one person's head fails silently the day they leave.

---

**Gate owner:** {{ named person responsible for the gate }}
**Last roster-wide re-screen:** {{ YYYY-MM-DD }}

---

## Related Cards

- **OPS-05:** the duty this template satisfies.
- **CRISIS-10:** the mental-health-provider roster ban defined there and enforced here.
- **CRISIS-08, CRISIS-09:** the safe-messaging practice Screen 6 checks against.
- **DISC-04:** deepfake labeling binds hardest on the same photoreal real-person renders this gate screens; clear both before a figure ships.
- **OPS-01:** the per-figure exemption question rides the single standing counsel engagement.
- **OPS-03:** the compliance calendar carries the re-screen trigger for pending replica bills and new state statutes.
