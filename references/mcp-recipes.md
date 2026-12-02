# n8n MCP recipes

These recipes use the official n8n MCP server: `get_workflow_details`, `update_workflow`, `validate_workflow`, `publish_workflow` and `execute_workflow`. Call `get_user_preferences` first.

## 0. Read the workflow

`get_workflow_details` on a large workflow is written to a file. Query that file with jq instead of reading it whole:

```bash
F=<saved file>
# nodes sorted left → right
jq -r '.workflow.nodes[]|"\(.position[0])\t\(.position[1])\t\(.type|split(".")[1])\t\(.name)"' "$F" | sort -n
# stickies (boxes)
jq -r '.workflow.nodes[]|select(.type=="n8n-nodes-base.stickyNote")|"\(.name) \(.position) w=\(.parameters.width) h=\(.parameters.height) color=\(.parameters.color) \(.parameters.content|split("\n")[0])"' "$F"
# wires
jq -c '.workflow.connections|to_entries[]|{from:.key,to:[.value.main[][]?.node]}' "$F"
# nodes that reference Config directly
jq -r '.workflow.nodes[]|select(.name!="Config Test")|select(tostring|test("\\$\\([\\x27\\\\\"]+Config[\\x27\\\\\"]+\\)"))|.name' "$F"
```

## 1. Wrap an existing chain into a box

For a chain `X → A → B → Y` where `A → B` becomes the box `Section`, send one atomic `update_workflow`:

1. `addNode` the sticky (`## Section`, color from the table, sized per layout.md).
2. `addNode` `Section In` and `Section Out` (NoOps) on the spine.
3. `removeConnection` X → A and B → Y.
4. `addConnection` X(or previous `… Out`) → `Section In`, `Section In` → A, B → `Section Out`, and `Section Out` → next `… In`.
5. `setNodePosition` for A and B so they sit between In and Out on the spine, then shift the following boxes right when needed.

Give every node and sticky a position in the same call. Leaving nodes at `[0,0]` breaks the layout.

## 2. Repoint references to `Config Out`

1. List the nodes with jq (step 0).
2. For each parameter that contains `$('Config')` or `$("Config")`, get the current value with jq. Replace exactly those tokens with `$('Config Out')` / `$("Config Out")` and push the full new value with `setNodeParameter` (path for example `/jsCode`, `/sendTo`, `/options/ccList`, `/documentId/value`).
3. Never touch `Config Test` or other variants.
4. Afterwards, rerun the jq check. It must print nothing.

Use a script to build the operations JSON, then pass it to `update_workflow`. Do not retype long Code-node bodies by hand.

## 3. Add a section between two boxes

1. Shift every node and sticky to the right of the insertion point by (new box width + gap) with `setNodePosition`.
2. Add the sticky, In, Out and inner nodes.
3. `removeConnection A Out → B In`, then `addConnection A Out → New In` and `New Out → B In`.

## 4. Switch Config ↔ Config Test

Rewire instead of renaming:

- `removeConnection Config In → Config` and `Config → Config Out`;
- `addConnection Config In → Config Test` and `Config Test → Config Out`;
- `setNodeDisabled Config Test false`, then `setNodeDisabled Config true`.

## 5. Verify, publish, never send

- Run `validate_workflow` (on SDK code) or check `validationWarnings` returned by `update_workflow`. Warnings marked `[pre-existing]` are not caused by the change. The `TOP_LEVEL_ITEMS_OVER_CEILING` grouping warning is expected with this convention, because stickies are used instead of n8n node groups.
- Re-read with jq to confirm:
  - every box has In/Out on one `y`;
  - only `Out → In` wires cross boxes;
  - there are no `$('Config')` references left;
  - Code nodes are identical to the local files (`jq -j ... | diff - file`).
- If the workflow is active, run `publish_workflow`, then check `activeVersionId == versionId`.
- Do not `execute_workflow` a workflow that sends email or messages. To test rendering, use a throwaway workflow (fixture Code node → node under test, no sending node), run it, compare the output, then `archive_workflow` it.

## Gotchas

- **Loops.** For a Loop Over Items (`splitInBatches` v3), output **0 is done** and output **1 is loop**.
  - Wire `loop (sourceIndex 1) → inner node(s) → Continue Loop X (NoOp) → Loop X`, and `done (sourceIndex 0) → next node`.
  - Place nodes as described in SKILL.md rule 3b: done up at S−208, loop down, Continue at (L.x+976, S+336).
  - Downstream, read the accumulated items from the loop's done output with `$('Loop X').all(0)`. `$('<inner node>').all()` returns only the **last** iteration.
  - An inner node that must run once per item needs `executeOnce` **off**.
  - Easiest way to apply the layout to a sibling workflow: copy the positions node by node, by name, from the reference workflow (match stickies by their `## title`).

- `update_workflow` is atomic: one failing operation cancels the whole batch.
- `renameNode` rewrites every expression that references the old name, exactly like a rename in the UI.
- Setting `errorWorkflow` fails if the target workflow is not enabled for MCP.
- `\uXXXX` escapes in pushed `jsCode` get decoded into literal characters. Write the characters directly or use `String.fromCharCode`.

## Bulk-patch large Code nodes across many copies

`update_workflow` has no string-replace op, so changing a few lines in a 20k-character Code node across many copies would mean resending the whole body to each one. Instead:

1. Patch one workflow locally first. Apply the replacements to its `get_workflow_details` JSON with a script, and make every anchor throw if it is missing.
2. Create a throwaway workflow: Manual trigger → `List Targets` (Code: one item per workflow id) → `Get Workflow` (n8n node, workflow/get) → `Patch` (Code, run once for each item, the same replacements) → `Update Workflow` (n8n node, workflow/update, `workflowObject = {{ JSON.stringify($json.workflowObject) }}`, with `{name, nodes, connections, settings}` and only the settings keys the public API accepts).
3. Run it on one target, deep-compare that target with the expected result (canonical key order), then run it on the rest and compare again.
4. Archive the helper. A public-API update on an active workflow republishes it, so check `activeVersionId == versionId`.

The helper must never contain a node that sends anything.
