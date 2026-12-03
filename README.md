# Learning-First Build

![Works with Claude Code](https://img.shields.io/badge/Claude_Code-works-D97757) ![Works with Codex](https://img.shields.io/badge/Codex-works-10A37F) ![License: MIT](https://img.shields.io/badge/license-MIT-blue)

An agent skill that works in both **Claude** and **Codex**, for people who want to build something and understand it well enough to explain it afterward. Bring one feature you care about. The agent follows a real example through the code, shows the commands it will run, runs them, and reports what happened.

The skill is a single [`SKILL.md`](skills/learning-first-build/SKILL.md) in the open Agent Skills format, so the same file works in both tools.

## Install

### Codex

Paste this into Codex:

```text
$skill-installer install the skill at https://github.com/FSayedio/learning-first-build/tree/main/skills/learning-first-build
```

Then try:

```text
Use $learning-first-build. Help me fix duplicate rows in my CSV importer. Walk one row through the code and show me how we’ll know the fix worked.
```

### Claude Code

Add this repo as a plugin marketplace, then install the skill:

```text
/plugin marketplace add FSayedio/learning-first-build
/plugin install learning-first-build@learning-first-build
```

The same steps work from a terminal with `claude plugin marketplace add …` and `claude plugin install …`:

![Installing the plugin from a terminal with claude plugin marketplace add and claude plugin install](docs/images/claude-code-install.svg)

Or copy the skill folder into your personal skills directory:

```bash
git clone https://github.com/FSayedio/learning-first-build.git
cp -R learning-first-build/skills/learning-first-build ~/.claude/skills/
```

To share it with everyone on a project, copy the folder into that project's `.claude/skills/` instead.

Then try:

```text
Use the learning-first-build skill. Help me fix duplicate rows in my CSV importer. Walk one row through the code and show me how we’ll know the fix worked.
```

Claude also picks the skill up on its own when you ask to build something one step at a time and understand it as you go.

### Claude apps (claude.ai, desktop)

1. Download the [`skills/learning-first-build`](skills/learning-first-build) folder and zip it, so that `learning-first-build/SKILL.md` is inside the ZIP.
2. In Claude, open **Settings → Capabilities → Skills** and upload the ZIP.
3. Start a chat and ask for the skill by name, as in the example above.

## What a session looks like

Suppose two CSV exports overlap. The first contains observations 49 and 50. The second contains 50 and 51. The snippets below come from a real test run of the skill in Claude Code on a small demo importer with exactly that bug.

**1. The agent follows one row through the code** and stops at the decision that matters before changing anything:

![The agent traces one CSV row through five handoffs, then asks whether repeated observations should be skipped or overwrite, and recommends skipping](docs/images/session-walkthrough.svg)

**2. It reproduces the bug, makes the fix, and runs the same command again** to show the result. Every command is previewed before it runs, and the output shown is what actually came back:

![Before: importing both files leaves 4 rows with observation 50 stored twice. After: 3 rows, the second file reports 1 inserted and 1 skipped, and the duplicate query returns nothing](docs/images/before-after.svg)

**3. It sums up the change** in the four parts the skill asks for, and carries them into the PR:

| Before | Action | After | Evidence |
| --- | --- | --- | --- |
| Importing both files leaves four rows. Observation 50 is stored twice. *Reproduced*, not inferred. | Add a UNIQUE index on `(station, observation_no)` and `ON CONFLICT … DO NOTHING`. Count inserted vs skipped rows. | Three distinct observations remain. The second import adds 51 and skips the repeated 50. Re-importing adds nothing. | Ran both imports through the real entry point: duplicate query empty (exit 0), total 3, re-import still 3. *Not verified:* no automated test or CI yet. |

It also flagged a failure case without being asked: an existing database that already has duplicates won't accept the new index until it's rebuilt.

### How it was tested

- **Claude Code** (v2.1.334, December 2026): `claude plugin validate` passes on the marketplace manifest, and `claude plugin marketplace add` / `claude plugin install` install it straight from this repo. Claude Code registers the skill as `learning-first-build:learning-first-build`. A full session on the demo importer produced the snippets above.
- **Codex**: the skill was first written for Codex, and its `SKILL.md` is unchanged. Install it with `$skill-installer` as shown above.

## License and credits

The skill is published under the [MIT License](LICENSE). Its planning questions draw on Matt Pocock’s grilling workflow. Its research, verification, and review practices draw on Affaan Mustafa’s ECC workflows. [Sources and notices](skills/learning-first-build/CREDITS.md).
