# Evidence and examples

Real workflows on the author's n8n instance that show the convention in practice. They are **examples only**: the rules in SKILL.md apply to every workflow, whatever its services. They are referenced by name and ID only.

## Follows the convention

- **POS - IA Tracker** (`Jq46FVQMEDreeofO`) is the reference layout:
  - boxes Trigger (4) → Config (7) → Shotgun (5) → Runway (2) → Google Sheet (1) → Table (6) → Gmail (3);
  - In/Out NoOps on spine `y = 1088`;
  - `Config Test` sits disabled above `Config`;
  - all reads go through `$('Config Out')`.
- **Template - IA Tracker** (`ArZHxnS1Q6M5xnyW`) is a copy of POS used to start new projects.
- **Runway - Flag Credentials** (`EtDNn5wnyWBJx1RQ`) is a small example: Trigger → Runway → Gmail, with an error-output branch inside the Runway box.
- **IA Tracker - Global Recap** (`mWWQCOnQmBvG3aPh`) was restructured with this skill. Its boxes are Trigger → Config → Table → Gmail → Snapshot; the Snapshot box is a second Data Table step, named by stage.

## Old style (anti-patterns)

**Rodeo FX - Setup New Project** (`UuSjgnOL6JcFpoiv`) uses the old style:
- default names (`No Operation, do nothing` … `No Operation, do nothing9`, `If1`, `Merge1`, `Code in JavaScript`, `Replace Me`);
- stickies with sentence titles and no In/Out;
- one NoOp fanning out to every branch.

Use it as the "before" example when explaining the convention. Do not reorganise it unless asked.

## Why `Config Out` and not `Config`

On 2 Dec 2026 the author renamed the `Config` node to `Config Test` in the UI to switch to test recipients. n8n rewrote all 15 `$('Config')` expressions to `$('Config Test')`, which was then disabled and disconnected, and the workflow failed with *"There is no connection back to the node 'Config Test'"*. Reading `$('Config Out')` makes that switch safe.
