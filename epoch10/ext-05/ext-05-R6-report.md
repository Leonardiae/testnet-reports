Epoch and node name: epoch 10, ext-05 (ANODE.TEAM), term 6.

Public pool address: -1:6a3f18c2558b314782a72df238fedb0c51513893a1e6f28a58de9e3c7c713058

Election ID and observed UTC interval: Election 1798329600 ran on 2026-12-26 from 12:00 to 22:00 UTC. Term 6 ran from 2026-12-27 00:00 UTC to 2026-12-28 00:00 UTC.

Pre-election head, wallet balance, free disk, memory and restarts: NOT CAPTURED for election 1798329600.

Stake acceptance (result and public receipt or coordinator reference): PASS. The pool sent 10003.1788215 TOS to the Elector as the message value on Dec 26 at 12:01:21 UTC, LT 1151002000003, tx ucrIr6B8rZfXsDAC1nf5bQzZec2WAdAHOYO83e16sSU=. The Elector acknowledgement reached the pool at the same time, LT 1151002000007, tx +jrKCCicR1+iIdxXmhlRJuflLtMwMpurNLKlMP8Pwk8=.

Handover (result, key-block ID, active term and membership): PASS for term-6 membership. The [TOSCAN export](https://testnet-explorer.tos.network/data/validators-uptime.v1.json) marks ext-05 as elected at the Dec 27 handover starting at masterchain block 989979 and marks the handover signing sample as missed.

Previous stake recovery (result and receipt, if due): PASS. The Elector returned 10781.596374313 TOS for term 4 to the ext-05 pool on Dec 26 at 12:00:41 UTC, LT 1150908000009, tx XaQsLgPNNdVukOPelcB1va/8DPsnLgH32B/68UBhXMA=.

Read check (UTC, successes/20, median/p95, first and last heads): NOT CAPTURED. During the upgrade check, masterchain head advanced from 1013173 before the swap to 1013220 at success.

Coordinated load window (if any, host observations before and after): NOT CAPTURED.

Incident or unresolved item: The TOSCAN export available for this report records two signed samples (04:00 and 16:00 UTC), four missed samples (handover, scheduled 00:00, 08:00 and 12:00 UTC) and one pending sample (20:00 UTC) on Dec 27. The closing sample from Dec 28 00:00 UTC was absent from the export. The cause of the missed samples is unverified.

Clock (check-clock.py line and its UTC time): NOT CAPTURED during term 6.

Coordinated node upgrade: PASS. The validator swap to commit 68fd7a20b78e04cfbdbc01c657b53f4cb23d5945 started Dec 27 at 03:10:00 UTC and returned UPGRADE OK at 03:10:41 UTC. The custody ID matched the ext-05 pool and both validator and elections services were active. The checked block was 1013254, root hash DbiOTlGBIYLPHvYBSS2emVJblscTMPMW40eZ18l3fTc=, file hash mJUZnUqVDEji6EI/vWE3twginu+uLZE8axKfH6YDXkc=. The coordinator included ext-05 in the chain-confirmed upgrades in the Dec 27 04:52 UTC status update.
