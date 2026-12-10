# Validation note

Fill every line. One or two sentences each. Minutes 5–15.

| Item | Our answer |
|---|---|
| **Outcome we are validating** (one) | A planner gets an evidence-backed explanation of why one order is at risk in under one minute. |
| **User** (role, not a name) | A planner who each morning decides which customer orders will ship late and why. |
| **Pain** (what it costs them today) | Planners piece the answer together from the order system, the inventory snapshot, and the carrier feed. By the time they know, the customer has often already called. |
| **Current baseline** (how long or how often, today, with a number) | That side-by-side check takes about two hours every morning. The bar from planning is under one minute per order; if it is slower than looking it up themselves, nobody will use it. |
| **Value hypothesis** ("If we ..., then ... will ..., measured by ...") | If we give a planner a read-only explanation for one order, with available quantity, shortage, evidence IDs, and stated data gaps computed in code, then the planner will reach a usable answer in under one minute, measured by the time from order ID to an explanation they accept without reopening the three systems. |
| **Riskiest assumption** (if this is false, the whole idea fails) | Planners will trust that explanation enough to stop redoing the three-system check. If they still open all three systems, the time is not saved. |
| **Validation method** (cheapest test of that assumption, before building more) | Before building more, take one known order such as ORD-2001, hand a planner only the read-only explanation, and time whether they accept it without opening the order system, inventory snapshot, and carrier feed. |
| **Evidence that would make us stop** | The planner still opens those three systems, or takes a minute or longer, on that single order. That misses the bar that if it is not faster than looking it up themselves, nobody will use it. |

Coaching check at minute 10: does the claimed value relate to the user's actual problem?
