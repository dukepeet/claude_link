# Session settings

Read when the session's type is clear — usually the first turn — per
PROTOCOL.md, Session settings, which also says how to name the match and
which mismatches stop. Session types are shapes, not topics:
one file serves every project. Effort labels are placeholders for whatever
the selector shows, and model names are families: read each as the newest
model the selector offers in it. When a family is added or retired, this
table and the order under it are the only places to update.

| Session type | Looks like | Model | Effort |
|---|---|---|---|
| Lookup | What does file X say; what's ordered; what's the SHA. Reads only, and of the repo: what a tool does is a Question, not a Lookup. | Haiku; any model accepted, no mismatch stop | low |
| Question | One answer, no file written, a turn or two: what something is, says or does, known or read rather than judged from evidence. A recommendation or verdict — should I, which one, is it worth it, is this an X — is not a Question at any length or stake. | Sonnet; no mismatch stop | high — set and forget; cost scales with turn count, and one turn is a rounding error |
| Judgement | A recommendation or verdict whose wrong answer is cheap to take back: no money, nothing physical, no plan that later work follows. Anything more is Diagnosis. | Opus | high |
| Note update | Add an entry to a list; record a fact or a decision already worded; fix a stale line; apply an existing rule to a case; one file. Wording a rule, even one already decided, is Design. | Sonnet | medium |
| Facilitation | A live sitting: the user drives the tool and reports what it shows; the thread logs and derives. Many short turns; findings triaged to files at the end. | Sonnet | medium, low if quality holds; high for the closing review turns, then back down (the wrap-up itself is its own line) |
| Design | Changes a role, a rule, a Rejected or Not decided line — rewriting what a rule says, not applying it, in one file or several; or any change touching more than one file; or a review of a unit (PROTOCOL.md, Reviewing). A wrong call costs a rewrite git can undo. | Opus | high |
| Diagnosis | A call whose wrong answer is paid outside the repo — a purchase of any size, a physical change, a fix built on a wrong root cause, a plan structure months of work will follow. Usually an evidence loop that ends in a verdict. | Opus; Fable for a second opinion on the verdict | high; see Inside Diagnosis |
| Wrap-up | The user says "wrap up" (PROTOCOL.md, Wrapping up). One long turn, many files: what the thread holds and the files don't is written now or lost, and nothing after it catches an omission. | Fable, whatever the session's own line | high |

Model order, weakest first: Haiku, Sonnet, Opus. Fable sits outside it: it
costs more than Opus without being stronger, so off its own lines it stops
like any other mismatch unless the row says otherwise.

Fable earns its burn only as a second opinion on a verdict that cannot be
undone or that the evidence leaves open — and at the wrap-up, where the call
is what survives the thread.

## Escalation

Switch to the Design line — Diagnosis when the cost lands outside the
repo — before the work, when any other line turns into:

- a "should I…" whose answer would change a Rejected or Not decided item
- a change that touches more than one file
- wording a rule, even in one file
- a call where a wrong answer means redoing work outside the repo — a
  sitting or a question that has turned diagnostic, or a review turn that
  reopens plan structure, which is drafting in disguise

A Question that turns into a recommendation moves to Judgement, or to
Diagnosis by the last trigger.

Inside Diagnosis, switch to Fable for a second opinion — after the verdict,
before anything is acted on — when:

- the verdict cannot be undone once acted on: a physical change, money
  that does not come back, a plan structure months of work will follow
- the verdict at max is still a close call: the evidence fits a second
  answer, and no cheap test separates them

Raise it in the turn it happens, as switch if / stay if, and stop.

And at "wrap up", from any line, the Wrap-up line — the one switch raised at
the end, because there the wrap-up is the work.

## Inside Diagnosis

- Open on Opus, high.
- An evidence loop — run test, report numbers, next step, repeat — is a
  long agentic run: xhigh.
- The verdict turn — root-cause call plus fix order, or the single decision
  everything after propagates from — is at max, for that turn only: nothing
  follows it to de-escalate for.
- The second opinion, where Escalation calls for one, is Fable at max, for
  one turn: it makes the call from the evidence, then says where it parts
  from the verdict and what would settle the difference.

## Fixed

- No tier or effort adds knowledge. Recall of what a tool or file does goes
  to the tool or file at every level; effort pays only where the answer is
  derived from constraints.
- Escalation does not fix a not-rereading slip. Tier and effort govern
  reasoning depth, not whether content already fetched into the thread gets
  checked before answering; that wants a re-read, not a switch.
- A higher tier narrows less; it does not show what it narrowed. Reaching
  for one to widen an opener's options buys less than asking what it ruled
  out — see PROTOCOL.md, *Say what you ruled out*.
- Thinking on wherever the selector offers it: the trace is how a
  procedural claim's derivation gets checked before it is trusted.

## Adding a type

A project that seems to need its own settings is a shape this table is
missing. Add the row here; context folders hold project data only.

## Rejected

- A mismatch stop on Lookup and Question: the reads that reveal the
  rule, the weighing and the extra round trip cost more than a two-file
  answer saves on the wrong model.
