# Dependencies without network for the agents

**Status: verified on the factory's machine** for one mobile app: installed by
hand, wired into the agents' command boxes and checked by a verifier with no
model. Also exercised end to end on one fictional coding task with an implementer
and a reviewer; assisted recovery was needed. This is not unattended operation or
human acceptance of the resulting product.

## What is the problem?

The agents' [terminal](agent-terminal.md) has no network and no credentials.
That is what makes it safe to let an agent run commands. But a mobile app's
tests, linter and build need its dependencies: hundreds of third-party packages,
a custom linting plugin and, for the tests, a native database library. Without
network, nothing can download them.

Installing them means running other people's code with Internet access, so the
installation itself has to be contained too.

## How does it work?

Installing is split from working, and each step gets the least it needs.

| Step | Network | What it sees |
|---|---|---|
| **Install box**, run by the factory, never by the agent | Internet, no credentials | Only the dependency lists of the starting version, plus a sample project made up for the purpose. **Not the product's code.** |
| **Sealing** | None | The result becomes owned by an administrator account and read-only. A fingerprint of every file goes into a manifest. |
| **Command boxes** of the implementer and the reviewer | None | The task's code and the sealed dependencies, read-only. |

```mermaid
flowchart LR
    L[Dependency lists of the starting version] --> F{Fingerprint}
    V[Exact plugin and toolchain versions] --> F
    F -->|already there and intact| R[Reuse]
    F -->|new| I[Install box: Internet, no credentials, no product code]
    I --> S[(Sealed, read-only)]
    R --> C[Command boxes: no network]
    S --> C
```

### Install once per fingerprint

