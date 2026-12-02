# Layout geometry and snippets

These are default numbers for any workflow. They are starting values, not exact requirements. What matters is the relationships: one spine, In at the left edge, Out at the right edge, loops raise the spine, and no boxes overlap. The example coordinates use a spine at `y = 1088`.

## Geometry

| What                         | Value                                                  |
| ---------------------------- | ------------------------------------------------------ |
| Spine `y`                    | any value, the same for every In/Out and main-line node (example: `1088`) |
| Sticky top `y`               | spine − 272                                            |
| Sticky height                | about 672 (656–720). Grow it when branches go above or below the spine |
| `<Section> In` `x`           | sticky `x` + 64 to 96                                  |
| `<Section> Out` `x`          | sticky `x` + width − 176 to 208                        |
| Step between inner nodes     | 224–304 on `x` (use 256 by default)                    |
| Gap between two boxes        | 176–400 (use 192 by default)                           |
| Branch rows                  | spine ± 160 (for example a disabled `Config Test` at spine − 160) |
| Trigger nodes                | at sticky `x` + 128, stacked at spine − 128 and spine + 112 |

**Sticky width** = (Out `x` − In `x`) + about 272. For a box with *n* inner nodes, In → n × 256 → Out gives a width of about (n + 1) × 256 + 272.

n8n positions are the **top-left** of the node. Nodes are about 100 px wide, and NoOps are smaller.

## Loop geometry

Relative to the loop node `L` on spine `S`. The example values use `L = (1008, 1088)`.

| Node                              | Position                 | Example        |
| --------------------------------- | ------------------------ | -------------- |
| `Loop <What>` (L)                 | (L.x, S)                 | (1008, 1088)   |
| first **done** node               | (L.x + 528, S − 208)     | (1536, 880)    |
| next done nodes, then `<Section> Out` | +256 each, y = S − 208 | (1792, 880), (2048, 880) |
| first **loop** (inner) node       | (L.x + 528, S + 16)      | (1536, 1104)   |
| `Continue Loop <What>`            | (L.x + 976, S + 336)     | (1984, 1424)   |
| box sticky                        | top S − 416, height 1248 | y 672, h 1248  |
| following boxes                   | spine S − 208, sticky top spine − 256 | spine 880, stickies at about 624 |

## Sticky note

```json
{
    "parameters": {
        "content": "## HTTP",
        "width": 1040,
        "height": 672,
        "color": 5
    },
    "type": "n8n-nodes-base.stickyNote",
    "typeVersion": 1,
    "position": [-1376, 816],
    "name": "Sticky HTTP"
}
```

Only the sticky's **content** is the box title. Prefer `Sticky <Section>` as the node name. Default names (`Sticky Note3`) may stay on older workflows.

## In / Out NoOps

```json
{ "parameters": {}, "type": "n8n-nodes-base.noOp", "typeVersion": 1, "position": [-1312, 1088], "name": "HTTP In" }
{ "parameters": {}, "type": "n8n-nodes-base.noOp", "typeVersion": 1, "position": [-496, 1088], "name": "HTTP Out" }
```

## Config

```json
{
    "parameters": {
        "mode": "raw",
        "jsonOutput": "{\n  \"apiBaseUrl\": \"https://api.example.com\",\n  \"spreadsheetId\": \"SET_SHEET_ID\",\n  \"notifyTo\": {\n    \"Team\": \"team@example.com\"\n  }\n}",
        "options": {}
    },
    "type": "n8n-nodes-base.set",
    "typeVersion": 3.4,
    "position": [-2080, 1088],
    "name": "Config"
}
```

Read it downstream as:

- in an expression: `={{ $('Config Out').first().json.spreadsheetId }}`;
- in a Code node: `const cfg = $("Config Out").first().json;`.

## Typical chain

```
[Trigger 4]          [Config 7]                       [HTTP 5]                            [Google Sheet 1]                         [Slack 3]
Manual ─┐
        ├─ Trigger Out ── Config In ─ Config ─ Config Out ── HTTP In ─ Get Orders ─ HTTP Out ── Google Sheet In ─ Build Rows ─ Append Rows ─ Google Sheet Out ── Slack In ─ Notify Team
Cron  ──┘                          (Config Test, disabled)
```
