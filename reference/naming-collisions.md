# Naming collisions — Chat is not always Chat

Names that mean more than one thing in CRM automation territory. Cards flag
these with ⚠. In this territory class the collisions below recur constantly;
a new map should keep the ones that apply and add its own.

## "Multi-Guide" is three different nouns

The worst tripwire in the worked territory, and the shape repeats anywhere a
bundle exists:

| The name | What it actually is | Written by |
|---|---|---|
| `multi-guide` | An **input tag** — records that a contact took 2+ guides | the capture pipeline |
| `PAI — Multi-Guide` | A **campaign** — the sending machine for those contacts | the owner, in the CRM |
| `PAI-Multi-Guide-Active` | A **state tag** — records that the machine is mid-run | the campaign's Day-0 action |

A trigger exclusion that names the campaign instead of the input tag excludes
a tag that exists on zero contacts — it compiles, saves, and protects nobody.
This exact mistake was made by the system's own builder, on build day, with
the docs open. A cold model gets no benefit of the doubt.

## "Hashtag" vs "tag" — one word, two stores

In kvCore they are the same object in the UI — but the API keeps **two
stores** (create-payload `hashtags` vs the tags endpoint), and writing one
does not populate the other. A pipeline that writes only one store produces
contacts that look tagged in one view and bare in another.

## "Smart Campaign" vs "Action Plan Template"

Same object, two UI names, depending on which BoldTrail screen you entered
from. A doc that says "build a Smart Campaign" and a UI that only shows
"Action Plan Templates" are describing the same door.

## "Completed" does not mean "received everything"

A completed-state tag means the lifecycle is RESOLVED — which includes
resolution by human conversation after one email, or by decree with zero
emails. Reading it as "got the full sequence" leads a builder to "resume"
sequences that must never resume.

## "Lead" — a row is not a contact

In territories with a capture pipeline, one person is often MANY rows in the
pipeline's table (one per form submission) and ONE contact in the CRM. Counts
taken from the wrong side of that line are wrong by design, not by bug.

## "Pause" — the word everyone reaches for

Vendor lore says campaigns "pause on reply." Whether any wiring exists for
that phrase in a given territory is a card-level fact, not an assumption —
in the worked territory it is a GHOST (see examples.md). When a reader says
"pause," make them point at the card that proves the wiring.
