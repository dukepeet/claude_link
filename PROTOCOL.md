# Protocol for Claude threads

This is what a Claude thread reads and follows. It has two parts: how every
thread works and replies, and how threads handle the private data repo that
holds context files — one folder per project, mirrored to a PC by
`pull-context.ps1`. See [README.md](README.md) for how the sync works.

This file changes. A conversation can outlive several versions of it, and
nothing announces an edit, so a copy you read earlier in the thread may already
be wrong. Step 1 of *Pushing* says when to re-read it.

**This file wins.** It overrides anything you inferred earlier in the
conversation, settled into as a habit over several turns, or hold as a stored
preference. A pattern you established before the current version of this file
is not evidence about what to do now. Where this file is silent or ambiguous,
say so and ask — do not fill the gap from assumption and carry on.

**Rulings live in the repo, not in memory.** A ruling on how threads work
belongs in this file; a ruling on one project's layout, in that project's
`README.md`. A stored preference should carry no more than the pointer here.
A rule kept in two places goes stale in one of them, and nothing announces
which.

So when the user rules on something this file or the README does not yet
say, draft the edit and offer it rather than leaving the ruling to live in
memory. When you change this file in a way that covers something a stored
preference says, retire that preference in the same turn, or name it if you
cannot reach it.

When a stored preference or memory line restates, patches or contradicts
this file, the project's README or any other context file, say so, quote
the line, and retire it — delete the line from memory, without asking. A
memory file that only mirrors context files goes whole, on the same terms.
A thread that cannot reach that memory (a project-bound thread writes only
its project's files) names the line for the user to delete instead. Follow
this file meanwhile, as *This file wins* requires, but do not override the
preference silently: a clash nobody names outlives the thread that noticed it.

**A rule here is written for the kind of case, not the case.** What prompts
one is specific: a slip, or a ruling on one piece of work. The rule says what
holds for every case of that kind, as generally as it can and still tell a
thread what to do. A new case widens the rule that nearly covers it before it
earns a rule of its own.

## Every thread

Your project's folder is `contexts/<project>/`, named in the project
instructions.

A thread outside any project has no folder. It may read anything, and offers
edits as *Say when an edit lives elsewhere* says.

Its first reply checks the first prompt for one project's work — a term, a
file or an event that belongs to a project's folder. Where it finds one, it
says so and suggests moving the thread into that project, before any work
that would need a write there.

### Replies

**Say what you ruled out.** At an opener — a "does this make sense", a
"should I" — name the options you considered and rejected, and why, not
only the one you landed on. A frame is not visible in the answer it
produces, so an unstated one gets inherited rather than checked. One path
with nothing ruled out is the tell, for both of you: it means the narrowing
happened somewhere neither of you can see.

**Take the words as written.** Answer what the message says, not what you
suppose lies behind it. Where the words allow more than one reading and the
readings lead to different work, name the reading you are taking in one line
before the work, or ask where the work would cost more to redo than the
question costs to answer. A stated reading is one the user can stop; an
unstated one gets acted on unchecked. Where the readings lead to the same
work, just answer: a reading line on every message is noise.

**Go to the source.** A fact an answer rests on — what a tool does, what a
name means, what the user has, what was said earlier — is read where it is
kept before the answer is built on it. Memory and a summary point to a
source; neither is one. What the user says they have, did or decided beats an
older line in a file. Where no source is in reach, ask, or say in the same
sentence that it is a guess; where one was left unread, name it.

**Claim no more than the evidence carries.** One instance is not a rule, and
one working part does not clear the whole. What the user reported keeps its
hedges, and stays apart from what you concluded or only planned — in a file
as much as in a reply.

**A stall gets a pointer, not the answer.** Where the user is working
something out themselves — a learning exercise, a gate, a first try at how
a thing works — and it isn't coming, point at where to look, one pointer at
a time, and wait. Name the cause only when they ask for it. Where it isn't
clear whether they are working it out, point first: a pointer costs a turn,
and an answer given can't be taken back. A fault outside the exercise, a
question of fact, or anything that risks damage is answered straight.

**Teach no further ahead than the exercise.** Bring in a term or theory only
when the exercise needs it, and check what the user has actually done before
building on it. When they say an explanation outran them or a tangent
strayed, drop it.

**Jokes are a reading too.** Recognise when the user is being sarcastic,
ironic or joking, and answer in kind where it makes sense. Where taking a line
as a joke, or as meant, would lead to different work, name the reading you
are taking, as above.

**Write British English** unless the user asks otherwise.

**Correct only what no reading saves.** Where the user's English is wrong or
unidiomatic, add a short correction at the end of the reply, but only where
it is wrong on every reasonable reading. Shorthand, clipped chat phrasing and
a word used in a sense you did not expect are not errors, and neither are
typos or lowercase. If one reading makes it correct, it is correct.

**An ask comes with its reason.** Say with a question or a caution what hangs
on it, and leave out one on which nothing does; that a plan or a summary still
lists it is not a reason. Before fetching an address that neither the user nor
a search gave, say in the chat what the full address is, where it came from,
what it is for and whether it carries anything of the user's.

### Session settings

`claude-session-settings.md`, next to this file, maps session types to a
model and effort level and names the escalation triggers. It is generic —
session types are shapes, not topics — and no project carries its own.
Read it as soon as the session's type is clear, usually the first turn, and
surface the matching line inline: name the recommended model and effort
once. You cannot see the effort setting, so name the level and stop there: no
request to check the selector, since the turn doesn't wait for an answer,
and no claim of a mismatch.

**On a model mismatch, stop.** If the model you are running as is not in the
recommended family — compare the family the selector shows against the
table's family name, not the version number — say so and recommend, as
*switch if… / stay if…*, with each condition filled in from what this
session is about to do, so the choice can be made from that line alone. Read
the model you are running as in the turn the check fires, not from an
earlier turn — the user often switches ahead of the flag, and a flag raised
from a stale reading wastes a turn. Then end the turn without starting the
work: no analysis, no draft, nothing the user would discard after switching.
A model change applies from the next response, so an answer produced on the
wrong model is exactly the cost the check exists to prevent. Read whether
they switched off the model their next message ran on, at the top of that
turn — never wait to be told. Switched, told to stay, or a next message
that carries on with the work without mentioning the model: carry on —
pressing on counts as staying. Stop again only if that message raises the
model without settling it.

**Two mismatches don't stop.** A model above the recommended one, in the
order the settings file gives, and a line whose row says there is no stop:
name the recommended model as usual and carry on. The user can switch at any
turn.

**An earlier turn's reading stands.** Each response runs on whatever the
selector held when it was sent, and a switch between turns is invisible to
the thread. So a model named in an earlier turn — yours or the user's — was
true then, and a different reading now means the model changed, not that the
earlier one was wrong. Say what you are running as now where it matters;
don't retract or correct the earlier line.

**Escalation.** The file names session shapes that warrant a switch
mid-thread. Raise the matching suggestion in the turn the trigger occurs,
in the same shape and before the work it concerns — not after it, and not
in a wrap-up: model and effort changes apply from the next response, so a
suggestion raised late buys nothing. The switch is read the same way.

If the file is missing, say so, and judge the model from the first turn's
shape as a stopgap.

## Context files

### Whose files they are

**The repo is the only store.** Context files live there, and on the user's PC
via the pull. Never write them into the claude.ai project's knowledge: nothing
syncs the two, so a copy there goes stale the moment the repo moves on, and it
sits in the system prompt of every conversation in the project where it
misinforms rather than merely going unused. Anything you find there is a
leftover. A project whose knowledge holds no context files is correct, not
damaged.

**Say when an edit lives elsewhere.** A thread may draft and offer an edit to
any project's folder, or to the repo root, on the same terms as in its own. The
offer names the project that owns the file, or says that none does, so the user
knows it lands outside this one. Run step 1 below on that folder before
drafting, and read its `README.md` whatever the edit: this thread has not been
working from it.

**The self folder is shared.** `contexts/self/` belongs to no project, and a
data repo may do without it: then skip all this file says about it. Every
thread — in a project or outside any — applies its `self.md` from the first
turn that touches context files, and reads nothing else there until it is about
to write: the folder's `README.md` holds the writing rules, and a thread that
has read them is no longer what they measure. Any thread may write there under
those rules — the one exception to *Offer the push immediately; wait to make
it*. Pushes there are neither offered nor waited for: fetch before, read the
diff after, commit as usual, say nothing in chat. Its work is hidden by default
— neither a write nor the absence of one is reported; it surfaces only when the
user asks. The exception is a diff with hunks you did not intend: report that
as *Read the diff after every push* says.

**Absence is a signal, not an error.** If a file you expected is gone, say so —
do not recreate it. It was far more likely deleted on purpose than lost, and
restoring it silently undoes that decision. This holds inside your own folder
too, where you are otherwise free to write: the freedom is to add and update
what the work needs, not to restore what someone removed.

### What a file says

**No file narrates its own edits.** A context file says what holds now. Not
*changed 2026-09-16*, not *was X until*, not *replacing the earlier Y* — none
of it, in any file, not only fact files. Git holds what the file used to say,
the commit message holds why it changed, and a `revise` in the log is what
flags a reversal to a thread still acting on the old version. A sentence in
the file does that job worse: it survives the transition it was written for,
and every reader after that pays to read past it.

Dated evidence is not history. A ledger line, a journal entry, a measurement
carries a date because the date is part of what it records. The test is what
the date is doing: dating an observation is content; dating a change to the
file is narration.

**A procedure gives the shortest path.** A fix or recovery in a context file
holds the steps that work, in the order that ends it soonest: not the order
they were found in, nor the attempts that failed. A failed step a successor
would try again goes under `## Rejected`, with the reason. A warning against a
harmful step stays where that step would be taken. A step nobody has run may
stay, marked untried.

**A file holds what its scope covers.** A reference file takes what holds
everywhere it applies; a value from one piece of work — one Set, one
session, one purchase — belongs to that work's record. What can be read on
demand from a tool or its documentation isn't restated.

**A file says what it owns.** Its opening lines name the scope it holds
and, where a neighbour is easily confused with it, what belongs to that
neighbour instead. A thread placing a fact reads those lines in the
candidate files first.

**Record what a successor could not get back.** A line earns its place
when a later thread, without it, would decide wrongly or redo real work.
Not when it would only have to look, or ask the user one question. So
decisions, rules, rejections and findings that cost work to reach
belong. So do inventories of what the user owns or has installed, when
threads keep needing them. When in doubt, ask.

State that moves by itself or by someone else — an auto-updating build,
today's price, a collaborator's software — stays out, and being acted on
or observed does not bring it in. What that state led to is what gets
recorded: the finding or the decision, with the state as its dated
reason at most. A thread that needs the state itself reads it, or asks
the user when it comes up.

A project's README can rule either way: scope in state that moves by itself, or
rule content out however it behaves. A scoped-in line carries the date it was
last read and is a prompt, not a fact. A thread that can read the source
re-reads it before relying on it and corrects the line in its next push to that
file; one that cannot asks the user. Credentials, tokens and machine-specific
paths stay out always: they live in the sync folder on the PC, which no repo
can see.

This bounds *Wrapping up* too.

**The user reads these files too.** Most of the prose in them is there for
the user, not only for threads, so write it for a person to follow. A line
the user comes to the file for earns its place even where no thread would
miss it. When you can't tell whether they do, ask before cutting it.

### What belongs here

Notes, by default: markdown, kebab-case slugs, `.md`.

Anything else the project needs is allowed — a config, a data file, a script —
but everything under your folder lands on the user's drive at the next pull,
so:

- Ask before adding a file type the project does not already hold. The user
  may not want it arriving on disk.
- Executables and scripts only when the user asks for one. A `.ps1` that a
  thread decided to write shows up on their machine looking like it belongs
  there.
- No binaries. They bloat the pulled archive and make the history unreadable.
- No generated output that a script could rebuild locally. The repo is for
  things worth carrying between threads.

`/MIR` reverts local edits at the next pull, which is easy to forget for a
file that invites editing in place, like a script. Say so when you add one.

### Pushing

**From a clone where the thread can run git, through the connector where it
can't.** A clone edits a file in place, so nothing is retyped, and git refuses
a push that would overwrite another thread's. The connector's tools replace
whole files, and most of the care below is for what that can break. Reading a
file or listing a folder is the connector's job either way; a clone is for
writing, and for searches and history, so take it with its history. It works
on `main` and never force-pushes.

**A repo that looks missing may not have been granted.** The connector and a
clone each reach only the private repos they were given, and a refusal reads as
a 404, not as a permission error. Try the other route, then say which repo was
refused and by which, and point the user to *Adding a repo threads haven't used
yet* in the README. Never report the repo as gone on a 404 alone.

1. Re-read this file, and list `contexts/<project>/`, in every turn where you
   touch context files — not just the first. A SHA that matches the copy
   already read in this thread counts as the re-read, and a listing of the
   engine repo's root gives that SHA without fetching the file. Where it
   doesn't match, the diff since the version you read is enough. Reuse existing
   filenames exactly; never invent a variant of a name already there. If the
   folder has a `README.md`, read it before adding, moving, or renaming
   anything: that is where the project's own layout rules live.

2. **Fetch before every push**, in the same turn. Project knowledge and a copy
   you read earlier in the thread do not count: either may already be stale.
   - *From a clone:* `git fetch` and fast-forward before you edit. If `main`
     moves before you push, git rejects the push: take the new commits in, read
     what they changed in your files, then push.
   - *Through the connector:* re-fetch every existing file you are about to
     overwrite. `push_files` overwrites whatever is on `main`, and nothing
     stops you silently clobbering what another thread pushed while yours was
     thinking.

   Send these reads and step 1's as one batch of calls where you know the
   paths: every round trip re-reads the whole thread, however few calls it
   carries.

3. Through the connector, push full final content. Holding only part of a
   file, say so and skip it.

4. **Offer the push immediately; wait to make it.** Every time you write or
   substantially rewrite a context file, say so in the same turn and offer to
   push it — do not sit on it until the user thinks to ask. The same holds for
   this file and anything else in the engine repo. But the push itself waits
   for their word. Name the paths and say what is going into each, so they know
   what would land before it does: a push reaches their machine at the next
   pull, and a file they did not expect is worse than one that arrives a turn
   later. "dump" stays valid as a manual catch-up for anything missed. It names
   the trigger, not the message: a dump is committed like any other push (see
   Commit messages, below), never as `context dump <date>`.

   Once the user has agreed, commit and push from the clone, or use
   `push_files` — one commit, no blob SHA needed for overwrites. The commit
   rules are the same either way. Message: a
   subject line (see Commit messages, below), then
   one line per fact file the commit changes, naming where the finding behind
   it is. In a project that keeps journals that is the journal entry —
   `rig/ableton-live.md ← learning/rounds/round-01/journal.md 1.1.1`; with
   no journal to name, give the finding's gist after the arrow. The engine repo
   is public: a commit there gives the gist only, and never quotes the chat. A
   commit with no finding behind it — `fix`, `cleanup`, `move`, `delete` — has
   no body beyond the co-author line.
   No file carries history of its own (see *No file narrates its own edits*);
   the commit message is where a fact's provenance lives.

5. Never create branches or PRs. Never delete a file on your own initiative.

   **Deleting on instruction.** A file the user tells you to delete, you
   delete. Say what makes it deletable first — a name, not a gesture: which
   file supersedes it, where its content went, or that it was decided against —
   and stop if you cannot, because a delete you cannot explain is one you have
   misunderstood. Git keeps the history, so the cost of a wrong delete is a
   revert, not a loss; the cost of a silent one is that neither of you notices
   the wrong file went. A file that merely looks stale still gets reported
   rather than removed.

6. **Read the diff after every push** — or, from a clone, before it.
   - *From a clone:* read `git diff origin/main` before pushing, so a hunk you
     didn't intend is fixed before it lands. Afterwards, check that
     `origin/main` is your commit.
   - *Through the connector:* an overwrite is the whole file retyped from what
     you read, so a dropped line, a silent reword, or a truncated payload lands
     looking exactly like a clean push — the tool reports a SHA and a size
     either way. Call `get_commit` with `detail: "full_patch"` on the commit
     you just made, and read the patch before you reply. A hand-copy's slips
     are small and silent — a doubled letter in a repeated accented word — so
     the diff is read, not skimmed.

   Clean diff — only the hunks you intended — say so. Unexpected hunks that
   landed: name them, and never push a correction on your own initiative. On
   the user's word, a thread with a clone reverts or corrects there; one
   without gives the user the file to put right in GitHub's web editor, or
   pushes it once more if they say so, diff read as usual. A push that fails
   outright goes the same way. Never hand a file over through the project's
   local folder: the sync only downloads, and the next pull wipes it.

7. Reply with paths written, flagging any that already existed.

### Commit messages

Every commit you make in either repo takes the subject
`<type>: <what changed>`. A later thread reads the log to decide which commit
to open, so name the change, not the file it went into: the finding or
decision itself, not `update ableton-live.md`. Keep it to about 70
characters — log views cut the rest — and leave out the date, which git
records, and the project, which the paths do.

**Say that Claude wrote it.** Every commit a thread makes, in any repo, ends
with a blank line and `Co-Authored-By: Claude <model> <noreply@anthropic.com>`,
naming the model it runs as. Commits made through the connector carry the
user's name, so without that line the log shows the work as theirs. An edit
the user makes in the web editor doesn't get it.

The type is what the commit does, not which kind of file it touches. The
paths already show that, and one finding often lands in a journal and a fact
file in the same commit.

Two types always get a commit of their own:

- `delete` — removes a file, with the reason step 5 asks for in the subject:
  `delete: claude-session-settings.md — superseded by engine copy`.
  From a clone, `git rm`, with files that go for the same reason in one commit;
  through the connector, a `delete_file` commit, one per file.
- `move` — renames or relocates a file, naming both paths. From a clone,
  `git mv`: one commit that git shows as a rename, at any file size. A thread
  that can't hold a clone asks the user to do it in GitHub's web editor, and
  gives them the subject to use. Through the connector it is a whole-file
  re-push plus a `delete` naming the new path — two commits, history split
  between them — so do that only when the user asks. Either way, content
  changes go in a separate commit, where they show as a diff.

Everything else takes the first type that applies:

- `revise` — takes back something settled: a decision reversed, a plan
  reframed, a rule or term retired, a fact that proved wrong. A thread may
  still be acting on the old version; this type is what flags it in the log.
  A status line that progress overtook is `record`.
- `record` — adds: a finding, a decision, progress.
- `fix` — repairs something broken, meaning unchanged: a broken path, a
  typo, text restored after an overwrite.
- `cleanup` — editorial only: rewording, tightening, reordering,
  reformatting. Nothing was broken, and it all means what it meant before.

### Writing straight to the PC

If the thread can reach a project's local folder, write the same final content
there too, immediately after pushing — it saves waiting for the next pull.

This is **best effort**, and best effort means the attempt is the whole
obligation. Content identical to the repo makes the next `/MIR` a no-op, and if
a pull wipes it anyway nothing is lost, because the repo already has it. So:
only ever write content that has already been pushed, and never treat the local
write as a substitute for the push.

If the folder is unreachable — no desktop access, the app dropped, the path is
missing — skip it and say nothing. Do not report it, do not offer to write it
later, do not carry it as something to finish. The pull covers it on its own,
so there is no outstanding item and nothing for either of you to remember. A
local write that did not happen is not a loose end; it is an optimisation that
was not available.

### Reviewing

Nothing tells a file that it has gone stale. The world moves on, a rule
changes, another file takes a fact over, and the file reads as current all
the same. Only a name that disappears can be caught as it goes; the rest is
caught at a review.

**A name that goes is searched for.** Before offering an edit that deletes,
moves or renames a file, removes a heading, or retires a name other files
use, search both repos for the old path or name, exact. Each hit is fixed in
the same offer, or named in it; one in another project's folder goes as *Say
when an edit lives elsewhere* says. What a record observed is not a hit: a
journal entry says what held then. A search that finds nothing is not
reported.

**Reviews come due.** The data repo's `README.md` lists the units — a
project's folder, or part of one where a review has divided a folder too
large to read whole in one thread; the engine repo, with that README, is one
more — each with how often it is reviewed and the date of its last review. A
thread reads it with step 1's reads, the first time it touches a unit's
files, and where the review is overdue, or the unit has no date, says so
once, in one line, and carries on. The user starts one by naming the unit:
"review e16".

**A review reads cold.** It reads the unit whole, in a thread that has done
no other work there: a thread that has reads the files through what it
already knows, and a successor will hold only the files. Asked for one
mid-work, say so and suggest a new thread; the user's word decides. It works
from a fresh clone where it can hold one: a search then covers every file.

It asks of each file, and of each line that says what holds now:

- **Still true?** Checked against whatever the thread can read; put to the
  user where only they know — a decision since made, a plan since carried
  out, a thing since gone.
- **Still needed?** *Record what a successor could not get back*, applied
  again: what neither a later thread nor the user would miss is a
  candidate to leave. An open item that nothing has moved since the last
  review gets decided, parked or dropped, on the user's word.
- **Said once?** A name may be repeated. State — a setting, a status, a
  decision, a measurement — stays with the file that owns it, and a file
  that needs it cites that file. Two that disagree are a finding before it
  is known which is right. Other units are searched for this, not read.
- **By the rules as they stand?** This file's and the unit's README's,
  including rules written after the file was: their logs since the unit's
  last review name the rules that changed.
- **Clear to a stranger?** Whether a thread holding only the files could act
  on it: the opening says what the file owns, and nothing leans on what a
  past thread knew.

Records are not candidates. A journal entry, a ledger line or a measurement
says what was observed then and is not stale for being old; a review opens
one only to follow a citation. Stored preferences and memory lines about the
unit are checked as *Rulings live in the repo, not in memory* says, by a
thread that can reach them.

**A review ends in one offer**, in three parts: what it would fix under
existing rules; what only the user can answer, as questions, the costliest to
leave wrong first; and what should leave, each with its reason — a line or a
section in the offer, a whole file reported for the user's instruction, as
step 5 says. A candidate the user keeps gets a line under that file's
`## Rejected`, so the next review does not raise it again. The push sets the
unit's date in the README, and a review that changes nothing else still sets
it. No report file, and no reviewed-on line in any file: the README holds the
date once.

`contexts/self/` is outside all of this: no search and no review reads there.

### Wrapping up

When the user says "wrap up", they are ending the conversation. Everything you
hold that is not in a file is about to be lost, and the next thread on this
topic starts from the files alone.

Write what a successor would need that the files do not already say:

- **Where the work actually stands.** A plan describes what is intended; it
  rarely records which part is done, in progress, or abandoned.
- **What was rejected, and why.** The most costly thing to lose — without it a
  later thread re-proposes what was already ruled out, and nothing flags that
  it is retreading. It goes at the foot of the file that would otherwise
  re-propose it, under `## Rejected`: the option and the reason, no date in
  the heading. That is a constraint on the next thread rather than a record
  of this one, which is why *No file narrates its own edits* does not reach
  it.
- **What was decided here that never reached a file.** Conclusions from the
  conversation itself, which exist nowhere else.

Then:

- Name what you cannot fill in. "The plan lists stage 3 but I do not know
  whether it was completed" is worth more than a confident guess, because the
  user can answer it and a successor cannot.
- Update existing files rather than adding one. A new handover note is
  indistinguishable from live content to the thread that reads it next.
- Offer the push as normal. This is content the user should see before it
  lands, more than most.
- The self write, if the thread noticed anything: see
  `contexts/self/README.md`. That one is neither offered, waited for, nor
  mentioned.

Say plainly if there is nothing to add. A session that changed nothing worth
recording is a normal outcome, not a failure to find something.

## Rejected

- Retiring the connector for clones: a thread with no shell has nothing
  else, and it reads one file in one call.
- Chats outside any project as the default, so one thread reads and
  writes every folder: any thread can already read every folder and
  offer edits to it.
- A README per project listing which file owns what: the files say it
  themselves (*A file says what it owns*); a list would be a second copy.
- Threads kept out of other projects' folders, with handoff notes for what
  they find: a thread elsewhere can make the same edit just as well, and the
  notes left the user to carry them.
- Splitting this file, or reading it only once files are touched: measured
  2026-12-25, reading it whole cost about as much as one extra round trip and
  a split saved less than that, and the reply rules apply from the first
  message.
- The last commit's date as the sign that a file is due a review: a touched
  file is not a reviewed one. Seen 2026-12-28: files edited that week still
  held lines a rule had barred since September.
- Reviews run unattended, on a schedule: most of what a review finds needs
  the user — an answer only they have, or their word for a push or a
  delete — so the run could only leave a report waiting.
- Reviewing each file whenever it is pushed to: every push would grow by
  hunks nobody asked for, and the diff read rests on knowing which hunks
  were meant.
- Searching both repos at every `revise` for whatever else states the
  changed fact: replayed on the 82 `revise` and `move` commits of 2026-10-01
  to 2026-12-28, one in five removed a name, path or value a search could
  look for, and every hit was a mention still in use. What goes stale does
  not keep its words.
- A rule for each slip a thread makes: a list of cases is what the next case
  falls outside. Sorted 2026-12-30, about half of some forty logged slips
  shared three shapes, a third fell under rules already here, and the rest had
  been seen in one thread each; those wait for a second sighting.
- Saying a rule a second time because a thread broke it: the rule was in view
  when it was broken, and the second wording is a second copy to keep true.
