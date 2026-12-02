---
name: n8n-convention
description: Apply Kévin Zarshenas's n8n workflow layout conventions to any n8n workflow (any service, any purpose) when building, editing, reorganising or reviewing it, through the n8n editor JSON or the n8n MCP tools (update_workflow, create_workflow_from_code). Covers section "boxes" (colored sticky notes used like Nuke backdrops), "<Section> In" / "<Section> Out" NoOp nodes, the horizontal spine, loops, colors by kind of section (Trigger is green), reading configuration from "Config Out", node naming, and safe testing (nothing sent while testing). Use the crazyskill (sKill_crazyconvention) skill for the JavaScript inside Code nodes.
---

# n8n Convention

Lay out every workflow as a row of **boxes**, the way Nuke artists use backdrops. Each box is a colored sticky note that groups one stage of the workflow. A NoOp **`<Section> In`** opens the box and a NoOp **`<Section> Out`** closes it. Boxes are chained left to right, `A Out → B In`, along one horizontal line. A reader can then see the whole workflow at a glance, and can move, swap or disable a whole stage without hunting for wires.

These rules apply to **every** workflow, whatever services it uses. Project-specific workflows are listed only as examples in [evidence.md](references/evidence.md).

[Layout geometry and JSON snippets](references/layout.md) · [n8n MCP recipes](references/mcp-recipes.md) · [Examples](references/evidence.md)

## Scope and precedence

- The user's explicit choices come first, then this profile. For an existing workflow, reorganise it only when the user asks. When you add nodes to a workflow that already follows the convention, place them inside the right box.
- Reorganising layout must not change behaviour. Move nodes, add NoOps and stickies, and rename only what the rules below require. Check every expression that references a renamed node (see Safety).
- Keep the skill portable. Refer to workflows by name or ID. Never copy credentials, emails or tokens into the skill or into sticky notes.

## Mandatory rules

### 1. Boxes (sticky notes)

- Create one sticky per section. Its content is the title only, as an H2: `## <Section>` (for example `## Slack`). A short second line of notes is allowed. TODO notes go in a separate sticky.
- Name a section after the **service** it talks to (`Google Sheet`, `Slack`, `HTTP`, `Postgres`, `OpenAI`…) or the **stage** it performs (`Trigger`, `Config`, `Transform`, `Report`…). Use Title Case and one word or two short words.
- Order sections left to right in execution order. The `Trigger` box is always first and `Config` comes right after it when the workflow has a configuration.
- When the same service appears in two separate stages, give the second box a stage name instead, for example `Archive` for a second database step.
- A node that **prepares data for a service** (Code, Set, template rendering…) goes in that service's box, just after `<Section> In`. For example, a Code node that formats rows goes in the `Google Sheet` box, and a node that renders a message goes in the `Gmail` or `Slack` box. Create a separate `Transform` box only for logic that serves no single service.
- Name sticky nodes `Sticky <Section>` (for example `Sticky Slack`) so MCP edits can target a box by name. Existing default sticky names (`Sticky Note3`) may stay; find those boxes by their content.

### 2. In / Out NoOps

- Every box contains a NoOp (`n8n-nodes-base.noOp`) named **exactly** `<Section> In` as its first node and `<Section> Out` as its last node. The names must match the sticky title character for character.
- The **Trigger** box has only `Trigger Out`. Every trigger node (manual, schedule, webhook, app trigger…) wires into it.
- The **last** box has an `Out` only when something follows it or is expected to be added later.
- Wires **between** boxes go only from `<A> Out` to `<B> In`. Nodes inside a box never wire to a node in another box.
- One box may feed several boxes (`A Out → B In` and `A Out → C In`), for example to run branches in parallel.

### 3. Spine

- Place all In/Out NoOps on one horizontal line (the same `y`). Inner nodes sit on that line too. Branches (If/Switch outputs, error outputs, alternative variants) go above or below it, still inside the box.
- Stack trigger nodes vertically at the left of the Trigger box, centered around the spine.
- Size each sticky to contain its nodes with a margin. Adjacent boxes never overlap. See [layout.md](references/layout.md) for the default numbers.
- **A loop raises the spine.** After a Loop Over Items, the main line continues from the loop's **done** output on a new spine **208 px higher**. Every following box keeps that new spine (see rule 3b).

### 3b. Loops (Loop Over Items)

Positions are relative to the loop node `L` sitting on the spine `S`.

```
                       done ──► First Done Node (L.x+528, S−208) ─► … ─► Section Out (new spine S−208) ─► next box…
Prev ─► Loop X (L, S) ─┤
                       loop ──► Inner Node (L.x+528, S+16) ─► Continue Loop X (L.x+976, S+336) ─┐
                         ▲                                                                       │
                         └───────────────────────────────────────────────────────────────────────┘
```

- Name the loop node `Loop <What it iterates>` (for example `Loop Customers`, `Loop Files`). Never keep `Loop Over Items`.
- **done** (output 0) goes **up**, onto the new spine at `S − 208`. Its first node is at `L.x + 528`, and the following nodes use the usual 256 step.
- **loop** (output 1) goes **down**. The first inner node is at `(L.x + 528, S + 16)`. Further inner nodes continue right on that row.
- Close the iteration with a NoOp named exactly **`Continue <loop node name>`** (for example `Continue Loop Customers`), placed at `(L.x + 976, S + 336)`, after and below the last inner node. Wire it back into the loop. Inner nodes never wire straight back to the loop.
- Grow the box sticky so it covers both branches: top about `S − 416`, bottom about `S + 832`. Move every following box up to the new spine (sticky top `new spine − 256`).
- Downstream, read the accumulated results from the loop's done output: `$('Loop X').all(0)`. `$('<inner node>').all()` returns only the last iteration.

