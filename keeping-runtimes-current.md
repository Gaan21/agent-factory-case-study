# Keeping the agent runtimes current

The agents run inside two third-party programs, called **runtimes**: one for Anthropic's models and
one for the rest. Both publish new versions almost every day.

## The problem

The factory had been built carefully, and the care had turned into friction:

- one runtime's installer only accepted the exact version written in a file, with its checksums,
  prepared by hand for each release;
- two plugins the factory loads into that runtime refused to start on any version but the one they
  were tested with;
- dozens of one-off scripts, with versions, checksums and dates baked in, were still lying around.

Updating was a project. And a version requirement does not tell you whether the new version works.
It only stops you from finding out.

## The rule

1. **No tool requires a specific version** of anything, or hard-codes a checksum of something an
   update changes.
2. **Check the effect, not the version.**
3. **Delete what is no longer used.** A one-off script goes as soon as its result is recorded.

## How an update works

A person runs one command per runtime, in four steps:

```mermaid
flowchart LR
    A[Check: nothing running,<br/>installed vs latest] --> B[Apply: install the latest,<br/>keep the previous one]
    B --> C{Probe with a real model}
    C -->|Pass| D[Verified]
    C -->|Fail| E[Look at why]
    E -->|Real problem| F[Roll back one step]
```

- **The publisher vouches for the package**: the package repository's signature for one runtime,
  and the integrity hash npm publishes for the other. Nobody copies a checksum by hand.
- **What must not change is compared before and after**, not against a value written in the script:
  the security policy, the role scripts, the terminal and the plugins.
- **The probe checks what the agents depend on**, for a few cents:
  - the implementer has the factory's [terminal](agent-terminal.md) from its first request, and uses it;
  - it can write to its workspace;
  - in a fresh box, without the credential, it resumes the same conversation, as it does in each
    round of the checks;
  - the reviewer runs in its own session;
  - the output contains nothing shaped like a credential.

**Why removing the plugins' version check is safe.** The plugin that waits for the terminal leaves
marks in the log, and the factory already rejects any run without them. If a new runtime version
breaks it, the failure shows; it is never silent. The other plugin only measures: if it breaks, that
measurement becomes "unknown" and the work goes on.

Nothing updates itself. Automating it would be a separate decision, once the manual flow has proven
reliable.

## What happened the first time

- **The first runtime moved up several patch versions**; the probe passed first time.
- **The second jumped a minor version, and the probe failed**: a possible credential in all three
  calls. It was a false alarm. The new version's built-in instructions to agents say *"Do not infer
  authorization…"*, and the plugin that records what agents receive logged that text. The pattern
  matched the bare word. It now matches only credential shapes, and a test pins what must and must
  not match, that sentence included. The re-run passed.
- **A local test of the new installer caught another bug before it reached the machine**: the server
  that announces the latest version rejected the scripting language's HTTP client and accepted `curl`.

A version requirement would have blocked the second update without saying whether it worked. The
effect check let it through, raised an alarm worth reading, and then verified it.

## The same rule inside a check: the secret scanner

One of the factory's checks scans the agent's output for secrets with an external scanner. It was
pinned to an exact version and binary checksum, for a good reason: a changed scanner that says
"clean" is the worst possible outcome. The price was different, though. The first security update
of the operating system would have left the check in error, and no result could be accepted until
someone copied the new checksum by hand.

Now the check verifies the effect. Before scanning the agent's output, the scanner must find a fake
token shaped like a real credential, **generated at random on every call**. If it misses it, the
check errors and does not trust the scanner. Version and checksum are still recorded, only to know
what did the scan.

What was measured while changing it:

- **The newer scanner no longer flagged the fixed token the old test used**: an ordered sequence
  that looks like a documentation example. A fixed bait would have given false confidence right
  when updating. The random one was caught in 200 of 200 calls.
- **The older, installed version catches it too**: clean passes, a secret fails, and a scanner that
  sees nothing is an error. Installed with the full test battery, including the real scan inside the
  sandbox without network.

The limit is that of any bait: it shows the scanner detects one known shape, not all of them.

## Updating an app toolchain without giving its checks internet access

An app's software development kit and its code checker (linter) have to work together. The
factory downloads their dependencies in an isolated workspace that sees only dependency
declarations, not the app's source or credentials. It then verifies the full app in a separate
workspace with no network and read-only dependencies. Only a passing combination is activated,
and the previous combination remains available for rollback.

The first update verified the app offline, restored the previous setup, then activated the new
one again using the same prepared dependencies. A separate check accepted the app's existing
background-operation permissions and rejected an added permission.

One cost became obvious: the app checks took about five and a half minutes each time, once before
activation and again just after. Avoiding that duplicate run when nothing relevant has changed
is the next improvement, not a saving already delivered.

## Measuring every connected project before switching

The web toolchain is a JavaScript runtime and its package manager, and both publish often. Showing
that a new version starts says little: what matters is whether the projects still work with it.

Before activating a new version, the update command now runs the checks of **every connected web
project**, along the same path as a task and with no network. No project is named in the code:
connecting one is enough for it to be measured.

```mermaid
flowchart LR
    N[New version] --> P{Project checks<br/>with the new one}
    P -->|Pass| A[Activate]
    P -->|Fail| O{The same checks<br/>with the current one}
    O -->|They passed| S[Do not activate:<br/>say what broke]
    O -->|They failed too| W[Warn and go on]
```

- **A project that was already broken does not hold back the others.** Only what the new version
  breaks stops the update.
- **A project may name another version of the package manager.** The factory uses its own, with the
  libraries the project pins, and says so, also in the pull request. Requiring the same version had
  meant editing every project for every release, and nobody can tell a deliberate pin from one that
  was simply left there.

The first real update moved the package manager while two projects still named the previous version,
without touching either. Then a temporary copy of one project was broken on purpose. A failure that
only appeared with the new version counted as a break, and one that appeared with both was a warning.

**A comparison is only worth something if the measurement worked.** In the first version of the code,
if the box that runs the checks did not open, every check came out as failed with both versions. That
read as "it was already failing", and the new version would have been activated without measuring
anything. A second agent found it during review, with a fake box that only failed. The command now
opens that same box first and stops if it does not answer.

## Limits

- The probe is not a full task. It checks the pieces the agents depend on, not the quality of their
  work.
- Rolling back changes the program, not its data. If the new version migrated its data, the old one
  might not read it.
- Only one step back is kept.
- The project checks are the ones each project declares. They do not use the website as a person would.
- The credential pattern is a safety net, not a guarantee: it looks for known shapes.
