# docs-check

An agent skill for playing back developer documentation as a first-time reader. Follow a quickstart as written and show what worked, what caused friction, what you had to figure out, and what you couldn't complete.

## Install

```sh
npx skills add lunchpaillola/docs-check --skill docs-check
```

You need an Agent Skills-compatible agent, Node.js with `npx` for the install command, and read access to the docs. Playback needs a clean disposable VM or equivalent sandbox with enforceable network and resource limits. Docker is optional. If safe execution isn't available, the agent can read the docs but must say it didn't run them.

## Use

> Use docs-check on the [Rich quickstart](https://rich.readthedocs.io/en/stable/introduction.html#quick-start), starting with the standard installation. Show me what worked, where you got stuck, and what you had to figure out, with command output.

You can also give the agent a file or an authorized repository, a docs path, and a branch, tag, or commit.

See [SKILL.md](SKILL.md) for the playback workflow and an optional offline Docker recipe.
