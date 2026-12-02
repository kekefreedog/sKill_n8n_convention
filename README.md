# n8n Convention — Agent Skill

A skill that teaches **Claude Code**, **Codex** and **Antigravity** how Kévin Zarshenas organises n8n workflows, so that an agent building or editing **any** workflow, whatever services it uses, produces the same readable layout every time.

Workflows are laid out like **Nuke backdrops**: each stage of the flow is a colored sticky-note box, opened by a `<Section> In` NoOp and closed by a `<Section> Out` NoOp, and boxes are chained left to right along a single horizontal spine.

```
[Trigger]            [Config]                          [HTTP]                             [Slack]
Manual ─┐
        ├─ Trigger Out ── Config In ─ Config ─ Config Out ── HTTP In ─ Get Orders ─ HTTP Out ── Slack In ─ Notify Team
Cron  ──┘                          (Config Test, disabled)
```

## What the skill enforces

| Rule | In short |
| --- | --- |
| Boxes | One sticky per section, titled `## <Section>`, ordered in execution order. |
| In / Out | `<Section> In` first, `<Section> Out` last, with names that match the title exactly. Only `Out → In` wires cross boxes. Trigger has only `Trigger Out`. |
| Spine | All In/Out nodes on one `y`; branches above or below, inside the box. |
| Loops | `Loop <What>`: done goes up (the spine rises 208 px), loop goes down and closes with a `Continue Loop <What>` NoOp. |
| Colors | By kind of section: Trigger green (4, reserved), Config grey (7), read from an app/API blue (5), AI and generation orange (2), files and sheets yellow (1), storage purple (6), notify and send red (3). |
| Config | A raw-JSON Set node `Config`, read everywhere through **`$('Config Out')`**, so the Config node can be renamed or swapped (`Config Test`) without breaking expressions. |
| Names | English, Title Case, verb + object. No default names (`No Operation, do nothing`, `If1`…). |
| Code | Code nodes follow the `crazyskill` conventions. |
| Safety | Never send anything while testing. Publish after MCP updates to active workflows. Check references before renaming. Update every copy of a template. |

It also provides a review checklist, so you can ask an agent to *audit this workflow against the n8n convention*.

## Contents

```
sKill_n8n_convention/
├── SKILL.md                    # rules and review checklist (loaded by the agent)
├── agents/openai.yaml          # Codex display metadata
└── references/
    ├── layout.md               # geometry defaults and JSON snippets
    ├── mcp-recipes.md          # n8n MCP recipes: wrap a chain into a box, repoint Config, verify, publish
    └── evidence.md             # reference workflows and the incident behind the Config Out rule
```

## Install

With the shared installer, from the skills root:

```bash
./install.sh            # symlinks every SKILL.md folder into ~/.claude/skills, ~/.agents/skills, …
```

Or by hand:

```bash
ln -s "$PWD/sKill_n8n_convention" ~/.claude/skills/sKill_n8n_convention   # Claude Code
ln -s "$PWD/sKill_n8n_convention" ~/.agents/skills/sKill_n8n_convention   # Codex
```

## Usage

The skill loads automatically when an agent builds, edits, reorganises or reviews an n8n workflow. In Claude Code you can also call it explicitly with `/sKill_n8n_convention`. Examples:

- *"Reorganise workflow X with my n8n convention."*
- *"Add a Slack notification box at the end."*
- *"Audit this workflow against the n8n convention."*

## License

[MIT](LICENSE) © 2026 Kévin Zarshenas
