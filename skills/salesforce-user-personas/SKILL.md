---
name: salesforce-user-personas
version: 1.2.0
last-updated: 2026-08-19
description: >-
  Omnipod/Insulet Salesforce user personas from PersonaMapping.xlsx: 29 personas with
  Profile, Permission Set Group, permission sets, and roles. Use when the user asks
  about personas, permission set groups, who has a role, user access by team,
  assigning or switching a user's persona, or finding User Ids by persona in Prod
  or Omnipod UAT. Always show a pre-change diff (removals/additions) and confirm
  target org before any persona update.
---

# Salesforce User Personas (Omnipod / Insulet)

**Version:** 1.2.0 · **Last updated:** 2026-08-19 · [Changelog](CHANGELOG.md)

## Key concept

**Persona** = business role (29 defined). Most personas map to a **Permission Set Group (PSG)** plus a **Profile** and optional **Role**.

- **29 personas** — see [personas.md](personas.md) (sourced from PersonaMapping.xlsx)
- Multiple persona *names* can share one PSG (e.g. Field Clinical + Clinical Training Specialist → `Clinical_Services_Manager`). Use **Role** to distinguish.
- **Integration Persona** has no PSG — uses Profile `Integration API Only` + permission sets directly.
- PSG metadata: `omnipod-uat-metadata/permissionsetgroups/`

## Orgs

| Alias | Use |
|-------|-----|
| `Prod` | Production (default in `.sf/config.json`) |
| `Omnipod UAT` | UAT sandbox (`omnipod--uat.sandbox.my.salesforce.com`) |

Always pass `--target-org` when not using Prod. User Ids differ across orgs.

Username pattern: `{email}@insulet.com.nextgen.{env}` (e.g. `.prod`, `.uat.preprod`).

## Resolve persona → PSG

1. Look up persona name in [personas.md](personas.md)
2. Use the **PSG API Name** (e.g. `Customer_Care_Agent`, `Sales_Ops`) for SOQL
3. If multiple personas share a PSG, filter by **Role** on the User record

**Sales Ops Admin** → PSG `Sales_Ops` (aka Provider Management).

## Quick workflows

### Find users by persona (PSG)

```bash
sf data query --target-org Prod \
  --query "SELECT AssigneeId, Assignee.Name, Assignee.Username, Assignee.IsActive, PermissionSetGroup.DeveloperName FROM PermissionSetAssignment WHERE PermissionSetGroup.DeveloperName = 'Customer_Care_Agent' AND Assignee.IsActive = true ORDER BY Assignee.Name"
```

For shared PSGs (e.g. `Clinical_Services_Manager`), add Role filter:

```bash
sf data query --target-org Prod \
  --query "SELECT Id, Name, Username, UserRole.Name FROM User WHERE Id IN (SELECT AssigneeId FROM PermissionSetAssignment WHERE PermissionSetGroup.DeveloperName = 'Clinical_Services_Manager') AND UserRole.Name = 'Clinical Training Specialist'"
```

### Find a user by name

```bash
sf data query --target-org "Omnipod UAT" \
  --query "SELECT Id, Name, Username, Title, UserRole.Name, IsActive FROM User WHERE Name LIKE '%LastName%' LIMIT 10"
```

### List PSGs for a user

```bash
sf data query --target-org Prod \
  --query "SELECT PermissionSetGroup.DeveloperName, PermissionSetGroup.Label FROM PermissionSetAssignment WHERE AssigneeId = '005XXXXXXXXXXXX' AND PermissionSetGroupId != null"
```

### Integration Persona (no PSG)

Query by permission set assignment instead:

```bash
sf data query --target-org Prod \
  --query "SELECT AssigneeId, Assignee.Name, PermissionSet.Name FROM PermissionSetAssignment WHERE PermissionSet.Name = 'Integration_Persona' AND Assignee.IsActive = true"
```

## Persona index (by team)

| Team | Personas |
|------|----------|
| Clinical & Training | Field Clinical (CSM), Training Coordinator, Clinical Training Specialist |
| Customer Care | Customer Care Agent, Hybrid, Manager |
| Inside Sales | Inside Sales Rep, Manager, Quality Specialist |
| Field & Commercial Sales | Field Sales TM/DSM, GM/RBD, Commercial Sales, Sales Ops Admin |
| Product Support | Product Support Agent/Manager/Vendor, Clinical Product Specialist/Manager |
| Market & Marketing | Market Access, Marketing |
| IT | EA/Data Science, Service Delivery, Functional Analyst, Development Support |
| Compliance | Data Privacy, Compliance Officer / GPM |
| Other | Billing, Integration Persona, External Trainer |

