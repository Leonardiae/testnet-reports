Epoch and node name: epoch 10, ext-04 (UTSA)

Public pool address: -1:627a431e919ead2cf2ffeff88135c5134e01267012b856a68490fec328eae60e

Election ID and observed UTC interval: 1798329600; election window 2026-12-26 12:00–22:00 UTC. Term 6: 2026-12-27 00:00 UTC to 2026-12-28 00:00 UTC. Observed through 2026-12-27 06:16 UTC.

Pre-election head, wallet balance, free disk, memory and restarts: 2026-12-26 11:10:01 UTC; masterchain head 898836; operator wallet 13.15035732 TOS; pool balance 2228.619327553 TOS; free disk 3.2 TiB; available memory 86 GiB; NRestarts 0/0.

Stake acceptance: PASS — stake of 10002.1788215 TOS confirmed in the Elector at 12:01:55 UTC and again at 21:59:55 UTC before election closure.

Handover: PASS (local observation) — masterchain advanced normally across the Term 6 handover. Both services remained active during the transition. Exact key-block ID and ext-04 membership await independent confirmation. Term 5 membership was confirmed in PR #201 at key block 822732.

Previous stake recovery: Recovery request for 10781.400155313 TOS sent at 12:00:35 UTC on December 26. The subsequent pool balance increase and successful Election 6 stake submission are consistent with successful recovery. Exact on-chain receipt and credited amount await confirmation.

Read check: PASS

- PRE, 2026-12-26 23:55:00–23:55:19 UTC: 20/20 successful reads; median 0.7 ms, p95 3.6 ms; head 989338 → 989379.
- POST, 2026-12-27 00:05:00–00:05:19 UTC: 20/20 successful reads; median 0.7 ms, p95 1.9 ms; head 990605 → 990645.
- No backward head movement observed.

Coordinated load window: NOT RUN — no coordinated load window observed.

Incident or unresolved item: No unplanned service restarts or current synchronization issues observed. UDP error counters remained unchanged.

Coordinated node upgrade: PASS

- Commit: 68fd7a20b78e04cfbdbc01c657b53f4cb23d5945.
- Validator resumed: 2026-12-27 05:46:52 UTC.
- Elections resumed: 2026-12-27 05:47:14 UTC.
- UPGRADE OK: 2026-12-27 05:47:29 UTC.
- Custody verified; both services active.
- Coordinator confirmed the new build on-chain at 05:56 UTC in issue #148.
- Metrics endpoint adjustment to port 19100 was approved by the coordinator. All upgrade safety checks were preserved.
- tosctl remains unchanged at commit 36126bf18bffe93ff892749833298bb172984bf2.

Clock: 2026-12-27 06:16:28 UTC — clock ok: ntpd with 1 selected source, offset -0.227 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes.

Additional observations:

- Masterchain head: 1035348.
- Masterchain head age: 0.957 seconds.
- Operator wallet: 11.698543018 TOS.
- Staking pool: 3009.198612723 TOS.
- Validator database: 57 GiB.
- Free disk: 3.1 TiB.
- Available memory: 84 GiB.
- CPU busy: 17.8%; I/O wait: 2.8%.
- Post-upgrade network failures: 4; refusal answers: 0. Process counters restarted following the coordinated upgrade.
- Both services active, NRestarts 0/0 since the planned upgrade.

UTSA will keep both services running until the official Epoch 10 closing announcement. Thank you to the TOS team for the coordination and the opportunity to participate in both testnet epochs.