For a long time preparing was a person's command. It now also happens on its own after a merge:
see [After a merge, on their own](#after-a-merge-on-their-own).

The first design reinstalled for every task and deleted afterwards, so that one
task could not leave anything behind for the next. Building it showed a simpler
way to get the same guarantee:

- The installation lives in a folder **named after the fingerprint** of what
  determines it: the lock file and dependency settings of the starting version,
  the exact version of the linting plugin, and the toolchain version.
- If the next task computes the same fingerprint, it **reuses** the folder. If
  anything changed, a new one has to be prepared first.
- No agent can write to it. Before reusing it, the factory compares every file
  with the manifest.

What this means day to day:

| What changes in the product | What the factory does |
|---|---|
| Code, tests, texts, with the same dependencies | Reuses the installation; nothing to download |
| A dependency is added or upgraded | New fingerprint, prepared on its own once the change is merged; a task asked for meanwhile waits |
| The linting plugin gets a new version | Prepared and measured against every connected app on its own; switched on only if it breaks nothing that worked |
| The toolchain gets a new version | A person runs the [update command](keeping-runtimes-current.md), which prepares and checks them together |
| A deliverable that changes dependencies | Rejected: the person chooses third-party code, outside the factory |

Reinstalling the same lock file for every task would not protect against a
malicious package either: that file already pins it, so it would come back each
time.

## What measuring taught before building

These came from a local rehearsal with the network blocked, and were later
confirmed on the factory's machine:

- **"Downloaded beforehand" is not "works offline".** The analyzer starts its
  linting plugin by resolving the plugin's dependencies again, on the Internet,
  even when they are already downloaded. Offline, the plugin did not load. The
  fix uses a standard feature of the package manager: a file that points those
  dependencies at the local copy. It goes into the analyzer's own helper package,
  **never into the product**.
- **A green result can be false.** One of the analysis commands reported success
  on code with a violation planted on purpose, because the plugin had not loaded.
  So every check plants a known violation and requires **that specific
  finding**, not just an exit code.
- **Blocking DNS is not blocking the network.** The first isolation profile
  blocked names but still let traffic out by IP address. The check is now
  two-sided: the same address with network and without it.
- **Tests downloaded things too.** A database library fetches its native binary
  the first time it is used. The factory downloads it in the networked step,
  checks it against the fingerprint the package itself publishes, and places it
  where the library looks, without faking the library's own installer.

## What the factory's machine taught

It took four rounds on the factory's machine. In the end, with no network and on
the latest version of the app's main branch:

| Check | Result |
|---|---|
| Planted lint violation | Found, with the exact finding |
| Analysis of the real code | Clean |
| Tests | 637 passed |
| Web build | Finished |
| Sealed installation after the checks | Unchanged, file by file |
| Product files changed by the checks | None |

The sealed installation takes about 490 MB.

- **The toolchain writes into itself.** The first time it runs, the app's build
  tool prepares its own parts inside its install folder. Read-only, it failed.
  Each box now gets its own copy of the toolchain (about 2.5 GB, three seconds),
  thrown away afterwards.
- **"Offline mode" was not fully offline.** Before installing the app's
  dependencies, the tool prepares its own without the offline option, and asks
  the Internet for security advisories. What it writes in that step (8 small
  files) is now stored with the sealed installation and added to every offline
  copy.
- **Test the install the way it will be used.** The installer's own offline
  check missed that failure because it reused the toolchain already prepared
  with network. It now starts from a fresh copy, like the agents' boxes.
- **Evidence takes space too.** Keeping each round's full working folder,
  toolchain copies included, cost several gigabytes per round. The factory now
  keeps the logs and drops the copies.

## The verifier: checks that run code, with no model

Tests are the agent's own code, so checking them means running that code. A
separate role does it, the **verifier**. It has no model: a fixed program starts
each step in a fresh box with no network, like the agents' commands, and keeps
the result where no box can reach it. It needs no new permissions.

| Check | How |
|---|---|
| Dependencies | The deliverable cannot change them; checked without running anything |
| Linter exceptions | No new exception to the architecture rules; also without running anything |
| Analysis | A planted violation must show up, and **no warning of any level may remain**, except exact exceptions approved for that project |
| Formatting | **The whole package** is formatted |
| Translations, tests, build | Generating translations changes nothing, tests pass, the web build finishes |
| The project's own checks | "Check boxes" from a catalogue in the factory's configuration, switched on per project; **none by default**. Each must finish cleanly without changing any file |

At first, only *new* warnings failed and formatting only had to be *no worse than
before*. That let old problems stay forever. Now the whole package must be clean,
and the agent also fixes what was already failing. The starting version is still
measured, only so the pull request can say what came from before.

Measured on the factory's machine with that first rule: a deliverable identical to the starting
version passed everything in about four minutes; one with a new warning, an
unformatted file and a broken test failed exactly those three. After the agent's
commands, removing what the toolchain generates left the same files as the
starting version.

A project's own check earned its place at once: with one translation missing a
key, generating translations and all 637 tests still passed. Only the project's
translation-file check caught it. No single translation check covers what the
others do.

Two more lessons:

- **"Offline" has to be asked for every time.** After installing offline, a
  plain test command tries to resolve packages on the Internet again. The agent
  has to be told to skip that on every command.
- **A deliberately malicious deliverable could fake its own test result** from
  inside, as in any CI. That code stays in the change the reviewer and the
  person read.

## An end-to-end rehearsal is not a guideline comparison

The implementer built a fictional pending-submissions inbox. The verifier ran
analysis, formatting, translation generation, tests and a web build; the reviewer
accepted the candidate with two missing regression tests noted. Delivery was a
local patch for human review, not a change applied to the app.

The handoff needed repairs: one check tried to inspect another account's private
folder, then treated a large generated build file as product content. Inspection
now uses a temporary copy with the same generated-file cleanup as ordinary
collection. A completed execution was collected and processed without asking the
model to do the work again. This verifies an **assisted, recoverable path**, not a
failure-free unattended one.

The examined evidence showed no explicit reads of guideline details and no
verified capture of the index those real calls received. An earlier client probe
does not fill that gap retrospectively. That does not prove the index was absent
or that guidelines had no effect. It means this rehearsal cannot establish their
value: a comparison still needs matched starting points and separate evidence of
index delivery, detail reads and results.

## What is still open

- Human acceptance of the demonstration and further tasks; one assisted rehearsal
  is not evidence of general reliability or of a guideline benefit.

## After a merge, on their own

**The merge is the approval.** Each project gets daily proposals of new library versions, with
its own checks. Patch and minor ones that pass fixed rules [merge on their own](dependency-updates.md);
a person merges the rest. After that, nobody should have to type a command.

A program on the factory's machine looks at the main branch of every connected project. If its
libraries are not prepared, it prepares them, one project at a time, and says nothing unless
something fails. It runs with privileges and on its own, so it is kept narrow: only connected
projects, only the tip of the main branch, a closed list of technologies, no arguments from anyone,
and the same lock as the maintenance commands.

- **Two apps of the same technology** keep their own installations; the toolchain and the linting
  plugin are shared.
- **When the linting plugin moves on**, every connected app is prepared and measured with it before
  switching. If it breaks something that worked, it is not switched on and a notice goes out; if
  something was already failing, that is reported and does not hold the others back.
- **A task asked for right after a merge waits** for its libraries instead of failing, and says why
  if they cannot be prepared.
- **An open version proposal does not stop a task**; any other open pull request still does.
- **Notices carry no project names**: the notification service belongs to a third party, and a
  private project's name says who the client is. The details are on the machine.

Measured on the factory's machine, with passes started by hand (the automatic work stays off until
the first real task): one pass prepared two web projects merged the day before, in about a minute;
after an app's dependency update was merged, the next pass prepared it on its own. A task actually
waiting, and a new linting plugin arriving in a pass, have only been tested off the machine so far.

## Removing what nobody uses, on its own

Each prepared change costs close to 1 GiB, and proposals come daily. The first removal command was a
person's, and it only ran with the automatic work switched off: with that on, it would never run. It
also deleted nothing at all if it could not read a single project. With several clients, one broken
project would fill the disk for everybody.

Now each pass removes what is left over, with the same protections. It keeps:

- the installation of each project's main branch;
- the ones an unfinished task uses or will use, even if not prepared yet;
- the ones needed to go back to the previous tools, and, for apps, the last one measured;
- anything prepared in the last three days;
- anything it cannot identify;
- **everything of a project it has doubts about**, and only of that project. A doubt sends one notice
  while it lasts.

Deleting is careful about timing. It first plans without stopping anything. Only if there is
something to delete does it pause the start of new tasks, check that nothing is running, read again
what the tasks use, plan again, and check again before each deletion. Then it leaves task start as it
was. An installation is renamed before it is deleted, so an interruption never leaves a half-deleted
one that looks valid.

A second agent reviewed it before installing and found no case where it deleted something in use. It
did find a transient fetch failure sending two notices instead of one, and leftovers of an
interrupted deletion that could stay for weeks; both were fixed first.

On the factory's machine, one pass started by hand removed 4 of 11 installations and freed 3 GB
(from 8.6 to 5.6 GB). It kept the four that were protected without being current: two needed to go
back to the previous web toolchain, one to go back on the apps' toolchain, and one prepared the day
before.
Afterwards, asking what would be removed answered: nothing.
