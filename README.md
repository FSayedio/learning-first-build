# Learning-First Build

An agent skill for Codex and Claude, for people who want to build something and understand it well enough to explain it afterward. Bring one feature you care about. The agent follows a real example through the code, shows the commands it will run, runs them, and reports what happened.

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

Suppose two CSV exports overlap. The first contains observations 49 and 50. The second contains 50 and 51. Here’s an illustrative review of that change.

| Before | Action | After | Evidence to collect |
| --- | --- | --- | --- |
| Importing both files leaves four rows. The observation numbered 50 appears twice. | Identify what makes two observations identical. Check that identity when saving each row. | Three distinct observations remain. The second import adds 51 and skips the repeated 50. | Run both imports against a test database. Show the stored rows and the inserted/skipped counts. |

Along the way, the agent can ask a question that matters to the implementation. For example, “If row 50 has a different observed price in the second file, should that count as new information?” Your answer determines what the duplicate check must compare. The PR records what the test actually returned.

## License and credits

The skill is published under the [MIT License](LICENSE). Its planning questions draw on Matt Pocock’s grilling workflow. Its research, verification, and review practices draw on Affaan Mustafa’s ECC workflows. [Sources and notices](skills/learning-first-build/CREDITS.md).