Full details: [personas.md](personas.md)

## Profiles used

| Profile | Personas |
|---------|----------|
| Sales | Clinical, Training, Inside/Field/Commercial Sales, Market Access, Sales Ops |
| Service | Billing, Customer Care, Product Support, Compliance, Data Privacy |
| IT | EA/Data Science, Service Delivery, Functional Analyst, Development Support |
| Marketing | Marketing |
| Integration API Only | Integration Persona |
| External Trainer | External Trainer |

## When answering persona questions

1. Match the user's term to a persona name in [personas.md](personas.md)
2. Return Profile, PSG API name, permission sets, and Role
3. If PSG is shared, note which other personas use it and how Role differs
4. Query the correct org; User Ids are org-specific
5. Distinguish test/integration users (Integration Persona, External Trainer) from employees

---

## Persona change workflow (MANDATORY)

**Never update a user's persona without completing this workflow first.**

Applies when the user asks to assign, switch, or update someone to a persona (e.g. "make Oliver Field Clinical").

### Step 1 — Confirm environment

If the user did not specify, **ask** which org:

| Alias | Environment |
|-------|-------------|
| `Prod` | Production |
| `Omnipod UAT` | UAT sandbox |

State the environment explicitly in every change summary. User Ids and assignment Ids are org-specific — never reuse across orgs.

### Step 2 — Query current state (read-only)

Resolve the user and fetch everything currently assigned:

```bash
# User record
sf data query --target-org "<ORG>" \
  --query "SELECT Id, Name, Username, Profile.Name, UserRole.Name, IsActive FROM User WHERE Name = '<Name>' LIMIT 5"

# Permission Set Groups
sf data query --target-org "<ORG>" \
  --query "SELECT Id, PermissionSetGroup.DeveloperName, PermissionSetGroup.Label FROM PermissionSetAssignment WHERE AssigneeId = '<UserId>' AND PermissionSetGroupId != null"

# Standalone permission sets (not via PSG)
sf data query --target-org "<ORG>" \
  --query "SELECT Id, PermissionSet.Name, PermissionSet.Label FROM PermissionSetAssignment WHERE AssigneeId = '<UserId>' AND PermissionSetGroupId = null AND PermissionSetId != null"

# Permission set licenses (if persona requires PSL)
sf data query --target-org "<ORG>" \
  --query "SELECT Id, PermissionSetLicense.MasterLabel FROM PermissionSetLicenseAssign WHERE AssigneeId = '<UserId>'"
```

If multiple name matches, list them and ask the user to pick before continuing.

### Step 3 — Resolve target persona

Look up the target persona in [personas.md](personas.md). Collect:

- Profile
- PSG API Name (if any)
- Role (if any)
- PSL (if any)
- Permission sets listed for the persona (including those marked "not part of PSG")

**Integration Persona** has no PSG — plan standalone permission set assignments only.

### Step 4 — Build the change plan (show BEFORE executing)

Present a **Persona Change Summary** to the user. Use this template:

```markdown
## Persona change preview — **<ENVIRONMENT>**

**User:** <Name> (`<UserId>`) — <Username>

**Target persona:** <Persona Name>

### Profile
- Current: `<current profile>`
- New: `<target profile>`

### Role
- Current: `<current role or none>`
- New: `<target role or none>`

### Permission Set Groups
| Action | PSG |
|--------|-----|
| REMOVE | `<existing PSG>` |
| ADD    | `<target PSG>` |

### Standalone permission sets
| Action | Permission Set |
|--------|----------------|
| REMOVE | `<existing PS not in target persona>` |
| ADD    | `<target PS not covered by PSG>` |
| KEEP   | `<PS user asked to retain>` |

### Permission set licenses
| Action | PSL |
|--------|-----|
| REMOVE | `<if applicable>` |
| ADD    | `<if applicable>` |

---
⚠️ **This will modify access in <ENVIRONMENT> only.** Prod and UAT are independent.

Reply with:
- **Confirm** — proceed with this plan
- **Keep `<permission>`** — exclude listed item(s) from REMOVAL
- **Cancel** — make no changes
```

**Removal rules for the plan:**

- **PSGs:** list all current PSGs for removal unless the target PSG is already assigned (then no ADD needed for that PSG)
- **Standalone PSs:** list current standalone PSs for removal **except** those the user explicitly asks to keep
- **PSs included in the target PSG:** do not list as ADD — they come with the PSG assignment
- **PSs marked "not part of PSG"** in personas.md: list as standalone ADD
- **Profile / Role:** always show old → new even if unchanged

