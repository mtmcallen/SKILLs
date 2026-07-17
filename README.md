# SKILLs

Personal Cursor Agent Skills — reusable workflows for analyzing tickets, repos, and cross-team dependencies.

## Skills in this repo

| Skill | Description |
|-------|-------------|
| [mob-jira-analysis](mob-jira-analysis/SKILL.md) | Analyze MOB Jira tickets against banff, iOrchid, and AndroidOrchid; produce mobile work plans and CHAI/Carenode backend requirements |

## Where skills live in Cursor

Cursor discovers skills from two locations:

| Location | Scope |
|----------|-------|
| `~/.cursor/skills/<skill-name>/SKILL.md` | Personal — available in all projects |
| `.cursor/skills/<skill-name>/SKILL.md` | Project — shared with the repo |

This repository is the **source of truth**. Install skills into Cursor by copying or symlinking:

```bash
# Install mob-jira-analysis (symlink — stays in sync with this repo)
ln -sf "$(pwd)/mob-jira-analysis" ~/.cursor/skills/mob-jira-analysis

# Or copy (one-time snapshot)
cp -r mob-jira-analysis ~/.cursor/skills/
```

After installing, invoke in chat:

> Use the mob-jira-analysis skill on MOB-262

## Adding a new skill

1. Create a directory: `my-new-skill/`
2. Add `SKILL.md` with YAML frontmatter (`name`, `description`)
3. Optional: `reference.md`, `output-template.md`, scripts
4. Register it in the table above
5. Symlink or copy to `~/.cursor/skills/`

See Cursor docs on [Agent Skills](https://cursor.com/docs) for frontmatter conventions.

## Structure

```
SKILLs/
├── README.md
└── mob-jira-analysis/
    ├── SKILL.md           # Main workflow (required)
    ├── reference.md       # Repo maps, API params, team ownership
    └── output-template.md # Standard analysis output format
```
