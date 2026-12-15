# OrderFlowTraderAGI (OFTAGI)

OrderFlowTraderAGI (OFTAGI) is a Glass Box futures trade-planning application for ES, NQ, RTY, and CL. It designs structured trade tickets showing entry, targets, and invalidation before any order is placed.

If you cannot see why a trade exists, you do not take it. `NO_TRADE` is a core design outcome, not an error.

## Current Status

- **Stage:** Paper / simulated testing only (no live-money execution).
- **Intellectual Property:** Patent pending.
- **Disclosures:** No profitability claims and no P&L numbers are published here.

## Concept Architecture

1. **Chart In:** Market structure and order-flow chart snapshots enter the pipeline.
2. **Multi-Pass Ticket Generation:** Specialized analytical passes evaluate context, structure, and invalidation with explicit `NO_TRADE` abstention gates.
3. **Independent Execution Runtime:** A separate execution runtime handles simulated order placement, bracket protection, and an active trade-management loop.
4. **Full Evidence Record:** Every decision, including `NO_TRADE` days, is logged with its supporting evidence for post-session audit.

## Engineering Proof Points

- Custom C# execution bridge built from scratch where no public API or reference examples existed.
- 41 commits in a 4.5-day sprint (8,279 lines added, 5,871 lines standing).
- 128 automated test cases covering execution boundaries, protection invariants, and replay checks.
- Fail-closed protection design across every execution and state-transition boundary.
- Built by a solo founder directing AI agents through a custom agent loop hub.

## Screenshots

<img width="3440" height="1248" alt="image" src="https://github.com/user-attachments/assets/4694c089-5b97-44fe-9c90-8ceebc3cf2e5" />

### App Ticket View & Terminal View (`NO_TRADE` Output)

<img width="2613" height="988" alt="image" src="https://github.com/user-attachments/assets/cfd2d5de-b585-420c-8a35-5b08a883d1f1" />

### Terminal View (Multi-Pass Signal Analysis)

<img width="3440" height="1235" alt="image" src="https://github.com/user-attachments/assets/22b0ff36-2465-4ae3-98c3-05f2502f0482" />

## Links

- Website: [orderflowtraderagi.com](https://orderflowtraderagi.com/?utm_source=github&utm_medium=referral&utm_campaign=launch_updates&utm_content=showcase)
- Engineering Log: [TradingHouseSystems/agent-build-journal](https://github.com/TradingHouseSystems/agent-build-journal)

---

Copyright (c) 2026 OrderFlowTraderAGI / Lee Simon. All rights reserved.
