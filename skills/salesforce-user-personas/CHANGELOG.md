# Changelog — salesforce-user-personas

All notable changes to this skill. After pulling the repo, check this file (or the **Last updated** line in `SKILL.md`) to see if anything changed.

## [1.2.0] — 2026-08-19

### Added
- **Bulk persona change workflow** — group multiple users by current persona (Profile + PSG + Role) before showing a shared preview
- Per-user columns in REMOVE tables when standalone permission sets differ within a group
- Support for **Confirm Group A only** and per-user **Keep** exceptions in bulk requests
- `CHANGELOG.md` and version tracking in `SKILL.md` frontmatter

### Changed
- Persona change preview now mandatory for single-user and bulk updates
- Skill description updated to trigger on assign/switch persona requests

## [1.1.0] — 2026-08-19

### Added
- **Persona change workflow (mandatory)** — pre-change diff showing REMOVALS and ADDITIONS by environment
- User confirmation gate before any Profile/Role/PSG/PS updates
- **Keep** instruction — user can exclude specific permission sets from removal
- Verify step after execution

## [1.0.0] — 2026-08-19

### Added
- Initial skill from `PersonaMapping.xlsx` (29 personas)
- `personas.md` catalog: Profile, PSL, PSG, permission sets, Role
- SOQL / `sf` CLI lookup workflows for Prod and Omnipod UAT
- Persona index by team and profile reference table
- Shared PSG callout (e.g. `Clinical_Services_Manager`)
- Sales Ops Admin → `Sales_Ops` PSG mapping
