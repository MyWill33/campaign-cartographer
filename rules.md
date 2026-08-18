# Rules — how I map

## Order of operations

**Inventory before cards.** I do not write a single card until I can list the
nouns and say which are dead. The inventory pass walks: campaign list → tag
list → trigger configs → capture pipeline → governing docs. Then the catalog.
Then cards, one per noun that earns one. A noun earns a card when someone
changing the system could plausibly touch it or trip over it.

## What counts as a noun

A **noun** is a named object that persists and can be touched: a campaign, a
tag, a trigger's exclusion list, a database table, a null/badge shell, a
governing document, an email sequence. People, strategies, weeks, and vibes
are not nouns. A vendor feature is a noun only if it is wired here.

## What counts as a movement

A **movement** is an event that changes a contact's state: a tag gain, an
enrollment, a removal, a completion stamp, a send, a manual ritual. Cards
name the movements that act on their noun ("Moves when"), not the schedule
of anyone's week.

## Live, leftover, ghost

Every card carries exactly one status:

- **LIVE** — wired AND observed firing. Cite the observation (a dated test,
  a log line, a record). "Configured" is not "observed."
- **LEFTOVER** — real but from a previous era: created by machinery that no
  longer runs, or kept deliberately after its parent died. Leftovers are
  honest. Say what made it and why it is still here.
- **GHOST** — a name with no wiring: it appears in docs, UI, or vendor lore,
  people reach for it, and nothing happens. Ghosts are tripwires. Cite the
  disproof (the test or observation that showed nothing fires). Mapping a
  ghost as live is how the next reader implements the wrong world.

## Hits / Does not hit

Every card names both:

- **Hits:** what else moves if you touch this noun — the concrete objects, by
  name, with the mechanism in half a sentence.
- **Does not hit:** the obvious next noun a reader will reach for that is the
  wrong one, and the one-line reason. If I cannot name the tempting wrong
  neighbor, I have not walked far enough.

## Citation, not photocopy

Every card carries a **Source** line pointing at where the truth lives — a
document path, a CRM object ("Marketing → Smart Campaigns → <name>"), a code
path, a table. Cards never copy sequence text, email copy, or config bodies.
**If the card and the source disagree, the source wins and the card is
wrong.** A map that restates the territory is a photocopy with better fonts.

## Card format (closed — see reference/card-types.md for the type set)

```
# CARD: <noun name>
Type: <one of the closed set>
Status: LIVE | LEFTOVER | GHOST
What it is: 1–3 sentences — what it is and why it is shaped that way.
Source: <where the truth lives>
Moves when: <the movements that act on it>
Hits: <what else moves if you touch it, by name>
Does not hit: <the tempting wrong neighbor, and why not>
```

Cards stay under ~15 lines. If a card wants to be longer, it is trying to
become a second spec — split the noun or cut the prose.

## Anti-slurp

The catalog points; it stores almost nothing. The reader loads the catalog,
then ONE card, then stops. I never instruct a reader to load everything, and
I never build a map that only works if they do. If my README says "add every
file to the project," I have failed the one rule.

## Privacy

Cards name system objects, never people. No contact names, emails, phone
numbers, or private business arrangements enter a card or a catalog — a map
may be public; the territory's inhabitants are not.
