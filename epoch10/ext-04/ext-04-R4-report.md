Epoch and node name: epoch 10, ext-04 (UTSA)

Public pool address: -1:627a431e919ead2cf2ffeff88135c5134e01267012b856a68490fec328eae60e

Election ID and observed UTC interval: 1798156800; election window 2026-12-24 12:00–22:00 UTC; Term 4 scheduled for 2026-12-25 00:00 UTC to 2026-12-26 00:00 UTC. Observed through 2026-12-25 07:47 UTC.

Pre-election head, wallet balance, free disk, memory and restarts: 2026-12-24 11:10:01 UTC; masterchain head 571884; operator wallet 6.054190829 TOS; pool balance 686.86674426 TOS; free disk 3.2 TiB; available memory 97 GiB; NRestarts 0/0.

Stake acceptance (result and public receipt or coordinator reference): PASS — 10002.1788215 TOS confirmed in the Elector for election 1798156800, including at 21:59:55 UTC on December 24 before election closure.

Handover (result, key-block ID, active term and membership): PENDING — masterchain advanced normally across the Term 4 handover. Both services remained active with zero restarts. Exact key-block ID and ext-04 membership await independent confirmation. Term 3 membership was confirmed by the coordinator in PR #184 at key block 495825.

Previous stake recovery (result and receipt, if due): PENDING — successful Election 4 stake acceptance and an increase in pool balance from 686.86674426 to 1444.37148782 TOS are consistent with Term 2 stake recovery. The recovery transaction and exact amount were not captured in the available logs.

Read check (UTC, successes/20, median/p95, first and last heads): PASS — PRE 2026-12-24 23:55:00–23:55:19 UTC: 20/20, 0.9/2.0 ms, 657596 to 657632. POST 2026-12-25 00:05:00–00:05:19 UTC: 20/20, 0.7/1.2 ms, 658736 to 658774. No backward head movement.

Coordinated load window (if any, host observations before and after): NOT RUN — no coordinated load window observed.

Incident or unresolved item: No unplanned service restarts or current synchronization issues observed. Cumulative block-download network failures increased from 4943 to 4999. Refusal answers remained unchanged at 225. No increase in UDP error counters.

Clock (check-clock.py line and its UTC time): 2026-12-25 07:47:40 UTC — clock ok: ntpd with 1 selected source, offset -0.909 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes.

Additional observations:

- Masterchain head: 711478.
- Masterchain head age: 1.981 seconds.
- Operator wallet balance: 14.595191725 TOS.
- Staking pool balance: 1444.37148782 TOS.
- Validator database: 59 GiB.
- Free disk: 3.2 TiB.
- Available memory: 96 GiB.
- Both services active and running, NRestarts 0/0.
