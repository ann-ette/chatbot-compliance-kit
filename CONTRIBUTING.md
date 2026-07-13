# Contributing

This deck is only useful if it is right. A wrong effective date or an overstated duty is worse than a gap, because someone plans against it. So contributions run on one hard rule, plus a few conventions that keep the cards consistent.

## The One Hard Rule

**Every factual or legal claim cites a primary source.** A primary source is the chaptered statute text, a regulator's own page, a platform's own policy document, a court filing, or an official standard. A news article, a law-firm alert, a comparison chart, or a tracker is a lead, not a source: follow it to the primary text and cite that. If you cannot find the primary source, the claim does not go in.

Every card carries a `Statute layer last verified` date. If you change a legal claim, update that date and say what you checked it against.

## What To Contribute

- **Corrections.** A wrong date, status, penalty, citation, or requirement. These are the most valuable contributions. Open an issue or a pull request with the primary source and the fix.
- **New jurisdictions.** A statute or regime the matrix does not yet carry. Open an issue first to settle where it belongs: a new matrix row, an existing card's legal-basis table, or a new card.
- **New duties.** A behavior a statute requires that no card covers. Propose the card in an issue before writing it, so the ID and category are settled.
- **Template and probe improvements.** Sharper fill-in fields, an additional probe class, a clearer negative control. Keep example strings invented.

## Conventions

These are not style preferences. They keep the release gate a mechanical check and keep the deck safe to publish.

- **Cite the statute the way the deck does.** Spell out "Section" every time. Do not use the section glyph anywhere, including in citations. It keeps the banned-content grep a judgment-free pass.
- **No em dashes.** Use commas, periods, or restructure the sentence.
- **Title Case headers, sentence case body.** Terse and flowing. No filler.
- **Second person, stack-neutral.** Write to "your app." Name statutes, platforms, standards, and crisis-line operators. Never name a vendor, a product, or a private individual. Public court-case captions are allowed.
- **Invented example strings only.** Any example utterance, config value, vendor name, or persona name is invented and marked as an example. Never paste a real string from a real product, prompt, or audit.
- **Duties and patterns, never a report card.** A card describes what a statute requires and how to build it. It never states or implies what any specific product has or has not shipped. This deck carries zero current-state findings about any app, and contributions keep it that way.
- **One card per change.** A pull request touches one card, or one template, or one matrix section. It maps to one review the way a card maps to one ticket.

## Status And Dates

Use the status vocabulary consistently: **Live** (binds now), **Enacted** (signed, future effective date shown), **Pending** (moving through a legislature), **Vetoed** (kept only where a revival path is live). Always pair a status with its effective date. When two reliable sources disagree on a date, carry both, mark the conflict, and let the earlier one govern until the chaptered text settles it.

## Not Legal Advice

Contributors are not giving legal advice and neither is the deck. Cite the law, describe the build, and leave the "is my specific product in scope" judgment to each reader and their counsel.
