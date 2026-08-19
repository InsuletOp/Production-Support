# Product-Support

Shared repo for Cursor Agent Skills and team tooling.

## Skills

| Skill | Version | Description |
|-------|---------|-------------|
| [salesforce-user-personas](skills/salesforce-user-personas/) | 1.2.0 | Omnipod/Insulet Salesforce personas — catalog, lookups, persona change previews |

Check each skill's `CHANGELOG.md` after pulling to see what changed.

## Install a skill

**Project** (recommended — shared via your Salesforce repo):

```bash
git clone https://github.com/InsuletOp/Product-Support.git
cp -R Product-Support/skills/salesforce-user-personas \
  "/path/to/your/project/.cursor/skills/salesforce-user-personas"
```

**Personal** (all Cursor projects on your machine):

```bash
mkdir -p ~/.cursor/skills
cp -R Product-Support/skills/salesforce-user-personas \
  ~/.cursor/skills/salesforce-user-personas
```

Restart Cursor or start a new chat after installing.

## Staying up to date

```bash
cd Product-Support && git pull
# Re-copy the skill into your project, or pull if you added this repo as a submodule
```

## Contributing

1. Branch from `main`
2. Update the skill and bump version + `CHANGELOG.md`
3. Open a PR — teammates review before merge
