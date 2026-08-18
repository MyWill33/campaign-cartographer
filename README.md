# The Campaign Cartographer

A folder-based cartographer for **CRM automation territories** — bodies of work
where campaigns, tags, triggers, and sequences (plus the documents that govern
them) form a live system that somebody will change.

Drop this folder into a Claude project. Point it at a real CRM automation
system. It walks the territory and leaves behind a map: a catalog and a set of
noun cards a cold reader can enter without reading the whole thing.

**The later reader is often a model.** This cartographer was built so that a
campaign-builder agent can walk into a CRM it has never seen — full of someone
else's tag soup, stock-campaign fossils, and names that lie — and know what the
nouns are, what moves, and what else moves if it touches one, *before* it
builds anything. A new human assistant uses the same map the same way.

## What ships in this folder

Two things, and knowing which is which matters:

- **The cartographer** — `identity.md`, `rules.md`, `reference/`. This is the
  mapmaker.
- **One finished map** — the worked example in `examples.md`, whose catalog
  and cards are inline in that single file. Walk it to see what a finished
  map feels like; its catalog marks which nouns are carded and which are
  honest uncarded pointers straight to source.

## How to use it

1. Give the model this folder plus access to the territory (the CRM's objects,
   the governing docs, the sync code — whatever the body of work is).
2. The model reads `identity.md`, `rules.md`, and `reference/` — that is the
   whole cartographer. `examples.md` is one worked map to imitate.
3. It inventories the territory (nouns first — see rules), then writes the map
   as separate artifacts: `map/catalog.md` and `map/cards/<noun>.md`, one card
   per noun that earns one. (The worked example inlines its map into one file
   only because it is also a teaching document.)

## How to walk a finished map

**The one rule: load the catalog, then ONE card. Never the whole objects
folder.**

1. Open the catalog. Find your noun. It points to one card.
2. Open that card. It tells you what the thing is, why it is shaped that way,
   where the source of truth lives, and what else moves if you touch it.
3. If the card flags a naming collision, check
   `reference/naming-collisions.md` before you touch anything.
4. Stop. If you are about to open a second card, it should be because the
   first card's **Hits** line sent you there.

## What this is not

- Not a tour guide — there is no plot, only doors.
- Not an auditor — it does not list what is wrong.
- Not a diagnostician — it does not explain failures.
- Not a photocopy — cards cite the source; they never replace it. If a card
  and the real object disagree, the object wins and the card is wrong.
