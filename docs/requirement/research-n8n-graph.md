# n8n graph and loops: research notes

Researched 9 Dec 2026 (2569) for DEC-24 and Q-01. Done by the researcher agent on Haiku 5.5; raw notes, English. Sections marked "not verified" were not checked.


n8n runs a workflow as a graph of nodes with typed connections. Items flow between nodes, and each node can run several times. Loops come from two places: the Loop Over Items node, or a manual back-edge plus an IF. Cycles are allowed in the connections graph, and the engine's only general guard against runaway loops is an "endless loop" check. Several things I wanted to verify did not load (details below), so treat those as open.

## 1. Data model

- **Workflow JSON:** `connections` is keyed by source node name. Each node's entry has a list of outputs, and each output is a list of `{node, type, index}` objects, where `node` is the destination, `type` is the connection type, and `index` is the input slot on the destination. The source file lists `IConnections`, `INodeConnections`, `IConnection`, and `NodeInputConnections`. The source's own comments say the inner map is keyed by input name, which I read as the connection type (for example `main`). I did not verify that against a real export. The `ai_*` types (for example `ai_tool`) are in the same `NodeConnectionType` union. I did not get a source excerpt that lists them.
- **Multiple outputs:** An output index selects which output array the connection comes from. IF has true and false outputs. Switch has N outputs. Loop Over Items has `done` at index 0 and `loop` at index 1.
- **Multiple inputs (Merge):** Append waits for all inputs. Choose Branch waits until its inputs are available. The docs say little about waiting for Combine by Position, Combine by Matching Fields, or SQL Query. The Merge docs describe the node as combining "data from multiple streams, once data all streams is available."
- **Cycles:** The graph model allows them. Loop Over Items is documented with its output wired back into its own input, and the manual-loop docs describe connecting a node's output back to an earlier node. I found no rule that forbids back-edges.

## 2. Execution engine

- **Order:** Pre-1.0 n8n ran the first node branch, then the second, and so on. The docs say that from 1.0 on, it "completes one branch before another," with branches ordered by canvas position (top first, then left). The source confirms `executionOrder` v1 is the only non-legacy value. `isLegacyExecutionOrder()` returns true for anything else. v1 changes how nodes are enqueued (`unshift` instead of `push`), how outputs are sorted, and how required inputs are handled.
- **Stack:** `workflow-execute.ts` seeds `nodeExecutionStack` with a start node. `popExecutionStack()` takes from the front. Nodes are re-queued with `unshift`, which is how the engine handles errors and waiting nodes.
- **Multi-input waiting:** Incoming data is stored per input index in `executionData.waitingExecution[node][runIndex]`. When every input slot is filled, the node moves to the stack and the waiting entry is removed. If the stack empties while a node is still waiting, `addWaitingNodeToEmptyStack()` promotes the first one that can run.
- **Items:** Most nodes run once per item. Execute Once processes only the first item. Code and Execute Workflow in "Run Once for All Items" mode take the whole array.
- **runIndex:** `computeRunIndex()` uses `executionData.runIndex` if the engine sets it. Otherwise it returns the count of prior `runData[nodeName]` entries, or 0. So each run of a node gets its own index.
- **Termination and guards:** There is no general max-iteration cap in `workflow-execute.ts`. If the same `node:runIndex` repeats after a skipped run, the engine throws `UserError` with "Stopped execution because it seems to be in an endless loop." Timeouts are enforced separately in `shouldStopExecuting()`. The Loop Over Items docs say that if the termination condition never matches, "your workflow execution will get stuck in an infinite loop."

## 3. Loop patterns

