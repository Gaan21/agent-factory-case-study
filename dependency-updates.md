# Dependency updates that merge themselves

## The problem

A dependency bot opens pull requests every day to raise library and CI action versions. Almost all
are patch or minor versions with green checks, and still each one waited for a person to approve and
merge it. Across several projects, that was daily work with no real decision behind it.

Merging them blindly is not the answer either. A group titled "patch and minor updates" can hide a
major version, and a version published an hour ago can be compromised.

## How it works

Once a day, a program with fixed rules and **no AI** looks at the bot's pull requests and merges at
most one per project. Every rule must hold:

| Rule | Why |
|---|---|
| **The bot really pushed every change.** GitHub's activity record says who pushed to the branch; the commit author does not count | A commit author can be forged; a push record cannot |
| **Only version files of that ecosystem change, and only their versions** | A dependency update has no reason to touch code |
| **Patch or minor, package by package**, read from the full lock file, not from the group title. In `0.x`, a minor version of a direct dependency counts as major. Packages must come from the official registry | A group's title can hide a major version |
| **Every check green, on an up-to-date branch** | The project's own checks decide, not the program |
| **No conflicts, no stop from the person** (a label or a change request), **and no open malware or critical alert** in the project | The person can always stop it; an incident stops all merges there |
| **One day of waiting** | The bot already waits a day after a release; security updates do not, so the program waits a day after the bot's last push |

```mermaid
flowchart LR
    B[Dependency bot opens a pull request] --> P{Daily pass: every rule holds?}
    P -->|Yes| M[Approve with the rule, merge, label]
    P -->|No| W[Leave one comment with the reason and wait]
    W -->|Something changes| P
    W --> H[The person decides]
```

- **A separate GitHub App, only for this.** It is not the factory's App, and its key never reaches
  the agents' machine: it is kept by GitHub and only released to a workflow on the main branch of the
  control repository.
- **GitHub is the barrier, not the program.** The App can only update a main branch by merging a pull
  request, never by pushing. GitHub still requires the mandatory checks, and that whoever pushed the
  last commit is not the one who approves.
- **Every merge leaves a trace:** the approval carries the rule and the packages, and a label marks it.

## What was verified

- The first passes merged a pull request in a test project, then three more in three other projects,
  with the main branch checks green afterwards and their test environments deployed. Production was
  not touched.
- A mobile build-tool update waited with its comment because the checks did not build for Android
  yet. Once they did, it merged in the next pass.
- A CI action update merged with the permission to change workflows, which only the token of those
  merges carries. It was provoked on purpose: an action was lowered so the bot would propose the next
  version.
- **The scheduled pass merged on its own:** the first one that found eligible pull requests merged
  two, in two projects, with the checks after the merge green.
- 60 tests of the program; 64 rules broken on purpose, all caught. Two independent code reviews
  before turning it on.

## What it costs, and its limits

- **Each pass lasts seconds but is billed as a whole minute.** Every hour, that was about 720 minutes a
  month, close to a quarter of the included CI minutes. Once a day, about 30.
- **The scheduled time is not kept.** GitHub delays scheduled jobs under load and may drop them: the
  daily pass arrives 16 to 20 hours late, and in a four-hour test with an hourly pass, none arrived.
  With the day of waiting, an eligible update takes up to two days to merge. That is accepted: nothing
  urgent depends on it.
- **The bot ignores the App's request to rebase a pull request that fell behind**; it only accepts it
  from someone who can push. That pull request waits, and the App's comment tells the person.
- **A compromised package published as a patch would get in** if it survives the day of waiting and the
  checks. The same was true when the person merged without reading the code. If GitHub raises a
  malware alert later, the App stops merging in that project.
