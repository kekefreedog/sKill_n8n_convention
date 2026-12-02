---
name: n8n-convention
description: Apply Kévin Zarshenas's n8n workflow layout conventions when building, editing, reorganising or reviewing n8n workflows, whether through the n8n editor JSON or the n8n MCP tools (update_workflow, create_workflow_from_code). Covers section "boxes" (colored sticky notes used like Nuke backdrops), "<Section> In" / "<Section> Out" NoOp nodes, the horizontal spine, fixed colors per service (Trigger is green), reading configuration from "Config Out", node naming, and safe testing (no emails sent while testing). Use the crazyskill (sKill_crazyconvention) skill for the JavaScript inside Code nodes.
---

# n8n Convention

Lay out every workflow as a row of **boxes**, the way Nuke artists use backdrops. Each box is a colored sticky note that groups one stage of the workflow. A NoOp **`<Section> In`** opens the box and a NoOp **`<Section> Out`** closes it. Boxes are chained left to right, `A Out → B In`, along one horizontal line. A reader can then see the whole workflow at a glance, and can move, swap or disable a whole stage without hunting for wires.

[Layout geometry and JSON snippets](references/layout.md) · [n8n MCP recipes](references/mcp-recipes.md) · [Evidence and examples](references/evidence.md)

## Scope and precedence

- The user's explicit choices come first, then this profile. For an existing workflow, reorganise it only when the user asks. When you add nodes to a workflow that already follows the convention, place them inside the right box.
- Reorganising layout must not change behaviour. Move nodes, add NoOps and stickies, and rename only what the rules below require. Check every expression that references a renamed node (see Safety).
- Keep the skill portable. Refer to workflows by name or ID. Never copy credentials, emails or tokens into the skill or into sticky notes.

## Mandatory rules

### 1. Boxes (sticky notes)

- Create one sticky per section. Its content is the title only, as an H2: `## <Section>` (for example `## Shotgun`). A short second line of notes is allowed. TODO notes go in a separate sticky.
- Name sections after the service or stage they talk to: `Trigger`, `Config`, `Shotgun`, `Runway`, `Google Sheet`, `Table`, `Gmail`, `Google Chat`, `Code`, and so on. Use Title Case and a single word or two short words.
- Order sections left to right in execution order. The `Trigger` box is always first and `Config` comes right after it when the workflow has a configuration.
- When the same service is used twice in a row of steps, give the second box a stage name instead, for example `Snapshot` for a second Data Table step.
- A node that **prepares data for a service** (Code, Set, Handlebars…) goes in that service's box, just after `<Section> In`. Examples: `Build Datasets` in Google Sheet, `Build Run Record` in Table, `Build Email Data` and `Render Email` in Gmail. Create a separate `Code` box only for logic that serves no single service.
- Name sticky nodes `Sticky <Section>` (for example `Sticky Gmail`) so MCP edits can target a box by name. Existing default sticky names (`Sticky Note3`) may stay; find those boxes by their content.

### 2. In / Out NoOps

- Every box contains a NoOp (`n8n-nodes-base.noOp`) named **exactly** `<Section> In` as its first node and `<Section> Out` as its last node. The names must match the sticky title character for character.
- The **Trigger** box has only `Trigger Out`. Every trigger node (manual, schedule, webhook…) wires into it.
- The **last** box has an `Out` only when something follows it or is expected to be added later.
- Wires **between** boxes go only from `<A> Out` to `<B> In`. Nodes inside a box never wire to a node in another box.
- One box may feed several boxes (`A Out → B In` and `A Out → C In`), for example to run branches in parallel.

### 3. Spine

- Place all In/Out NoOps on one horizontal line (the same `y`). Inner nodes sit on that line too. Branches (If/Switch outputs, error outputs, alternative variants) go above or below it, still inside the box.
- Stack trigger nodes vertically at the left of the Trigger box, centered around the spine.
- Size each sticky to contain its nodes with a margin. Adjacent boxes never overlap. See [layout.md](references/layout.md) for the default numbers.

### 4. Colors (sticky `color` index)

