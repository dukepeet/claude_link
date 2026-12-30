# claude_link

One-way context sync for Claude projects. A thread pushes markdown notes to a
private GitHub repo; a scheduled PowerShell pull mirrors them onto your PC, so
the next thread — browser, desktop, wherever — starts with the context the last
one left.

    Claude thread  ->  private data repo  ->  your PC

The repo is authoritative: files not in it get wiped locally.

**If you are a Claude thread sent here, read [PROTOCOL.md](PROTOCOL.md).** The
rest of this file is setup, for a person.

| Where | Holds | Visibility |
|---|---|---|
| this repo | `pull-context.ps1`, the protocol threads follow, and the session settings it points to | public |
| your data repo | `contexts/<project>/`, and a README with the review table | private |
| sync folder on your PC | the script, `pat.txt`, `sync-config.psd1`, the log | never leaves the machine |

The split is the point: public code that says nothing about you, private data,
and the token plus machine-specific paths staying on the machine that needs
them. No repo holds a token.

The two directions authenticate differently. Threads push through a GitHub
connector in Claude, authorized as your GitHub account, or with git from a
clone where the session has a shell (setup, step 6). The PC pulls with a
fine-grained token that only needs read. Nothing needs a read-write token.

## Self-update

By default the script re-fetches itself from this repo on every pull and
overwrites itself when the copy here differs. That means a change pushed here
is the whole deployment — and also that code you do not control changes on your
machine without you doing anything. Decide which you want:

- **Leave it alone** to track this repo.
- **`engineUrl = ''`** in `sync-config.psd1` pins the script you have. Nothing
  self-updates; you re-fetch by hand when you choose.
- **`engineUrl = '<your raw URL>'`** tracks your own copy instead, if you have
  changed the engine and still want it deployed automatically.

The setting lives in the config rather than in the script because the script
overwrites itself — a value edited into the script would be undone on the next
pull.

## Setup

**1. Create a private data repo**, initialized with a README so it has a
default branch. It holds a `contexts/<project>/` folder per project, and that
README carries the table the protocol's reviews run on, a row per folder:

    | Unit | Holds | Every | Last review |
    |---|---|---|---|
    | `contexts/myproject/` | what the folder covers | 12 weeks | never |

`contexts/self/` is optional: a folder of notes threads keep for themselves,
shared by every project. Leave it out and threads skip it.

**2. Create a fine-grained PAT** scoped to that repo, Repository permissions →
**Contents: read**. Read is enough: the PC only pulls.

**3. Bootstrap the PC.** One line at a time in PowerShell, run as
administrator: creating a log-on task can be refused otherwise. Replace
`C:\claude-sync` with wherever you want the sync folder.

    New-Item -ItemType Directory -Force C:\claude-sync | Out-Null; "PASTE_PAT" | Set-Content C:\claude-sync\pat.txt

    Invoke-WebRequest "https://raw.githubusercontent.com/dukepeet/claude_link/main/pull-context.ps1" -OutFile C:\claude-sync\pull-context.ps1

    Invoke-WebRequest "https://raw.githubusercontent.com/dukepeet/claude_link/main/sync-config.example.psd1" -OutFile C:\claude-sync\sync-config.psd1

    schtasks /create /tn "Claude context pull" /tr "powershell -NoProfile -ExecutionPolicy Bypass -w hidden -f C:\claude-sync\pull-context.ps1" /sc onlogon /f

    $d = [Environment]::GetFolderPath("Desktop"); $s = (New-Object -ComObject WScript.Shell).CreateShortcut("$d\Pull context.lnk"); $s.TargetPath = "powershell.exe"; $s.Arguments = "-NoProfile -ExecutionPolicy Bypass -f C:\claude-sync\pull-context.ps1 -wait"; $s.Save()

**4. Edit `sync-config.psd1`.** Set `repo` to your data repo, and add a `map`
entry per project: the folder name under `contexts/`, and where it lands
locally. Set `engineUrl` here too if you want anything other than the default.

**5. Run it** from the desktop shortcut. A healthy run prints each project and
`OK`.

**6. Connect Claude to GitHub.** Threads reach the data repo through a custom
connector pointed at GitHub's remote MCP server. It signs in through a GitHub
App you create: the address below needs one of your own, so leaving the OAuth
fields blank fails.

On GitHub, Settings → Developer settings → **GitHub Apps** → New GitHub App.
Not OAuth Apps; they sit next to each other, and one of those reaches every
repo your account can. Name and homepage URL can be anything. Leave the rest
as it is, except:

- **Redirect URI** (GitHub's docs call it the callback URL), exactly:

      https://claude.ai/api/mcp/auth_callback

- **Webhook → Active**: off.
- **Repository permissions → Contents**: read and write.

Create it, copy the Client ID, and generate a client secret and copy that too —
it is shown once. Then **Install App**, on your own account, with **Only select
repositories**: the data repo, and any other repo you want threads to work in
from a chat.

In Claude, Customize → Connectors → Add custom connector. URL:

    https://api.githubcopilot.com/mcp/x/repos

The `/x/repos` path selects the repository toolset. Put the Client ID and
secret in as the connector's own OAuth client (under Advanced settings, where
the dialog has them), save, then Connect and authorize. Connectors can only be
added from a browser, not the mobile app. Claude takes one connector per URL
and can't change its sign-in details later: to replace one, remove it first.

Test it before going further: in a chat, enable the connector from the `+`
menu and ask it to write a file to your data repo. A token that cannot see the
repo returns 404 rather than a permission error, so a wrong scope looks like a
wrong repo name.

**Pushing from a clone** is optional and needs no part of the above: a session
with a shell clones and pushes through Claude's own GitHub connection, which
you set up in Claude's settings. The protocol prefers it for writing; the
connector stays the one route a chat without a shell has.

**What the connector can reach**, beyond reading what is public anyway, is the
repos the app is installed on, and in them only files and history: it was given
no permission to delete a repo or change its settings. Blocking individual
tools under Customize → Connectors narrows it further.

**7. Point Claude at the protocol.** Once, in your account-wide instructions:

    Before any work, read PROTOCOL.md in dukepeet/claude_link. It overrides
    anything in memory or earlier in the chat. If the GitHub tools are
    missing, say so and stop.

Then name each project's folder in that project's instructions:

    Context project: myproject (contexts/myproject/ in you/your-context-data).

The pointer is account-wide so that it reaches every thread, in a project or
not, and lives in one place. A project's instructions say only which folder is
its own. When to re-read the protocol is the protocol's to say.

Do not keep copies of the context files in the project's knowledge. A thread
reads the repo, so a second copy serves only a surface where the connector is
unavailable — and it has to be maintained by hand, drifts silently when someone
forgets, and sits in the system prompt of every conversation in the project,
where a stale copy misinforms rather than merely going unused. If you do work
somewhere connector-less often enough to want a copy, add the data repo through
the project knowledge section and scope it to that project's folder, so the
copy is generated and refreshed with one button rather than typed.

## How the sync works

The script reads `sync-config.psd1` and `pat.txt` from its own folder,
downloads the data repo's zipball, and robocopies each mapped project into
place. The config is `.psd1` rather than `.ps1` on purpose: it parses as data,
so it can never execute anything. The script then self-updates, unless
`engineUrl` is empty.

`/MIR` is `/E` plus `/PURGE` — it deletes anything in a destination that the
matching project folder does not hold. The script always excludes its own four
files, which is what stops a destination pointed at the sync folder from
deleting `pat.txt` on the first run and locking you out of every run after it.
Any other file that must survive goes in the config's `keep`. That covers
files only: a folder the repo does not hold is purged whatever `keep` says.

### When a pull breaks

A scheduled run is hidden, so failures announce themselves: a message box, and
`pull-problems.log` beside the script. The log records problems only — a clean
pull never touches it, so its timestamp answers "when did this last go wrong",
and no file at all means it never has. Trimmed to the last 200 entries. Mostly
this exists to name the day your PAT expires.

Run it from the desktop shortcut instead and you get the console, which reports
each project as it syncs.

### When a thread cannot reach the repo

The tell is on your side: a thread that answers a question about project
context without a visible tool call has not read anything, whatever it says
about itself.

### Notes

Sync is one-way. Do not edit mirrored files locally; `/MIR` reverts them at the
next pull without warning. The single exception is a thread writing content it
has just pushed.

On-logon is a deliberate choice, not a limitation. Threads with desktop access
write to the drive themselves; threads without it are the only ones that need
the pull, and next logon is soon enough. Use `/sc daily` or anything else
`schtasks` accepts if that suits you better.

### Adding a repo threads haven't used yet

A new repo is in neither list below until you add it, and a thread that tries
it gets a 404, as if it did not exist. On GitHub, Settings → Applications →
Installed GitHub Apps, then **Configure**, and pick it under Repository access:

- on **the app from step 6**, for the connector;
- on **Claude**, for threads that push from a clone.

An app set to *All repositories* has it already.

### Adding a project

1. Create `contexts/<project>/` in the data repo, and give it a row in that
   repo's README table.
2. Add a `map` entry in `sync-config.psd1` on the PC.
3. Point the project's instructions at `contexts/<project>/`.
