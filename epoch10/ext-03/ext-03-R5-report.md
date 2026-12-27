Epoch and node name: epoch 10, ext-03 (term 5)

Public pool address: -1:c5f3b2a7e7fb091ef1360c4b4f921b8eea36fe32b7a7be91f255021e939d3700

Election ID and observed UTC interval: 1798243200 (2026-12-26T00:00:00Z), as expected; observed 2026-12-25T11:50:00Z to 2026-12-27T00:26Z, past the end of term 5 (22 snapshots, and our monitoring every minute over the whole interval)

Pre-election head, wallet balance, free disk, memory and restarts: 2026-12-25T11:50:00Z: head 738976, wallet 14.593907232 TOS, pool 1,444.371253305 TOS, free disk 344.0 GiB (-2.9 GiB since the previous cycle's snapshot at 2026-12-24T11:50:01Z; since the handover: 344.3 GiB at 2026-12-26T00:15:00Z, 341.3 GiB at 2026-12-27T00:15:00Z), memory 26.4 GiB, restarts validator 0, elections service 0, services active/active

Stake acceptance (result and public receipt or coordinator reference): PASS (own node: the elections service logged "stake found in elector" at 2026-12-25T12:01:22Z for election 1798243200, validator key id 031bae1cae45cbb4; the pool sent 10,003.1788215 TOS to the Elector at 2026-12-25T12:00:42Z, lt 940861000003, hash Ehtr2dopix2lepQCld6xJ0YJOEewpYcpwVfc+FTrrTw=, and the Elector held 10,002.1788215 TOS of it for our pool)

Handover (result, key-block ID, active term and membership): PASS (own node at 2026-12-26T00:15:00Z: term 2026-12-26T00:00:00Z to 2026-12-27T00:00:00Z, 16 validators, pool is a member; key block 822732 root 9PvbUGUlUzVZiLGXVrRyxPuL6xEHoTtVLO1LTgsuHKM= file guxR0Dh3cvczhpBonLqL5+aQIOct6SKec+sFelOTx7s=; coordinator reference: the review of testnet-reports PR 201 (2026-12-26T12:36:34Z) confirms the same root and file hash for key block 822732, https://github.com/tosnetwork/testnet-reports/pull/201#issuecomment-8093124873; the review of our R4, PR 200 (2026-12-26T00:36:25Z), confirms that our pool is in this term). Our node log has our first own notarize and finalize votes under the new set (catchain 1736) at 00:00:01.29Z and 00:00:02.03Z on the masterchain, and at 00:00:02.90Z and 00:00:03.11Z on the basechain

Previous stake recovery (result and receipt, if due): PASS: the term-4 stake was recovered at 2026-12-26T12:00:02Z, without reconfiguring the wallet. The Elector paid our pool 10,781.596374313 TOS (lt 1150816000007, hash ZGNdJE40KeG6gdohxymzjqUHOM+GCbNUWzWKH4OsbBg=): the term-4 stake of 10,002.1788215 TOS, the reward of 779.221333813 TOS and the 0.196219 TOS that the recover request carried. The elections service, running since 2026-12-21T13:38:42Z, sent that request in its first pass with election 1798329600 open.

Read check (UTC, successes/20, median/p95, first and last heads): PASS (all 13 runs PASS; the 09:00 UTC run overlapped our own build): 2026-12-25T23:30:01Z (before handover): 20/20, median 0.7 ms, p95 0.9 ms, heads 819393 -> 819431; 2026-12-26T00:30:01Z (after handover): 20/20, median 0.8 ms, p95 0.9 ms, heads 826402 -> 826440; 2026-12-26T09:00:00Z (during our own build, 08:52:09Z to 09:17:17Z): 20/20, median 0.7 ms, p95 0.8 ms, heads 883855 -> 883889; 10 more runs, all outside the build, from 2026-12-26T06:30:01Z to 2026-12-26T11:30:01Z: each 20/20, worst p95 1.1 ms; no backward move of the head in any of these checks; both services active at all 13 runs

Coordinated load window (if any, host observations before and after): NOT RUN: no window this term (none announced or reported up to 2026-12-27T00:24Z in #public-test, issue 148 or the coordinator's report reviews)

Incident or unresolved item: no incident in term 5; a restart after package updates is still pending (details below)
  - Pending restart: the libc6 update of 2026-12-24 (see R3) still needs a restart of both tos-testnet services. The host reboot, for libc6 and for the kernel installed on 2026-12-26, waits until the epoch has ended. We keep both services running, as the coordinator asked all operators in issue 148 (2026-12-25T02:54:34Z), until our upgrade slot of 2026-12-27, 02:10-02:50 UTC; the swap to 68fd7a20 then restarts both.
  - Concurrent on 2026-12-26: our build of 68fd7a20 (08:52:09Z to 09:17:17Z, BUILD OK), which the coordinator asked for in #public-test at 08:37:48Z, and a manual package update (nftables, tmux, landscape-common and the kernel, from 15:28:53Z). Neither tos-testnet service restarted.
  - Node log: 26 lines "stream size limit exceeded" (max=5120), all from 00:00:00Z to 00:00:03Z on 2026-12-26.
  - Uptime in term 5: the public uptime feed of 2026-12-27T00:05Z has ext-03 signed in all 7 assessed samples, 0 missed. In our own signer tally our signature is in 3,592 of 3,600 blocks in the six sample windows (the handover and 00:00 UTC samples share one; signatures not verified). Our node keeps only the first 11 votes that reach it for each block, so a block without ours does not by itself show a missed vote.

Clock (check-clock.py line and its UTC time): 2026-12-27T00:26:20Z: clock ok: ntpd with 1 selected source, offset +0.356 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes
