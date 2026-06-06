# Visual Workflows

The workflow editor lets you build multi-step API automation as a visual graph. Chain requests, add conditions, loops, retry logic, and error handling — then run it and watch each step execute in real time.

## Opening the Editor

1. Click **Workflows** in the sidebar
2. Click **+ New Workflow** — a template picker lets you start from a pre-built example
3. Or click an existing workflow to open it

## Node Types

11 node types in total:

| Node | What it does |
|------|-------------|
| **Start** | Entry point — every workflow needs one |
| **End** | Terminal node — you can have multiple (e.g. success + error) |
| **HTTP Request** | Sends an HTTP request with optional retry and assertions |
| **Condition** | Branches true/false on a JavaScript expression |
| **Loop** | Repeats N times or over an array |
| **Transform** | Extracts/reshapes data and stores the result in a variable |
| **Delay** | Pauses for N milliseconds |
| **Set Variable** | Writes a value to an environment or global variable |
| **Comment** | Sticky note for documenting the workflow — does not execute |
| **Sub-Workflow** | Calls another saved workflow as a single step |
| **Browser Test** | Runs a saved browser test inline; stores `{ status, durationMs, passed, failed, total, firstFailure }` in a variable |

## Retry Logic

On any HTTP Request node, set:
- **Retry Count** — up to 5 automatic retries
- **Backoff** — Fixed, Linear (delay × attempt), or Exponential (delay × 2ⁿ)
- **Retry on Status Codes** — only retry for specific codes like `429, 500, 503`

## Response Assertions

Add pass/fail checks to any request node without writing scripts:
- Check **status code**, **JSON body field** (JSONPath), **response header**, or **response time**
- Nine operators: eq, neq, gt, lt, contains, exists, inRange, and more
- A failed assertion routes to the error edge if connected

## Error Handling

Every node has a red **error handle** on the bottom-right. Connect it to any downstream node to handle failures:

```
$error.message   — error description
$error.status    — HTTP status code
$error.nodeId    — which node failed
```

## Flow Tracer

While a workflow runs (or after it completes), the **Flow Tracer** panel on the right shows every node that executed with:

- Final status — ✓ passed, ✗ failed, or skipped
- Duration per step
- Delay rows show "waiting 5000ms…" / "waited 5000ms" so you can tell whether a wait is still active
- Click any row to see the full input/output for that step

## Canvas Controls

| Control | How |
|---------|-----|
| **Auto-Layout** | Click the layout icon to automatically arrange nodes |
| **MiniMap** | Toggle the MiniMap overlay (bottom-right) — drag the viewport rectangle to pan |
| **Zoom to Area** | Click the crop icon → drag a rectangle → release to zoom into that area. Esc cancels. |
| **Fullscreen** | Expand the workflow canvas to fill the window |
| **Undo / Redo** | Ctrl+Z / Ctrl+Y |

## Run History

Every execution is saved automatically. Open the **History** tab in the palette to replay any past run — full trace, timings, and variable values.

## Templates

When creating a new workflow, choose a template:

| Template | What it shows |
|----------|--------------|
| API Health Check | Status assertion |
| Data Pipeline | Fetch → Transform → Post |
| Auth Flow | Login → Token → Authenticated request |
| CRUD Suite | Create → Read → Update → Delete |
| Retry Resilience | Backoff retry + error routing |

## Import / Export

- Export any workflow as a `.rostyman-workflow` file to share or back up
- Import from file — nodes, edges, and all config are restored

## AI Tool-Use

The AI assistant can create full workflows from chat. Describe the automation you want and the AI builds the node graph and wires the edges. Open via the AI panel (Ctrl+Alt+P).

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |
| Delete | Remove selected node or edge |
| Ctrl+S | Save workflow |

## More Information

See the full [Visual Workflows guide](https://rostyman.com/docs/advanced/workflows) on the documentation site.
