Epoch and node name: epoch 10, ext-05 (ANODE.TEAM), term 2.

Public pool address: -1:6a3f18c2558b314782a72df238fedb0c51513893a1e6f28a58de9e3c7c713058

Election ID and observed UTC interval: Election 1797984000 ran from 2026-12-22 12:00 to 22:00 UTC. Term 2 ran from 2026-12-23 00:00 UTC to 2026-12-24 00:00 UTC.

Pre-election head, wallet balance, free disk, memory and restarts: Before Election 2, on Dec 22 at 09:05:03 UTC, masterchain head 263799, 3.35 TiB free, validator RSS 1.73 GiB, validator active with NRestarts=0. The operator wallet balance was not sampled at that time. Before Election 3, on Dec 23 at 07:12:12 UTC, masterchain head 386581, operator wallet 7.506848201 TOS, 3.4 TiB free, validator MemoryCurrent 60737990656 bytes, NRestarts=0, both services active.

Stake acceptance (result and public receipt or coordinator reference): PASS. The Dec 22 12:48:41 UTC elections log showed 10002.1788215 TOS in the Elector for election 1797984000. The Elector acknowledgement reached the pool on Dec 22 at 12:00:01 UTC, LT 318537000011, tx QDM0v+QTap1KRjAaIUdyV7OJzH69pKJHlxb0FHk0Mws=.

Handover (result, key-block ID, active term and membership): PASS. Term 2 began at 2026-12-23 00:00 UTC with 16 validators and masterchain key block 342578, as recorded in the accepted [ext-01 R2 report](https://github.com/tosnetwork/testnet-reports/blob/main/epoch10/ext-01/ext-01-R2-report.md). The [official TOSCAN export](https://testnet-explorer.tos.network/data/validators-uptime.v1.json) lists ext-05 as elected in the handover sample and reports 7 of 7 signed samples for term 2.

Previous stake recovery (result and receipt, if due): PASS. The Elector returned 10677.908967004 TOS for term 1 to the ext-05 pool on Dec 23 at 12:00:02 UTC, LT 519825000007, tx NKgUurDBPFiF8HTHQifPqhodbLpolNQlcn/pCAG2ul8=, masterchain block 415097.

Read check (UTC, successes/20, median/p95, first and last heads): PASS. On Dec 23 starting from the 07:12:12 UTC host snapshot, 20/20 successful local RPC reads, median 0.89 ms, p95 1.18 ms. Masterchain head advanced from 386581 to 386614 without backward movement.

Coordinated load window (if any, host observations before and after): NOT RUN. No coordinated load-window measurements were captured for this report.

Incident or unresolved item: BeeHive showed 0 of 60 sampled certificates with an ext-05 signature around 16:00 UTC. The local consensus log recorded signatures on both chains at 16:10 UTC and 16:15 UTC, and the official 16:00 UTC sample was later marked signed. Both services were active at the follow-up, the validator had zero restarts, and the head advanced from 442863 to 442872. A separate 10-second disk sample at 07:54 UTC showed md0 write await of 0.57–0.98 ms.

Clock (check-clock.py line and its UTC time): Dec 23 07:12:12 UTC. clock ok: ntpd with 1 selected source, offset +0.014 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes
