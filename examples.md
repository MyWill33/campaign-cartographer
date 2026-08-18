# Worked map — the Port A Insider lead-nurture territory

One real map of one real territory: a live BoldTrail (kvCore) nurture system
for a working real-estate practice — six campaigns, a seven-tag state
machine, a website capture pipeline, and the vault documents that govern
them. It was built and certified across four days of live testing
(2026-08-14 → 08-17); every status below cites an observation, not a hope.
The later reader is a model: the campaign-builder agent that will extend
this system. Names of contacts do not appear on maps.

---

## The catalog

Every entry is either **CARDED** (a card exists below) or **uncarded** with an
honest pointer straight to where the truth lives. An uncarded noun is a noun
that has not yet earned a card — never a phantom pointer to a card that does
not exist.

**Campaigns** (Marketing → Smart Campaigns; all built as custom Action Plan
Templates — ⚠ see naming-collisions)
- `PAI — Buyer Starter Kit` · `PAI — STR Checklist` · `PAI — Location Match`
  · `PAI — Condo vs House` · `PAI — Risk & Insurance` — five single-guide
  intro drips, one shape × five → CARDED (one card covers the five)
- `PAI — Multi-Guide` — the bundle intro drip → CARDED
- Null badge shells (one per state tag, zero actions) → CARDED

**State tags** (govern what automation MAY do; never written by the website)
- `PAI-Manual-Nurture` — supreme override → CARDED
- `PAI-Nurture-Completed` — permanent resolver → CARDED
- `PAI-Conversation-Active` — transition marker → uncarded; its life is fully
  described in the conversation-transition ritual card below
- `PAI-Multi-Guide-Active` / `-Completed` — bundle sub-state, written and
  consumed by the Multi-Guide campaign → uncarded; see that campaign's card
- `PAI-Transaction-Active` / `PAI-Past-Client` — representation & post-close
  → uncarded (no transaction has exercised them yet; truth: vault state-machine
  spec §State Machine, transitions 4–5)

**Input tags** (written by the capture pipeline; record what the lead did)
- `multi-guide` — the 2+-guides record → CARDED
- `lead-magnet-*` (five) — guide-download records; each is one campaign's
  trigger → uncarded (truth: capture-pipeline card + trigger configs)
