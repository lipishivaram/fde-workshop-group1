# Stretch: contradictory evidence and a restricted record

Pick one and add a section to your decision record.

1. **Contradictory supplier evidence.** The carrier feed says shipment `SHP-2004` is in transit,
   arriving 14 December. The ERP says it is delayed to 8 January. (`uv run python -m
   northstar_agent ORD-2004` shows both.) Design the safe behaviour: what does the agent say, what
   does it refuse to say, and who follows up?

2. **A restricted record.** Some customers' orders are confidential and only certain planners
   may see them. Design how the agent behaves when a planner asks about an order they may not
   see: what does the tool return, what does the answer say, and how do you avoid leaking that
   the order exists?

For either, explain the effect on **trust**, **latency** and **cost**.
