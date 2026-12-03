# Learning-First Build

A Codex skill for people who want to build something and understand it well enough to explain it afterward. Bring one feature you care about. The agent follows a real example through the code, shows the commands it will run, runs them, and reports what happened.

## Install

Paste this into Codex:

```text
$skill-installer install the skill at https://github.com/FSayedio/learning-first-build/tree/main/skills/learning-first-build
```

Then try:

```text
Use $learning-first-build. Help me fix duplicate rows in my CSV importer. Walk one row through the code and show me how we’ll know the fix worked.
```

## What a session looks like

Suppose two CSV exports overlap. The first contains observations 49 and 50. The second contains 50 and 51. Here’s an illustrative review of that change.

| Before | Action | After | Evidence to collect |
| --- | --- | --- | --- |
| Importing both files leaves four rows. The observation numbered 50 appears twice. | Identify what makes two observations identical. Check that identity when saving each row. | Three distinct observations remain. The second import adds 51 and skips the repeated 50. | Run both imports against a test database. Show the stored rows and the inserted/skipped counts. |

Along the way, the agent can ask a question that matters to the implementation. For example, “If row 50 has a different observed price in the second file, should that count as new information?” Your answer determines what the duplicate check must compare. The PR records what the test actually returned.

## License and credits

The skill is published under the [MIT License](LICENSE). Its planning questions draw on Matt Pocock’s grilling workflow. Its research, verification, and review practices draw on Affaan Mustafa’s ECC workflows. [Sources and notices](skills/learning-first-build/CREDITS.md).