### Step 5 — Wait for user confirmation

**Do not execute any updates until the user confirms.**

If the user says **"keep X"** or **"leave Y on"**:
- Move that item from REMOVE to KEEP in the summary
- Re-show the updated plan
- Wait for confirmation again

If the user is ambiguous about environment, persona name, or which user — ask before proceeding.

### Step 6 — Execute (only after confirmation)

Apply changes in this order:

1. Update Profile and Role on User (if changing)
2. Remove PSG assignments marked REMOVE (delete `PermissionSetAssignment` records by Id)
3. Add target PSG (if not already assigned)
4. Remove standalone PS assignments marked REMOVE
5. Add standalone PS assignments marked ADD
6. Update PSL assignments if needed

Record assignment Ids from Step 2 queries — removals require the `PermissionSetAssignment.Id`, not just the name.

### Step 7 — Verify (read-only)

Re-run Step 2 queries and show a brief **after** summary confirming Profile, Role, PSGs, and standalone PSs match the approved plan.

---

## Example: "Update Oliver Peterson to Field Clinical"

1. Confirm org (e.g. Omnipod UAT)
2. Query Oliver's current Profile, Role, PSGs, standalone PSs
3. Target from [personas.md](personas.md):
   - Profile: `Sales`
   - PSG: `Clinical_Services_Manager`
   - Role: `Clinical Services Manager`
   - PSL: `Health Cloud Platform`
   - Standalone ADD (not in PSG): Docusign User, DocuSign Sender
4. Show preview — e.g. REMOVE `Development_Support` PSG, ADD `Clinical_Services_Manager` PSG, etc.
5. User says "Confirm" or "Keep IT_Modify_all" → adjust plan → execute
6. Verify and report success

---

## Bulk persona changes (multiple users)

When the user requests persona updates for **two or more users** in one request:

1. Follow the same mandatory workflow — **never skip the preview**
2. Query all named users in the target org in one pass
3. **Group users by their current persona state** (Profile + PSG + Role) so the user can review batch changes together
4. Show one change plan **per group**, not one row per user

### Grouping rules

| Group key | How to bucket users |
|-----------|---------------------|
| Same PSG | Users with the same `PermissionSetGroup.DeveloperName` |
| No PSG | Group by `Profile.Name` + `UserRole.Name` (e.g. both "System Administrator / System Administrator") |
| Mixed | Separate groups — flag users that don't match others |

If name search returns duplicates (e.g. employee vs community user), list all matches and ask the user to confirm which records before grouping.

### Bulk preview template

```markdown
## Bulk persona change preview — **<ENVIRONMENT>**

**Target persona:** <Persona Name> (all groups below)

---

### Group A — `<current persona label>` (N users)

**Users:** Oliver Peterson, Tina Carvalho

| User | User Id | Username |
|------|---------|----------|
| Oliver Peterson | `005...` | opeterson@... |
| Tina Carvalho | `005...` | tcarvalho@... |

**Current state (shared):**
- Profile: `System Administrator`
- Role: `System Administrator`
- PSGs: *(none)*

**Changes for this group:**

| Field | Current | New |
|-------|---------|-----|
| Profile | System Administrator | IT |
| Role | System Administrator | *(none)* |
| PSG | — | ADD `Functional_Analyst` |

**Standalone permission sets — REMOVE** *(same for all users in group unless noted)*

| Permission Set | Oliver | Tina |
|----------------|--------|------|
| Modify_All_Data | ✓ | — |
| View_All_Data | — | ✓ |
| DocuSign_Administrator | ✓ | ✓ |
| ... | | |

**Standalone permission sets — ADD** *(not covered by PSG)*

| Permission Set |
|----------------|
| *(none — all included in PSG)* |

---
⚠️ **This will modify access in <ENVIRONMENT> only.**

Reply with:
- **Confirm** — proceed with all groups
- **Confirm Group A only** — proceed with one group
- **Keep `<permission>` for `<user>`** — exclude from REMOVAL
- **Cancel** — make no changes
```

### Bulk execution rules

- Wait for confirmation before any writes
- Apply the same change set to every user in an approved group
- Honor per-user **Keep** exceptions — skip REMOVAL for that user only
- If one user in the group needs a different Keep list, note it in the REMOVE table with per-user columns (✓ = will remove)
- After execution, verify each user and summarize pass/fail per group

### Bulk example trigger

*"Update Oliver Peterson and Tina Carvalho in Insulet Prod to Functional Analyst"*

→ Environment: **Prod** · Target: **Functional Analyst** · Group by current state · Show grouped preview · Wait for Confirm
