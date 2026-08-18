# Walk order

## For a reader (human or model) entering a finished map

1. **Catalog first.** Find your noun by name or by type. It points to one card.
2. **One card.** Read it whole — it is under 15 lines.
3. **Collision check.** If the card carries a ⚠ collision flag, read that one
   entry in `naming-collisions.md` before touching anything.
4. **Stop.** Open a second card only when the first card's **Hits** line names
   it. The Hits line is the only legal corridor between cards.

## For a builder about to CHANGE the territory

1. Catalog → the card for the noun you are changing.
2. Read its **Hits** — every named object is a place your change lands. Open
   those cards only.
3. Read its **Does not hit** — that is the assumption you were about to make.
4. Check the status of everything you plan to lean on: leaning on a GHOST
   means your build depends on wiring that does not exist; leaning on a
   LEFTOVER means your build depends on machinery whose maker is dead.
5. Build. Then update the cards you invalidated — the map is wrong the moment
   the territory moves, and a stale card is a ghost in training.

## For the cartographer making a NEW map

1. Inventory: campaign list → tag list → trigger configs → pipeline → docs.
   Write the noun list with a provisional status for each. No cards yet.
2. Kill pass: which names on the list are dead, duplicated, or lies? Mark
   leftover/ghost candidates and note the evidence needed to convict.
3. Catalog: group the surviving nouns by type, one line each.
4. Cards: one per noun that someone changing the system could touch or trip
   over. Cite source on every card.
5. Collisions: any name that means two things in this territory gets an entry.
6. The four-door test (below). If any door fails, fix the map, not the reader.

## The four-door test (a finished map must pass all four)

A stranger or a cold model, given only the map and the territory, can:

1. Find the front door from the catalog.
2. Open one card and know what the thing is and why it is shaped that way.
3. Name what else moves if they change it — and the obvious wrong neighbor.
4. Stop, without loading the rest.
