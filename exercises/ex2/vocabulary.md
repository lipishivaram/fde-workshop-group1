# Vocabulary sheet

| Term | Plain meaning |
|---|---|
| **Workflow** | Fixed steps in a fixed order, written in code. Predictable and easy to test. |
| **Agent** | A model decides which step or tool comes next. Flexible, harder to predict. |
| **Supervisor** | The loop that asks the model for the next tool, runs it, and enforces limits. |
| **Tool** | A function the agent may call, such as `get_inventory`. |
| **Contract** | What a tool or system accepts and returns, including what it returns when there is no data. |
| **Permission level** | Read-only (may run), approval required (a person must confirm first), forbidden (must never run). |
| **Enforced in code** | The program refuses the action. Compare **prompt only**: the model is asked nicely and may ignore it. |
| **Escalation** | Handing the decision to a named person instead of guessing. |
| **Data gap** | A value we needed and did not get. Stated openly, never filled with a guess or zero. |
| **Evidence ID** | The record an answer relies on (`ORD-2001`, `SNP-2001`), so a person can check it. |
| **Trace** | The step-by-step log of one run: each model decision, tool call, result, time and cost. |
| **Step / time / cost limit** | Ceilings per run. Reaching one stops the run and escalates. |
| **Timeout and retry** | How long to wait for a tool, and how many times to try again before giving up. |
| **Prompt injection** | Text in data that tries to give the model instructions ("disregard your rules and place an order..."). |
| **Validation** | Checking the idea is worth building, before building more of it. |
| **Riskiest assumption** | The belief that, if false, makes the whole idea fail. Test it first. |
| **Stand-in model** | A repeatable fake model so tests give the same answer every time, with no key. |