- `source-*`, `campaign-*`, `interest-*`, `timeline-*`, `dispatch-opted-in`
  — provenance and intent records; read by humans and smart lists, not by
  triggers → uncarded (truth: the sync service's tag mapper)

**Pipeline & records**
- Website capture pipeline (forms → leads table → CRM sync) → CARDED
- The leads table — system of record → CARDED
- The Dispatch audience (an email-platform segment fed by an opt-in checkbox)
  → uncarded (truth: the newsletter client code; one operational rule — its
  membership count gates the first newsletter send)

**Docs & rituals** (the vault governs; the CRM obeys)
- The conversation transition (three manual moves) → CARDED (ritual)
- State-machine spec, the 18 intro emails (copy v2.0), build checklist,
  six-tests run sheet, manual roster → uncarded; these ARE sources — cards
  cite them, so carding them would be photocopying the photocopier
  (truth: `operations/workflows/` in the owner's vault)

**Ghosts and leftovers** — CARDED below. Every territory has them; mapping
them is the difference between a map and a brochure.

---

## Card: the single-guide campaigns (one shape, five machines)

```
# CARD: single-guide campaigns (×5)
Type: campaign
Status: LIVE (clean enrollment observed twice — tests 1 and 4-part-1,
  2026-08-14)
What it is: Five parallel intro drips, one per guide, identical shape:
  Advanced Trigger on the guide's lead-magnet input tag + FOUR cumulative
  exclusions, then Day 2/6/11 emails, then an end action stamping
  `PAI-Nurture-Completed`. Plain-personal sender, no designed template.
Source: kvCore → Marketing → Smart Campaigns (the five `PAI — *` singles);
  email copy in the vault sequences doc, Sequences 1–5.
Moves when: a contact GAINS its trigger tag while carrying none of:
  `PAI-Manual-Nurture`, `PAI-Conversation-Active`, `PAI-Nurture-Completed`,
  `multi-guide`. Tags that pre-date campaign activation NEVER fire it.
Hits: its end action writes the resolver tag other triggers read; its
  enrollee appears in the Day-2 send clock (~48h from enrollment moment).
Does not hit: its four siblings (a contact enrolls in the matching one
  only) and any already-running enrollment (nothing evicts — removal is
  manual). ⚠ exclusions must name the INPUT TAG `multi-guide`, not the
  campaign — the builder's own build-day mistake.
```

## Card: the capture pipeline (where nouns are born)

```
# CARD: capture pipeline
Type: pipeline
Status: LIVE (in production since 2026-07-10; enrich-not-duplicate path
  verified live 2026-07-21)
What it is: Website forms → a row in the leads table FIRST (system of
  record) → CRM contact create-or-enrich → slugged input tags + a dated
  activity note. On a duplicate it ENRICHES (additive tags + note), never
  duplicates. Computes the distinct-guide count and writes `multi-guide`
  at 2+. Writes BOTH of the CRM's tag stores (⚠ naming-collisions:
  hashtag vs tag — one word, two stores).
Source: the site repo's sync service (lib/boldtrail/) and leads routes.
Moves when: any form submits.
Hits: input tags on contacts (its output IS the trigger fuel); the leads
  table; the sync-problem queue (rows flagged unsynced).
Does not hit: STATE tags — the pipeline never writes `PAI-*`, by law.
  That namespace boundary is the whole state machine's integrity.
```

## Card: the leads table (system of record)

```
# CARD: leads table
Type: record
Status: LIVE
What it is: The website's own database of every form submission — written
  BEFORE any CRM attempt, by design, so no CRM outage loses a lead. One
  person is many rows (one per submission) but one CRM contact (⚠
  naming-collisions: a row is not a contact). The distinct-guide count
  that mints `multi-guide` is computed HERE, not in the CRM.
Source: the site's database, `leads` table; schema in the repo.
Moves when: every submission inserts; the sync flips a row's synced flag.
Hits: `multi-guide` computation; the sync-problem queue (unsynced rows =
  the retry list); future conversion analytics (kept clean of test rows).
Does not hit: CRM contact counts or campaign state — it records what
  happened on the website, not what automation did about it.
```

## Card: PAI-Manual-Nurture (the supreme override)

```
# CARD: PAI-Manual-Nurture
Type: state-tag
Status: LIVE (test 5, 2026-08-14: a tagged contact submitted a guide form —
  enrichment ran, zero enrollment, zero email)
What it is: A human is personally working this lead. Hard stop for ALL
  automation — nothing overrides it, including new downloads. Applied by
  hand; roster membership lives in the vault's manual-nurture roster.
Source: the tag on contact records; vault state-machine spec (row 1).
Moves when: a human adds or removes it. Nothing else may touch it.
Hits: every trigger in the territory (all six exclude it); the roster doc.
Does not hit: enrichment — a tagged contact's downloads still write tags
  and notes (robots stay polite, just silent). And removal does NOT
  re-open intro automation for roster members: they also carry
  `PAI-Nurture-Completed`, the permanent inoculation. Two fences, one law.
```

## Card: multi-guide (the collision anchor)

```
# CARD: multi-guide
Type: input-tag
Status: LIVE (observed enrolling + excluding, tests 3/3b, 2026-08-14)
What it is: Written by the capture pipeline when an email's DISTINCT guide
  count reaches 2 — whether in one submission or across weeks. It is a
  RECORD of behavior, not a state; the state machine decides what happens.
Source: sync service (computes from the leads table); visible on any
  2+-guide contact's hashtag list.
Moves when: a submission makes a contact's distinct-guide count cross 2.
Hits: enrollment eligibility everywhere — it is the trigger of
  `PAI — Multi-Guide` AND an exclusion on all five single-guide campaigns
  (the same-day race fix: a contact born with it enrolls in Multi-Guide
  ONLY — observed, test 3b).
Does not hit: any RUNNING campaign. Exclusions gate the door; they never
  evict (observed three times). Removal from a running campaign is a
  manual act. ⚠ naming-collisions: "Multi-Guide" is three nouns.
```

## Card: PAI-Nurture-Completed (the permanent resolver)

```
# CARD: PAI-Nurture-Completed
Type: state-tag
Status: LIVE (observed blocking re-enrollment, tests 4/6, 2026-08-14→17)
What it is: The intro lifecycle is RESOLVED, permanently. A human
  conversation counts as successful completion — this tag is stamped at
  natural Day-11 completion AND at every conversation transition. It exists
  so no robot ever re-introduces the owner to someone they have met.
Source: vault state-machine spec (§State Machine, transitions 1–2); the tag
  itself on contact records.
Moves when: a campaign's end action stamps it, or a human stamps it during
  the conversation ritual.
Hits: every intro trigger (all six exclude it); Quarterly Keel eligibility
  (a planned long-nurture REQUIRES it). Removing it re-opens a contact to
  intro automation — that is almost never the intent.
Does not hit: email delivery already in flight, and it does NOT mean "got
  all the emails" (⚠ naming-collisions: Completed ≠ received-everything).
```

## Card: PAI — Multi-Guide (a sending machine)

```
# CARD: PAI — Multi-Guide
Type: campaign
Status: LIVE (auto-enrolled a real contact + auto-stamped its state tag,
  observed 2026-08-14)
What it is: The intro drip for 2+-guide contacts. Three emails (Day 2/6/11)
  + a Day-0 action stamping `PAI-Multi-Guide-Active` + end actions swapping
  Active→Completed and stamping `PAI-Nurture-Completed`. Enrolls ONCE per
  contact ever — its own state tags gate re-entry.
Source: kvCore → Marketing → Smart Campaigns → "PAI — Multi-Guide"; email
  copy lives in the vault sequences doc (Sequence 6, copy v2.0).
Moves when: a contact gains `multi-guide` and carries none of the five
  exclusion tags; or a human manually enrolls/removes.
Hits: its enrollee's single-guide campaign must be removed BY HAND (no
  auto-replacement exists — see ghost card); its Day-0/end actions write
  three state tags other machinery reads.
Does not hit: contacts who already carry `PAI-Nurture-Completed` — a
  returning reader gets a human note, never this machine.
```

## Card: the null badge shells (an honest invention)

```
# CARD: null badge shells
Type: shell
Status: LIVE (observed attaching on state-tag gain, 2026-08-14)
What it is: One campaign per state tag, triggered by that tag, with ZERO
  actions. They send nothing and stop nothing — they exist so a contact's
  STATE is visible in the campaign column, and because a shell attaching
  proves the automation sweep has visited that contact (a free sweep-timing
  beacon).
Source: kvCore campaign list (the shells named for their state tags).
Moves when: their state tag is gained; the shell attaches on the next sweep.
Hits: nothing. That is the point. (One planned exception: a Day-0 action
  inside the Conversation-Active shell to automate a ritual step — if
  added, that shell stops being a shell and needs a campaign card.)
Does not hit: sending, pausing, excluding — a reader who treats a badge as
  a sender will hunt for emails that never existed.
```

## Card: the conversation transition (a human component)

```
# CARD: conversation transition
Type: ritual
Status: LIVE (performed and verified on a live contact, 2026-08-17)
What it is: When a real two-way conversation begins, a HUMAN performs three
  moves: add `PAI-Conversation-Active` → remove the contact from every
  running PAI intro campaign by hand → add `PAI-Nurture-Completed`. The
  automation cannot perform this transition (see ghost card); the ritual IS
  the reply-handling layer.
Source: vault state-machine spec, transition 2; six-tests run sheet, test 4.
Moves when: a reply, substantive call/text, appointment, or property address
  arrives. (The owner's one-way welcome note does NOT count.)
Hits: the running campaign (manual removal), two state tags, and Quarterly
  Keel timing (its clock starts when Conversation-Active is later removed).
Does not hit: the CRM's reply detection — there is none wired (ghost card).
```

## Ghost card: pause-on-reply

```
# CARD: pause-on-reply
Type: campaign (claimed behavior)
Status: GHOST — a name with no wiring
What it is: Vendor lore and every operator's instinct say a running campaign
  "pauses when the lead replies." In this territory, replies route to an
  external inbox the CRM cannot see (no email sync connected), so no reply
  event ever reaches the CRM — nothing can pause on a signal that never
  arrives.
Source: six-tests run sheet, test 4 (2026-08-16→17): a live reply was sent
  to a mid-sequence contact; the CRM recorded nothing; the campaign kept
  running until removed by hand.
Moves when: never. That is what makes it a ghost.
Hits: nothing — but BELIEVING in it hits everything: a builder who trusts
  this ghost ships sequences that keep emailing people mid-conversation.
Does not hit: the conversation RITUAL still works — the human is the wiring.
  (If the email sync is ever connected, retest and re-status this card.)
```

## Leftover card: the stock-era search alerts

```
# CARD: stock-campaign search alerts
Type: record
Status: LEFTOVER — made by dead machinery, one kept deliberately
What it is: Weekly listing-alert emails auto-created by the CRM's stock
  campaigns before those were disabled (2026-08-10). The parent machinery is
  dead; the alerts it spawned survive independently. One is retained on
  purpose (its recipient opens it weekly — it now carries the inventory load
  for that relationship); the rest are fossils on older contacts.
Source: contact records' alert sections; the campaign-disable date in the
  vault checklist.
Moves when: weekly, on their own clock, independent of every PAI campaign.
Hits: recipient inboxes alongside any PAI sequence — a builder adding email
  volume should know these exist (merge, don't stack).
Does not hit: PAI state tags or triggers — alerts and campaigns share no
  wiring. New leads get alerts only if a human creates one (verified: all
  post-disable leads are alert-free).
```

---

## One change, walked

**The change:** a sixth guide is coming (a "Buy Now or Wait" magnet). The
builder — likely a model — wants a sixth intro campaign.

**Walk:** catalog → the single-guide-campaigns card (the new campaign is a
sixth instance of that shape) → its card names the trigger exclusions and
the Day-2 clock; its trigger fuel comes from the capture pipeline, so open
that card too. Two cards later, the map says:

- **Hits:** the capture pipeline (a new magnet slug must be mapped or the
  tag is never written); the leads-table distinct-guide computation (guide
  #6 counts toward `multi-guide` automatically — no change needed, but
  verify); the new campaign's trigger (MUST carry all four cumulative
  exclusions, including `NOT multi-guide` — the race fix); the new
  campaign's end action (MUST stamp `PAI-Nurture-Completed`); the
  Multi-Guide sequence's "read them in this order" email, which names the
  guides (copy edit).
- **Does not hit:** the state-tag set (it is closed — a new guide is an
  input, not a state; do NOT mint `PAI-Buy-Now-Active`); existing contacts
  with `PAI-Nurture-Completed` (the new guide download enriches their
  record and starts NOTHING — returning readers get a human, not a robot);
  running enrollments (nothing about a new campaign touches them).

Four cards opened. The builder knows every landing point of the change and
the two wrong turns it was about to take. Stop.
