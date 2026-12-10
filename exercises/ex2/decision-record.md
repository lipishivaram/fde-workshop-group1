# Decision record: workflow or agent

Status: proposed · Date: 2026-12-10 · Pull request: not yet opened

## Context

A planner needs an evidence-backed answer for one order in under a minute. Engineering allows read-only calls only, wants every call visible, and requires a person before any action. Operations needs a wrong 7 a.m. answer to be traceable to an owner who can switch the system off. The input is always an order ID, and the evidence is always the order, the inventory snapshot, and the shipments.

## Decision

We will use: **fixed workflow**.

## Who does each step

| Step | Deterministic code | Language model | Person | Why |
|---|---|---|---|---|
| Find the order | yes | | | `get_order` looks up one ID and returns the record or `not_found`. |
| Read inventory | yes | | | `get_inventory` returns the snapshot or `not_found`. A missing row stays a gap. |
| Read shipments | yes | | | `get_shipments` returns the carrier and ERP records, or an empty list. |
| Calculate available and shortage | yes | | | `calc.py` computes available and shortage. The model never does the arithmetic. |
| Decide whether evidence conflicts | yes | | | Two records for the same shipment with a different status or ETA are a conflict. That rule is in code. |
| Write the explanation | | yes | | One call turns the computed facts, evidence IDs, gaps, and conflicts into plain language. |
| Decide what to do about a shortage | | | yes | Buying stock, contacting a supplier, and expediting stay with a planner. Those actions are forbidden or need approval. |

## Rejected alternative

We rejected the autonomous multi-agent system. This slice does not need an orchestrator, specialist agents, or a discussion. The steps do not change from order to order, and there is no tool that contacts a supplier. Several model calls would make time and cost vary, which fights the one-minute bar and makes a wrong answer harder to explain.

The single supervisor already in `northstar_agent/supervisor.py` is also more than this slice needs. Letting the model pick the next tool from a list can repeat a call or skip one. A fixed order of the three reads, then code, then one explanation, is enough.

## Operating limits (minutes 35–45)

These match the limits already enforced by `Limits` in `northstar_agent/supervisor.py`. A fixed run uses three reads and one explanation, so it fits inside them. Twenty seconds is inside the one-minute bar.

| Limit | Value per run | What happens when it is reached |
|---|---|---|
| Steps | 8 | The run stops, status becomes `escalated`, and a planner gets the partial evidence. |
| Time | 20 seconds | The run stops and escalates the same way. |
| Cost | $0.05 | The run stops and escalates the same way. |

Model size per step (small / medium / large, and why):

Small, and only for the explanation. The lookups and the arithmetic are code, so they have no model. The model paraphrases facts that are already computed. A larger model would add time and cost without changing the numbers.

Trace fields we need to diagnose a failure:

`run_id`, `seq`, `kind`, `order_id`, tool name, arguments, permission, status, attempts, `latency_ms`, `elapsed_ms`, `total_cost_usd`, the tool result, `data_gaps`, `conflicts`, `escalation_reason`, which limit was breached, and the app, prompt, model, and tools versions.

## Human escalation

The agent hands over to a planner when:

- the order is not found, or inventory is missing
- shipment records for the same shipment disagree
- a step, time, or cost limit is reached
- the answer shows a shortage, because the next action would change an order, contact a supplier, or buy stock

## Consequences

Tests get easier, because each run takes the same steps and the numbers come from code. Adding a new kind of evidence gets harder, because it needs a change to the workflow rather than a new agent. We will watch time per order against one minute, whether planners still open the three systems, and how often a run escalates on a gap, a conflict, or a limit.

## 60-second defence outline

1. The user and the problem: A planner spends about two hours each morning comparing orders, inventory, and shipments. The outcome we are validating is an evidence-backed explanation of one order in under one minute.
2. What we chose and what we rejected: A fixed workflow of three reads, arithmetic in code, and one small model call for the explanation. We rejected a multi-agent system, and we do not need the model to choose the tools.
3. The biggest risk and how it is contained: A planner may still redo the three-system check. The run is read-only, every call is traced, missing numbers stay missing, and a shortage, a conflict, or a limit goes to a planner.
4. What would make us change our mind: Planners still open the three systems, or the explanation takes a minute or longer on one known order. A new question whose evidence is not in these three tools would be a reason to revisit a supervisor, not a reason to start with several agents.