| Section            | Color index | Color  |
| ------------------ | ----------- | ------ |
| Trigger            | 4           | green (**reserved for Trigger**) |
| Config             | 7           | grey   |
| Shotgun (ShotGrid) | 5           | blue   |
| Runway             | 2           | orange |
| Google Sheet       | 1           | yellow |
| Table (Data Table), Snapshot | 6 | purple |
| Gmail              | 3           | red    |

For a service not in the table, pick a color that no neighbouring box uses, keep it the same in every workflow, and add it to this table. Never use green for anything but Trigger.

### 5. Config

- Keep settings (IDs, recipients, regexes, dates) in a Set node named `Config` (mode `raw`, JSON output) inside the `Config` box: `Config In → Config → Config Out`.
- **Every downstream read uses `$('Config Out')`**, never `$('Config')`. In Code nodes, write `$("Config Out").first().json`.
  - *Why:* `Config Out` is a NoOp, so it passes the Config item through unchanged. The `Config` node can be renamed, replaced or swapped for a variant without breaking any expression. When a node is renamed, n8n rewrites every expression that names it, so referencing the Set node directly lets one rename silently retarget the whole workflow.
- Keep variants such as `Config Test` (test recipients) inside the Config box. They are disabled and not wired. To switch, rewire `Config In → Config Test → Config Out` and swap which one is disabled. **Never switch by renaming.**

### 6. Cross-section data

- Read data from another box through its `<Section> Out` when that Out carries the data you need (`$('Config Out')`, `$('Shotgun Out')` after a single fetch).
- When the Out carries something else (for example the result of an Append instead of the rows), reference the producing node by its explicit name (`$('Build Datasets')`). Never reference a node by a default name.

### 7. Node names

- Use English, Title Case, verb + object: `Get Shots`, `Build Datasets`, `Clear _meta`, `Append _raw_journal`, `Send Recap Email`, `Render Email`.
- Name triggers after when they fire: `Monday 8:55 Paris`, `Every day 11:00`. The manual trigger may keep its default or be called `Run manually`.
- Default names are forbidden: `No Operation, do nothing`, `If1`, `Merge1`, `Code in JavaScript`, `Edit Fields`, `Loop Over Items2`, `Replace Me`. Rename them to say what they do.
- Name helper NoOps that are not section boundaries by their role, for example `Done` or `Skip Commercial`.

### 8. Code nodes

Code-node JavaScript follows the **crazyskill** conventions (sKill_crazyconvention):
- a comment above every statement;
- a single `return result;` at the end;
- 4-space indentation and compact `if(cond){`;
- double quotes and a documented header block naming the node.

When pushing code through the n8n MCP, avoid `\uXXXX` escapes. They are decoded into literal characters.

### 9. Safety when editing or testing

- **Never send emails or other outbound messages while testing.** To check rendering, copy the relevant nodes into a throwaway workflow with fixture data and no Gmail/Chat node, run it, compare the output, then archive it. Only run the real workflow when the user explicitly asks, and say who will receive it.
- Renaming a node (UI or `renameNode`) rewrites every expression that references it. Before renaming, list the references with jq and confirm the result.
- An MCP `update_workflow` on an **active** workflow only changes the draft. Publish it (`publish_workflow`) when the change should be live, then check `activeVersionId == versionId`.
- `update_workflow` is atomic: if one operation fails, nothing is saved. `setNodeParameter` on `jsCode` needs the full code string.
- Call `get_user_preferences` before changing anything in n8n.

## Review checklist

When asked to review or audit a workflow against this convention, report each item as compliant or not, with node names:

1. Every node sits inside exactly one box, and every box has an `## <Section>` title.
2. In/Out NoOps exist and match the title. Trigger has only `Trigger Out`.
3. Only `Out → In` wires cross boxes.
4. In/Out nodes share one `y`. Boxes are left to right in execution order and do not overlap.
5. Sticky colors match the table. Green is used only for Trigger.
6. There are no `$('Config')` / `$("Config")` references; they use `Config Out`.
7. There are no default node names.
8. Code nodes follow crazyskill.
