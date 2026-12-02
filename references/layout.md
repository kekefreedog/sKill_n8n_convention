# Layout geometry and snippets

These are default numbers, measured on **POS - IA Tracker**, the reference workflow. They are starting values, not exact requirements. What matters is the relationships: one spine, In at the left edge, Out at the right edge, and no overlapping boxes.

## Geometry

| What                         | Value                                                  |
| ---------------------------- | ------------------------------------------------------ |
| Spine `y`                    | any value, the same for every In/Out and main-line node (POS: `1088`) |
| Sticky top `y`               | spine − 272 (POS: 800–832)                              |
| Sticky height                | about 672 (656–720). Grow it when branches go above or below the spine |
| `<Section> In` `x`           | sticky `x` + 64 to 96                                  |
| `<Section> Out` `x`          | sticky `x` + width − 176 to 208                        |
| Step between inner nodes     | 224–304 on `x` (use 256 by default)                    |
| Gap between two boxes        | 176–400 (use 192 by default)                           |
| Branch rows                  | spine ± 160 (for example `Config Test` at spine − 160)  |
| Trigger nodes                | at sticky `x` + 128, stacked at spine − 128 and spine + 112 |

**Sticky width** = (Out `x` − In `x`) + about 272. For a box with *n* inner nodes, In → n × 256 → Out gives a width of about (n + 1) × 256 + 272.

n8n positions are the **top-left** of the node. Nodes are about 100 px wide, and NoOps are smaller.

## Sticky note

```json
{
    "parameters": {
        "content": "## Shotgun",
        "width": 1392,
        "height": 704,
        "color": 5
    },
    "type": "n8n-nodes-base.stickyNote",
    "typeVersion": 1,
    "position": [-1376, 816],
    "name": "Sticky Note2"
}
```

Sticky node names (`Sticky Note`, `Sticky Note1`, …) may stay default. Only their **content** is the box title.

## In / Out NoOps

```json
{ "parameters": {}, "type": "n8n-nodes-base.noOp", "typeVersion": 1, "position": [-1312, 1088], "name": "Shotgun In" }
{ "parameters": {}, "type": "n8n-nodes-base.noOp", "typeVersion": 1, "position": [-144, 1088], "name": "Shotgun Out" }
```

## Config

```json
{
    "parameters": {
        "mode": "raw",
        "jsonOutput": "{\n  \"sgProjectId\": 6517,\n  \"recapTo\": {\n    \"team\": \"team@example.com\"\n  }\n}",
        "options": {}
    },
    "type": "n8n-nodes-base.set",
    "typeVersion": 3.4,
    "position": [-2080, 1088],
    "name": "Config"
}
```

Read it downstream as:

- in an expression: `={{ $('Config Out').first().json.sgProjectId }}`;
- in a Code node: `const cfg = $("Config Out").first().json;`.

## Typical chain

```
[Trigger 4]          [Config 7]                       [Shotgun 5]                         [Gmail 3]
Manual ─┐
        ├─ Trigger Out ── Config In ─ Config ─ Config Out ── Shotgun In ─ Get Shots ─ Shotgun Out ── Gmail In ─ Send Email
Cron  ──┘                          (Config Test, disabled)
```
