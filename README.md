# docs-check

**Test whether a first-time reader can reach the outcome your docs promise.** docs-check is an agent skill that follows a developer quickstart, tutorial, or code example as written and reports what worked and where the reader got stuck.

[Quickstart](#quickstart) · [What the report shows](#what-the-report-shows) · [Walkthrough on Ternbell](https://ternbell.com/blog/how-to-test-your-quickstart-and-code-examples-with-an-agent/)

## Quickstart

You’ll need an [Agent Skills](https://agentskills.io/home)-compatible agent with shell access for playback, Node.js with `npx` to install the skill, and read access to the docs you want to check.

**1. Install the skill.** Run:

```sh
npx skills add lunchpaillola/docs-check --skill docs-check
```

**2. Check your sandbox.** Playback needs a clean, disposable VM or an equivalent sandbox with enforced network and resource limits. Start offline, with no host mounts, host credentials, or production access. Docker is optional. If the agent can’t verify isolation, it can review the docs, but it must mark the examples as untested.

**3. Try a public quickstart.** Paste this into your agent:

```text
Use docs-check on the Rich quickstart:
https://rich.readthedocs.io/en/stable/introduction.html#quick-start
Start with the standard installation and follow the docs as written.
Show what worked, where you got stuck, and what you had to figure out.
Include command output and flag anything you couldn't safely test.
```

For your own docs, swap in a URL, a local file, or a repository you’re authorized to access. For a repository, you can also specify the docs path and a branch, tag, or commit.

## What the report shows

- **What worked:** which steps ran and whether they produced the documented result.
- **Where the reader got stuck:** the docs location, exact command, relevant output and exit status, and anything the reader had to figure out. The report separates docs friction from runner or access limits.
- **What went untested:** blocked or skipped steps and why, plus the versions and sandbox limits that define what the run covered.

See [SKILL.md](SKILL.md) for the full playback workflow and an optional offline Docker recipe.