### 4. Colors (sticky `color` index)

Pick the color from the **kind** of section, so the same kind always has the same color in every workflow.

| Kind of section | Examples | Color index | Color |
| --- | --- | --- | --- |
| Trigger | manual, schedule, webhook, app triggers | 4 | green (**reserved for Trigger**) |
| Config | `Config` Set node and its variants | 7 | grey |
| Read from an app or API | ShotGrid/Shotgun, HTTP Request, CRM, Monday, Notion read | 5 | blue |
| AI and generation | OpenAI, Anthropic, Runway, image or video generation, agents | 2 | orange |
| Files and spreadsheets | Google Sheet, Google Drive, Excel, S3, CSV | 1 | yellow |
| Storage and state | n8n Data Table, Postgres, MySQL, Redis | 6 | purple |
| Notify and send | Gmail, Google Chat, Slack, Teams, SMS | 3 | red |

- Keep each service in the same kind everywhere (for example, Runway always orange, Gmail always red).
- When a service fits no row, choose the closest kind. If the box would end up the same color as a neighbour, use the next closest color. Never use green for anything but Trigger.
- A box named after a stage (`Transform`, `Report`, `Archive`…) takes the color of the kind of work it mostly does.

### 5. Config

- Keep settings (IDs, recipients, regexes, dates) in a Set node named `Config` (mode `raw`, JSON output) inside the `Config` box: `Config In → Config → Config Out`.
- **Every downstream read uses `$('Config Out')`**, never `$('Config')`. In Code nodes, write `$("Config Out").first().json`.
  - *Why:* `Config Out` is a NoOp, so it passes the Config item through unchanged. The `Config` node can be renamed, replaced or swapped for a variant without breaking any expression. When a node is renamed, n8n rewrites every expression that names it, so referencing the Set node directly lets one rename silently retarget the whole workflow.
- Keep variants such as `Config Test` (test recipients, sandbox IDs) inside the Config box. They are disabled and not wired. To switch, rewire `Config In → Config Test → Config Out` and swap which one is disabled. **Never switch by renaming.**

### 6. Cross-section data

- Read data from another box through its `<Section> Out` when that Out carries the data you need (`$('Config Out')`, or `$('HTTP Out')` after a single request).
- When the Out carries something else (for example the result of an append instead of the rows), reference the producing node by its explicit name (`$('Build Rows')`). Never reference a node by a default name.

### 7. Node names

- Use English, Title Case, verb + object: `Get Orders`, `Build Rows`, `Append Rows`, `Render Report`, `Send Weekly Email`, `Notify Team`.
- Name triggers after when or why they fire: `Monday 9:00 Paris`, `Every day 11:00`, `On New Order`. The manual trigger may keep its default or be called `Run manually`.
- Default names are forbidden: `No Operation, do nothing`, `If1`, `Merge1`, `Code in JavaScript`, `Edit Fields`, `HTTP Request2`, `Loop Over Items`, `Replace Me`. Rename them to say what they do.
- Name helper NoOps that are not section boundaries by their role, for example `Done` or `Skip Empty`.

### 8. Code nodes

Code-node JavaScript follows the **crazyskill** conventions (sKill_crazyconvention):
- a comment above every statement;
- a single `return result;` at the end;
- 4-space indentation and compact `if(cond){`;
- double quotes and a documented header block naming the node.

When pushing code through the n8n MCP, avoid `\uXXXX` escapes. They are decoded into literal characters.

### 9. Safety when editing or testing

- **Never send emails, chat messages or other outbound actions while testing.** To check output, copy the relevant nodes into a throwaway workflow with fixture data and no sending node, run it, compare the output, then archive it. Only run the real workflow when the user explicitly asks, and say what it will send and to whom.
- Renaming a node (UI or `renameNode`) rewrites every expression that references it. Before renaming, list the references with jq and confirm the result.
- An MCP `update_workflow` on an **active** workflow only changes the draft. Publish it (`publish_workflow`) when the change should be live, then check `activeVersionId == versionId`.
- `update_workflow` is atomic: if one operation fails, nothing is saved. `setNodeParameter` on `jsCode` needs the full code string.
- Call `get_user_preferences` before changing anything in n8n.
- **Templates have copies.** Before changing a workflow that is used as a template, run `search_workflows` with its name or description to find every copy, including ones in other folders. Apply the same change to each copy, keeping each copy's own Config. Then check every copy against the template node by node (parameters, positions, connections).

## Review checklist

When asked to review or audit a workflow against this convention, report each item as compliant or not, with node names:

1. Every node sits inside exactly one box, and every box has an `## <Section>` title.
2. In/Out NoOps exist and match the title. Trigger has only `Trigger Out`.
3. Only `Out → In` wires cross boxes.
4. In/Out nodes share one `y`, except that the spine rises 208 px after each loop (rule 3b). Boxes are left to right in execution order and do not overlap.
5. Every loop is named `Loop <What>`. Done goes up, loop goes down, and a `Continue Loop <What>` NoOp closes the iteration. Downstream nodes read the loop's done output.
6. Sticky colors follow the kind of section. Green is used only for Trigger.
7. There are no `$('Config')` / `$("Config")` references; they use `Config Out`.
8. There are no default node names.
9. Code nodes follow crazyskill.
