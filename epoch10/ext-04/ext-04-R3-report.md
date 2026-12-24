Epoch and node name: epoch 10, ext-04 (UTSA)

Public pool address: -1:627a431e919ead2cf2ffeff88135c5134e01267012b856a68490fec328eae60e

Election ID and observed UTC interval: 1798070400; election window 2026-12-23 12:00–22:00 UTC; Term 3 scheduled for 2026-12-24 00:00 UTC to 2026-12-25 00:00 UTC. Observed through 2026-12-24 06:05 UTC.

Pre-election head, wallet balance, free disk, memory and restarts: 2026-12-23 11:10:01 UTC; masterchain head 409906; operator wallet 7.506010669 TOS; pool balance 9.974863234 TOS; free disk 3.1 TiB; available system memory 94 GiB; validator MemoryCurrent 11390210048 bytes; elections MemoryCurrent 11149312 bytes; NRestarts 0/0.

Stake acceptance (result and public receipt or coordinator reference): PASS — stake sent at 12:01:15 UTC on December 23. The local election service confirmed 10002.1788215 TOS in the Elector for election 1798070400 at 12:01:55 UTC and again at 21:59:55 UTC before election closure.

Handover (result, key-block ID, active term and membership): PENDING — masterchain head advanced normally across the scheduled Term 3 handover. Both services remained active with zero restarts. Exact handover key-block ID and ext-04 membership await independent confirmation.

Previous stake recovery (result and receipt, if due): PASS for Term 1 — on December 23 at 12:00:35 UTC, the election service sent a recovery request for 10677.712748004 TOS. By 12:01:15 UTC, pool balance had increased to 10686.867518462 TOS, enabling the new stake. At 12:01:55 UTC, the new stake was confirmed in the Elector and pool balance was 685.86674426 TOS. Recovery transaction hash was not captured. This resolves the pending Term 1 recovery from R2. Term 2 recovery remains pending and will be checked when Election 4 opens.

Read check (UTC, successes/20, median/p95, first and last heads): PASS — PRE 2026-12-23 23:55:00–23:55:19 UTC: 20/20, 0.8/1.5 ms, 495192 to 495232. POST 2026-12-24 00:05:00–00:05:19 UTC: 20/20, 0.9/1.5 ms, 496441 to 496482. No backward head movement in either sample.

Coordinated load window (if any, host observations before and after): NOT RUN — no coordinated load window observed by reporting time.

Incident or unresolved item: No unplanned service restarts observed. Both services remain active since the coordinator-approved December 21 upgrade. Cumulative block-download network failures increased from 4883 to 4943 and refusal answers from 0 to 225 since the previous report. No current synchronization lag observed.

Clock (check-clock.py line and its UTC time): 2026-12-24 06:05:40 UTC — clock ok: ntpd with 1 selected source, offset +0.137 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes.

Additional observations:

- Masterchain head: 537993.
- Masterchain head age: 2.399 seconds.
- Operator wallet balance: 6.054190829 TOS.
- Staking pool balance: 686.86674426 TOS.
- Validator database size: 57 GiB.
- Available system memory: 98 GiB.
- Free disk: 3.2 TiB.
- UDP socket drops: 0 on both validator ports.
- No increase in UDP receive or send buffer error counters across the observed handover interval.
- Both services active and running, NRestarts 0/0.
