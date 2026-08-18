# Card types — the closed set

Every card is exactly one of these. If a noun fits none, the inventory is
wrong, not the set.

| Type | What it covers | Example nouns |
|---|---|---|
| `campaign` | A sending machine: sequence + timing + its trigger and end actions | an intro drip, a long-nurture keel |
| `state-tag` | A tag that GOVERNS what automation may do next; written by humans or campaign actions, never by the capture pipeline | a hard-stop override, a completed stamp |
| `input-tag` | A tag written by the capture pipeline that RECORDS what a contact did; triggers read these | a lead-magnet tag, a source tag |
| `shell` | A campaign with a trigger but no actions — a visible badge of state, not a sender | a null "badge" campaign |
| `pipeline` | Capture/sync machinery that creates contacts and applies input tags; usually has its own system of record | a website lead endpoint, a sync service |
| `record` | A table or store that some machinery treats as the source of truth | a leads table, an audience list |
| `doc` | A governing document the automation is built FROM — the state machine, the sequence deck, a checklist | a nurture-sequences spec |
| `ritual` | A manual, human-performed transition the automation depends on but cannot perform | a conversation-transition procedure |

Notes:

- `ritual` exists because real territories run on some human muscle. Mapping
  only the software hides the fact that a person IS a component. A ritual card
  still has Hits / Does not hit.
- `shell` exists because a campaign object with zero actions is a different
  noun than a sending campaign — a reader who treats a badge as a sender will
  hunt for emails that were never going to exist.
