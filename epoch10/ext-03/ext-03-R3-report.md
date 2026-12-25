Epoch and node name: epoch 10, ext-03 (term 3)

Public pool address: -1:c5f3b2a7e7fb091ef1360c4b4f921b8eea36fe32b7a7be91f255021e939d3700

Election ID and observed UTC interval: 1798070400 (2026-12-24T00:00:00Z), as expected; observed 2026-12-23T11:50:01Z to 2026-12-25T00:17Z, past the end of term 3 (22 snapshots, and our monitoring every minute over the whole interval)

Pre-election head, wallet balance, free disk, memory and restarts: 2026-12-23T11:50:01Z: head 413996, wallet 7.504723475 TOS, pool 9.974628719 TOS, free disk 350.7 GiB (-25.7 GiB since the previous cycle's snapshot at 2026-12-22T11:50:01Z; since the handover: 349.6 GiB at 2026-12-24T00:15:00Z, 346.5 GiB at 2026-12-25T00:15:00Z), memory 26.5 GiB, restarts validator 0, elections service 0, services active/active (memory is MemoryCurrent, page cache included)

Stake acceptance (result and public receipt or coordinator reference): PASS (own node: the elections service logged "stake found in elector" at 2026-12-23T12:01:22Z for election 1798070400, validator key id 031bae1cae45cbb4; the pool sent 10,003.1788215 TOS to the Elector at 2026-12-23T12:00:42Z, lt 519920000003, hash roNHfeIop0FRzRScd5rmdoLBILPgaR6YUpC6mBzd58g=, and the Elector held 10,002.1788215 TOS of it for our pool)

Handover (result, key-block ID, active term and membership): PASS (own node at 2026-12-24T00:15:00Z: term 2026-12-24T00:00:00Z to 2026-12-25T00:00:00Z, 16 validators, pool is a member; key block 495825 root Kuh1k4c7a1whdW4s0/E0JKa0gQNSpXBF7Uom6jkaxOQ= file j4l726mkwR//0zn7oHF/5fYoW0UgAJn7QaZlF8TPK58=; coordinator reference: the review of testnet-reports PR 187 (2026-12-24T09:18:55Z) confirms the same root and file hash for key block 495825, https://github.com/tosnetwork/testnet-reports/pull/187#issuecomment-8027920715)

Previous stake recovery (result and receipt, if due): PASS: the term-2 stake was recovered at 2026-12-24T12:00:03Z, without reconfiguring the wallet. The Elector paid our pool 10,758.521822341 TOS (lt 728277000007, hash tXuJi6M9eHXYPrqbqWdhM1zEy9i3ktNOwnkFp3ROilY=): the term-2 stake of 10,002.1788215 TOS, the reward of 756.146781841 TOS and the 0.196219 TOS that the recover request carried. The elections service, running since 2026-12-21T13:38:42Z, sent that request in its first pass with election 1798156800 open (operator wallet lt 728277000001, hash q4FqqhyiIhp0JMBbC7HnpyRgNg1IHOcTVWur8W5KRbU=; pool lt 728277000003, hash WjWstzH46cxdA+NmIwdEPpH1QrP85Qv4LTLNsWQKha4=).

Read check (UTC, successes/20, median/p95, first and last heads): PASS (handover runs PASS; quiet check PASS): 2026-12-23T23:30:01Z (before handover): 20/20, median 0.8 ms, p95 1.2 ms, heads 492098 -> 492133; 2026-12-24T00:30:01Z (after handover): 20/20, median 0.9 ms, p95 1.0 ms, heads 499577 -> 499617; 2026-12-24T09:00:01Z (quiet as far as we know, see the next line): 20/20, median 0.6 ms, p95 0.9 ms, heads 557497 -> 557530; 10 more runs from 2026-12-24T06:30:01Z to 2026-12-24T11:30:01Z: each 20/20, worst p95 1.1 ms; no backward move of the head in any of these checks; both services active at all 13 runs; for comparison, term 2 median/p95: 0.7/0.9 ms quiet, 0.8/0.9 ms before and 0.8/1.5 ms after the handover

Coordinated load window (if any, host observations before and after): NOT RUN: no window this term (none announced or reported up to 2026-12-25T00:32Z in #public-test, issue 148 or the coordinator's report reviews)

Incident or unresolved item: no incident in term 3; open: one advisory fee warning, and a pending restart after package updates (details below)
  - Fee warning: since 2026-12-24T12:01:22Z the elections service logs ELECTION_FEE_RUNWAY_LOW (operator wallet 4.601089198 TOS, threshold 5.2 TOS); the coordinator wrote in issue 148 (2026-12-24T19:09:30Z) that this line needs no action.
  - Concurrent on 2026-12-24: unattended package updates (libc6 at 08:44:58Z, libheif at 08:45:04Z) and a new version of one of our own scripts, which no service runs (09:45Z). Neither tos-testnet service restarted; their restart and the host reboot after the libc6 update wait until the epoch has ended.
  - Uptime in term 3: the public uptime feed of 2026-12-25T00:05Z has ext-03 signed in all 7 assessed samples, 0 missed. In our own signer tally our signature is in 3,581 of 3,600 blocks in the six sample windows (the handover and 00:00 UTC samples share one; signatures not verified). Our node keeps only the first 11 votes that reach it for each block, so a block without ours does not by itself show a missed vote.

Clock (check-clock.py line and its UTC time): 2026-12-25T00:17:00Z: clock ok: ntpd with 1 selected source, offset +1.319 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes
