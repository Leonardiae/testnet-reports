Epoch and node name: epoch 10, ext-05 (ANODE.TEAM), term 3.

Public pool address: -1:6a3f18c2558b314782a72df238fedb0c51513893a1e6f28a58de9e3c7c713058

Election ID and observed UTC interval: Election 1798070400 ran from 2026-12-23 12:00 to 22:00 UTC. Term 3 ran from 2026-12-24 00:00 UTC to 2026-12-25 00:00 UTC.

Pre-election head, wallet balance, free disk, memory and restarts: On Dec 23 at 07:12:12 UTC before Election 3, masterchain head 386581, operator wallet 7.506848201 TOS, disk 3.4 TiB free, validator MemoryCurrent 60737990656 bytes, validator NRestarts=0. The validator and elections services were active.

Stake acceptance (result and public receipt or coordinator reference): PASS. On Dec 23 at 12:00:41 UTC, the pool sent 10003.1788215 TOS to the Elector, LT 519918000003, tx w9ny4x+vvEYqcjkdnms5jGdvBiilBt6AlIYczbRq2fY=. The Elector acknowledgement reached the pool at the same UTC time, LT 519918000007, tx 0/ex7LYE/I+0t8vMi4mp0eQF8/IHFddXT0Gh6z+RQhM=.

Handover (result, key-block ID, active term and membership): PASS. Term 3 began with 16 validators and masterchain key block 495825 at Dec 24 00:00:00 UTC, confirmed in the [coordinator review](https://github.com/tosnetwork/testnet-reports/pull/193#issuecomment-8051212396). The [official TOSCAN export](https://testnet-explorer.tos.network/data/validators-uptime.v1.json) lists ext-05 as elected at the handover and reports 7 of 7 samples signed in term 3, with zero missed.

Previous stake recovery (result and receipt, if due): PASS. The Elector returned 10758.521822341 TOS for term 2 to the ext-05 pool on Dec 24 at 12:00:01 UTC, LT 728272000007, tx HoUC0atfiG4HhpACCGM9qHPXtut4f468kAj4HpooQtw=.

Read check (UTC, successes/20, median/p95, first and last heads): NOT RUN. No 20-request local RPC test was captured during term 3.

Coordinated load window (if any, host observations before and after): NOT RUN. No coordinated load-window measurements were captured.

Incident or unresolved item: No incident was recorded in the available term-3 observations. The official signing record shows all seven assessed samples signed.

Clock (check-clock.py line and its UTC time): NOT RUN during term 3. The Dec 23 07:12:12 UTC pre-election snapshot recorded clock ok: ntpd with 1 selected source, offset +0.014 ms (local minus NTP, limit 100 ms), NTPSynchronized=yes.
