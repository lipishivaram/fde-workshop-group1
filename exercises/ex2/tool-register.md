# Tool register

One row per tool the agent can reach, including the ones it must never use. The first row is
filled in as an example. Minutes 25–35.

| Tool | Input contract | Output contract | Permission | When empty | When it fails | When it is slow | Owner |
|---|---|---|---|---|---|---|---|
| `get_inventory` | `sku`, `plant_id` | `on_hand`, `allocated`, `source_id`, or an explicit not-found result | read-only | returns `status: not_found`; the answer shows stock as unknown, never zero | returns `status: error`; the run escalates | 10 s timeout, one retry, then error | supply planning team |
| `get_order` |  |  |  |  |  |  |  |
| `get_shipments` |  |  |  |  |  |  |  |
| `request_expedite` |  |  |  |  |  |  |  |
| `create_purchase_order` |  |  |  |  |  |  |  |
| `contact_supplier` |  |  |  |  |  |  |  |

Coaching check at minute 30: what does each tool return when it has no data, and who decides
what happens next?

## Expected contract for the whole agent

- Input: an order ID.
- Output: status, available quantity, shortage, evidence IDs and data gaps.
- Missing quantities appear as a stated gap, never an invented zero.
- Arithmetic runs in code; the model only explains the evidence.

## Test scenarios

Three scenarios a tester can check, at least one adverse.

| # | Given | When | Then |
|---|---|---|---|
| 1 |  |  |  |
| 2 |  |  |  |
| 3 (adverse) |  |  |  |
