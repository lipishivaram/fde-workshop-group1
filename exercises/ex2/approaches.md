# Two candidate approaches

## A. Fixed workflow

```
order ID -> look up order -> look up inventory -> look up shipments
         -> calculate available and shortage (code) -> language model writes the explanation
```

- Same steps every time, in the same order.
- One model call, at the end, to turn computed facts into a plain-language explanation.
- Easy to test: each step has a known input and output.
- Cannot adapt if a new kind of evidence is needed.

## B. Autonomous multi-agent system

```
planner question -> orchestrator agent -> decides which specialist agents to call
                 -> inventory agent, logistics agent, supplier agent, each with its own tools
                 -> agents discuss, then the orchestrator writes the answer
```

- The model chooses which agents and tools to use, and in what order.
- Several model calls per question; cost and time vary per run.
- Can handle questions nobody planned for.
- Harder to test and to explain why it did what it did.

## What the current repository does

`northstar_agent/supervisor.py` is in between: one supervisor where a model picks the next tool
from a fixed, small tool list, under step, time and cost limits. Your decision record should say
whether that is the right shape, or whether a plain workflow (A) is enough.
