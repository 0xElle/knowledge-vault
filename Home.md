# Knowledge Vault
Your personal library of expertise and AI workflows.

[Knowledge index](INDEX.md) · [User guide](README.md) · [All skills](Skills/INDEX.md) · [Initialization](System/Projects/Initialize%20Vault.md)

## Library
- Courses: KDP Publishing (awaiting inventory)
- Experts · Books · Domains · Inbox

## What can I ask AI to do?
**[Install Knowledge](Skills/install-knowledge/SKILL.md)** — Turn a course, book or expert into source-backed expertise.

`Install the new course in Inbox.`

**[Update Knowledge](Skills/update-knowledge/SKILL.md)** — Incorporate new evidence without losing history.

`Update the KDP course with new transcripts.`

**[Retrieve Knowledge](Skills/retrieve-knowledge/SKILL.md)** — Find relevant teachings and original evidence.

`What does my vault say about niche selection?`

**[Expert Panel](Skills/expert-panel/SKILL.md)** — Compare independent expert perspectives.

`Have my marketing experts evaluate this strategy.`

**[Apply Knowledge](Skills/apply-knowledge/SKILL.md)** — Execute a documented methodology on a real task.

`Evaluate this niche using my publishing frameworks.`

**[Validate Knowledge](Skills/validate-knowledge/SKILL.md)** — Check evidence, coverage and skill performance.

`Verify the accuracy of this framework.`

**[Generate Skill](Skills/generate-skill/SKILL.md)** — Convert a documented method into a reusable workflow.

`Create a skill for evaluating book covers.`

**[Audit Vault](Skills/audit-vault/SKILL.md)** — Find broken links, missing metadata and unfinished work.

`Audit my entire knowledge vault.`

## Dynamic skill directory (Dataview)
```dataview
TABLE description AS Purpose, status AS Status, example AS "Example prompt"
FROM "Skills"
WHERE file.name = "SKILL"
SORT category ASC, name ASC
```

## Processing
[ KDP processing manifest](System/Processing/KDP%20Publishing.md)

```dataview
TABLE status, processed, total
FROM "System/Processing"
WHERE type = "manifest"
```
