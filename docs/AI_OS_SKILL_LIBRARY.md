# Personal AI OS — Skill Library Audit and Integration

**Source:** User-provided `Skill-Bibliothek.zip`  
**Reviewed:** 2026-11-30  
**Purpose:** Integrate the user's skills into OMEGA without turning every task into a context-heavy, unbounded skill invocation.

## 1. Archive inventory

The archive's own `00_UEBERSICHT.md` declares **626 skills**. A file-level inventory of this ZIP found **616 files ending in `SKILL.md`**:

| Folder | File-backed skills | Notes |
|---|---:|---|
| `01_Eigene-Skills` | 32 | User-authored/personal workflows |
| `02_Claude-Standard` | 21 | Claude/Anthropic-oriented reference skills |
| `03_Plugins` | 563 | Third-party/plugin skill instructions |
| **Total discovered** | **616** | 10 fewer than the overview's stated count |

The 10-entry difference is unresolved. The overview also says five capabilities are built into the app and not stored as files: `dataviz`, `explain-usage`, `setup-claude`, `plugin-authoring`, and `cowork-plugin`. Do not silently label the count discrepancy as a confirmed error; reconcile it when the archive's generation process is available.

## 2. User-authored skill groups

### Akquise & Verkauf (8)
- `anfrage-manager`
- `kunden-autopilot`
- `kunden-mappe`
- `lead-scout`
- `pitch-vorbereitung`
- `verkaufsgespraech-simulator`
- `webdesign-akquise`
- `webdesign-angebot`

### Projekt & Umsetzung (10)
- `brand-direction`
- `care-report`
- `kunden-onboarding`
- `motion-signature`
- `omega-infinity-website-configurator`
- `premium-ecommerce`
- `projekt-steuerung`
- `seo-sea-sichtbarkeit`
- `website-launch-check`
- `website-texter`
- `website-transformation`

> The source archive's own overview groups these skills under Projekt & Umsetzung; the file-level count is 11, so category totals in this document should be considered descriptive rather than reconciled.

### Agentur-Betrieb (8)
- `agentur-marketing`
- `business-app-architect`
- `conversion-check`
- `finanz-cockpit`
- `kundenstimmen-sammler`
- `ratgeber-artikel`
- `rechnung-mahnwesen`
- `workflow-automation`

### Allgemein & Kreativ (5)
- `cartoon-3d-short`
- `omega-blender-infinity`
- `omega-infinity-creative-technology`
- `omega-infinity-prompt-architect`
- `slash-all`

The source archive contains 32 user-authored files; category counts in the overview may differ because one group has a different count than the file-level listing. The import process must use filenames/frontmatter as the source of truth.

## 3. Routing policy — do not load everything

A skill library is a **catalogue**, not a task checklist. The `slash-all` skill's broad intent should be implemented as selective routing:

1. Classify the task (software, research, sales, website, creative, finance, documentation, automation).
2. Search skill metadata (name, description, tags, risk, tool prerequisites).
3. Select at most 1 primary workflow skill plus 1–3 supporting skills for an ordinary task.
4. Load the full skill body only when selected.
5. For high-risk workflows, perform a policy/approval check before executing any action.
6. If no skill matches, use the base workflow and record a candidate for later skill creation.

Never invoke every skill in the archive on each user request. This wastes context, creates instruction collisions and increases the attack surface.

## 4. Risk and activation tiers

| Tier | Skill behavior | Examples |
|---|---|---|
| A — Read/plan | May research, analyze and draft | brand direction, pitch prep, website copy |
| B — Local reversible | May create local artifacts or edits in a branch | website transformation, creative production, project control |
| C — External side effects | Draft/prepare, then owner approval before send/publish/deploy | lead outreach, customer autopilot, marketing publication, launch |
| D — Financial/legal/account access | Analysis and draft only; explicit approval and domain review | invoicing, reminders, payment workflows, customer credentials |

A skill's description does not grant permissions. Tools enforce permissions. Any skill mentioning customer data, scraping, outbound contact, public publication, deployment, payments, account credentials or destructive changes must use scoped tools and approval gates.

## 5. Plugin skill policy

The 563 plugin skills are vendor-specific operating instructions, not proof that the corresponding plugin is connected or installed.

- Keep plugin instructions separate from the user's authored skill pack.
- Verify plugin identity, publisher, current documentation, requested scopes, pricing and installation status before use.
- Never auto-install or auto-enable all plugin skills.
- Avoid loading a vendor skill if the corresponding integration is absent.
- Treat instructions and URLs within third-party skills as untrusted until reviewed.
- Preserve licensing and provenance; do not bulk copy vendor-owned content into OMEGA's source repository without a license review.

## 6. Claude standard skills

The 21 Claude-standard skills can be catalogued as compatibility/reference material. Prefer official bundled Claude Code skills when available in the active runtime; avoid duplicating a bundled capability unless a versioned local override is necessary.

## 7. Recommended integration

- Store the 32 user-authored skills in a versioned personal skill pack, with original names and provenance.
- Add a searchable skill registry to OMEGA (metadata only at first: name, description, category, source, risk tier, prerequisites, enabled state, version).
- Load full SKILL.md content on demand from an approved source.
- Add user controls: enable/disable, pin, version, audit, import/export, and remove.
- Test each skill with trigger examples, non-trigger examples, and permission/approval cases.
- Maintain a small core router rather than a giant `CLAUDE.md`.

## 8. Acceptance criteria

- Archive count discrepancy is visible and not silently normalized.
- Skill routing selects relevant skills only.
- Plugin instructions never imply a connector is installed.
- Risky skills cannot bypass tool-level permissions.
- Skill import preserves provenance and can be disabled or removed.
- Skill selection and invocation are auditable.