- **Loop Over Items (v3):** Outputs are `done` (index 0) and `loop` (index 1). It keeps the original items, emits `batchSize` items per run on `loop`, and emits the accumulated results on `done` when no items remain. The docs say the node "stops executing after all the incoming items get divided into batches," so no IF is needed for it. Context helpers are `$("Loop Over Items").context["noItemsLeft"]` and `...["currentRunIndex"]`. The source also has a `reset` option, used for paginated APIs.
- **Manual loop:** Wire an output back to an earlier node and add an IF to stop. No built-in exit is enforced here.
- **Execute Once:** Processes only the first item. The docs do not describe it as a loop tool.
- **Sub-workflows:** Execute Workflow sends all items in one execution. The older "once for each item" mode was removed in n8n 3.0. To run per item, put Loop Over Items before the node. "Wait for Sub-Workflow Completion" controls whether the parent waits.
- **Wait node:** Used with batching to slow requests. I did not fetch its docs.
- **Errors:** The Error Trigger starts an error workflow, set under Workflow Settings. The Stop and Error node forces a failure. The docs I fetched did not cover per-node "Continue using error output" or "Retry On Fail." My fetch of the node-settings page returned 404. I could not verify those settings from docs.

## 4. Editor UX

Not verified. The partial-execution and node-settings pages returned 404, and I did not get docs on back-edge drawing, run-count badges, or the run selector. Do not rely on any of these for design without checking the docs or the UI.

## 5. Agent comparisons

- **LangGraph:** Cycles are normal. Conditional edges route control flow. State uses reducers. `Send` fans out per item. The default `recursion_limit` is 10,007 from v1.1.4 (10,000 in v1.0.6 through v1.1.3). Exceeding it raises `GraphRecursionError`. Do not mix static edges and dynamic routing from one node, or both paths run.
- **n8n AI Agent:** Tools attach as sub-nodes, and at least one is required. The agent chooses which tool to call. I could not verify its loop mechanics, max-iteration option, or the `ai_tool` details. The page I found is under `cluster-nodes/root-nodes`.
- **React Flow:** Custom edges are supported through `EdgeProps` and `EdgeTypes`. Path helpers include `getBezierPath`, `getSmoothStepPath`, and `getStraightPath`. The types page does not discuss cycles. It lists a "Preventing Cycles" example, which suggests cycles are allowed by default. That is an inference.

## 6. Recommendations (for your CLI-agent editor)

Inferences, based on the above and on the fact that agent CLIs are slow and costly:

- **Control nodes:** Start with four: `Branch` (IF/Switch), `Loop` (bounded, with `maxIterations` and a `done` output), `Join` (waits for named inputs), and `Agent` (one CLI call). Add more only when a real workflow needs them.
- **Graph model:** Keep n8n's shape: nodes, typed edges with output and input indices, and a per-node `runIndex`. Store each run as its own record keyed by `(nodeId, runIndex)`.
- **Semantics:** Run branches in canvas order. Use a join that waits for all inputs. Enforce a hard `maxIterations` on every loop and a global step budget, and fail with an error in the style of n8n's endless-loop check.
- **Live view:** Emit an event per run start and finish, so the UI can show each iteration as it happens. Cache CLI results by input hash so reruns don't pay the cost again.

## Gaps

- Editor UX (back-edge drawing, run badges, run selector, pinned data, partial execution).
- Node settings (Retry On Fail, Continue on error output).
- AI Agent loop internals.
- Wait node docs.
- React Flow cycle behavior.
- A real workflow JSON export to confirm the connections shape.


## Sources

- https://docs.n8n.io/flow-logic/looping/
- https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.splitinbatches/
- https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.merge/
- https://docs.n8n.io/flow-logic/error-handling/
- https://docs.n8n.io/flow-logic/execution-order/
- https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.executeworkflow/
- https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/
- https://github.com/n8n-io/n8n/blob/master/packages/workflow/src/interfaces.ts
- https://github.com/n8n-io/n8n/blob/master/packages/core/src/execution-engine/workflow-execute.ts
- https://raw.githubusercontent.com/n8n-io/n8n/master/packages/core/src/execution-engine/workflow-execute.ts
- https://raw.githubusercontent.com/n8n-io/n8n/master/packages/nodes-base/nodes/SplitInBatches/v3/SplitInBatchesV3.node.ts
- https://docs.langchain.com/oss/python/langgraph/graph-api
- https://reactflow.dev/api-reference/types
