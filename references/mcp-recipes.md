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
- Do not `execute_workflow` a workflow that sends email or messages. To test rendering, use a throwaway workflow (fixture Code node → node under test, no Gmail), run it, compare the output, then `archive_workflow` it.

## Gotchas

- `update_workflow` is atomic: one failing operation cancels the whole batch.
- `renameNode` rewrites every expression that references the old name, exactly like a rename in the UI.
- Setting `errorWorkflow` fails if the target workflow is not enabled for MCP.
- `\uXXXX` escapes in pushed `jsCode` get decoded into literal characters. Write the characters directly or use `String.fromCharCode`.
