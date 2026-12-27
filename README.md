<p align="center"><img src="assets/banner.png" alt="Swift Bot Labs: we build it, break it, and prove what holds" width="100%"></p>

# Swift Bot Labs

We build and break software across eight fields: databases and real-time systems, security and cryptography, payments, AI agents, data and maps, accessibility, games, and film. More than 70 of our projects are public on GitHub with their code. This page shows a part of them.

**What we are proudest of is what others did with it:**

- **immudb** merged a repair for our report: a new server that lost its power in its first half minute did not start again. [Report](https://github.com/codenotary/immudb/issues/2190) · [Repair](https://github.com/codenotary/immudb/pull/2191)
- **virtax**: seven faults reported, six of them gone in our own re-runs on 0.1.23. The heaviest had cost a database cluster 497 of 2,612 confirmed writes. [All seven](https://github.com/swiftbotlabs/blackout#what-it-found-in-virtax)
- **OpenWrt** corrected the version numbers in its software bills of materials after our report. [The change](https://github.com/openwrt/openwrt/commit/a09165fb9e27b5d684ce8ea7be900518ce5422d1)

## Databases, clusters and real-time systems

- **[blackout](https://github.com/swiftbotlabs/blackout)**: freezes a running database cluster at one instant and cuts the power in every combination of its servers. [Try it in the browser](https://swiftbotlabs.github.io/blackout/)
- **[qnx-qgate](https://github.com/swiftbotlabs/qnx-qgate)**: a regression gate for the QNX 8.0 real-time system that reads kernel traces for priority inversion
- **[cronproof](https://github.com/swiftbotlabs/cronproof)**: cron schedules that stay right when the clocks change
- **[crunchco-warehouse-monday](https://github.com/swiftbotlabs/crunchco-warehouse-monday)**: which supplier does the warehouse call first? A supply chain application on InterSystems

## Security and cryptography

- **[qready](https://github.com/swiftbotlabs/qready)**: finds the cryptography in deployed Solana programs that a quantum computer would break. [41 of the 100 most-used can be upgraded with a single Ed25519 key](https://github.com/swiftbotlabs/qready/blob/main/docs/readiness/count.md)
- **[bomcheck-iot](https://github.com/swiftbotlabs/bomcheck-iot)**: checks what a device maker says is in the firmware against the firmware itself
- **[pq-receipt](https://github.com/swiftbotlabs/pq-receipt)**: signed receipts with post-quantum signatures (ML-DSA-87), checked on chain
- **[hushdice](https://github.com/swiftbotlabs/hushdice)**: Liar's Dice in which nobody sees the dice, with fully homomorphic encryption
- **[spot-the-scam](https://github.com/swiftbotlabs/spot-the-scam)**: a game that trains the eye for modern fraud

## Payments and finance

- **[Ringback](https://gitlab.com/swiftbotlab/ringback)**: money to a new supplier wallet moves only after a person approved that exact wallet with a post-quantum key. [Try it](https://ringback.swiftbotlab.workers.dev)
- **[hsk-meter](https://github.com/swiftbotlabs/hsk-meter)**: one agent pays another for every API request, settled on chain
- **[standing-order](https://github.com/swiftbotlabs/standing-order)**: subscriptions that pay themselves, on Bitcoin Cash
- **[aldia](https://github.com/swiftbotlabs/aldia)**: rent that adjusts and collects itself, in pesos, on Celo
- **[caremandate](https://github.com/swiftbotlabs/caremandate)**: pay a carer only for the visits that happened
- **[sluice-pay](https://github.com/swiftbotlabs/sluice-pay)**: pay any seller on Solana from any chain, through one link
- **[kuza](https://github.com/swiftbotlabs/kuza)**: savings goals that grow in your own stake

## AI agents, and what keeps them honest

- **[incentive-ci](https://github.com/swiftbotlabs/incentive-ci)**: attacks the reward code of a Bittensor subnet with honest and cheating miners. [Try it](https://apps.swiftbotlab.workers.dev/incentive-ci/)
- **[cosign](https://github.com/swiftbotlabs/cosign)**: a treasury agent that trades inside an allowance that the ledger enforces, and needs its owner for the rest
- **[donecheck](https://github.com/swiftbotlabs/donecheck)**: ask before your agent says "done": submit, fix or hold, with a receipt on chain
- **[payables-sentinel](https://github.com/swiftbotlabs/payables-sentinel)**: a household-bills agent: the model proposes, a fixed policy decides, a kill switch stops it
- **[bartab](https://github.com/swiftbotlabs/bartab)**: give your agent a tab, not your wallet
- **[repro-scribe](https://github.com/swiftbotlabs/repro-scribe)**: turns a failing command into a checked bug report without duplicates
- **[dark-factory](https://github.com/swiftbotlabs/dark-factory)**: four agents that build, serve and verify their own work

## Data, maps and forecasts

- **[rat-map-311](https://github.com/swiftbotlabs/rat-map-311)**: complaints about rats from 13 US cities in one map, standardised and open
- **[corruption-tracker](https://github.com/swiftbotlabs/corruption-tracker)**: a searchable, sourced database of reported conflicts of interest
- **[afterlaunch](https://github.com/swiftbotlabs/afterlaunch)**: how long new Solana tokens really last, as survival curves
- **[launch-day-viewers](https://github.com/swiftbotlabs/launch-day-viewers)**: an hour-by-hour forecast of launch-day viewers, with its uncertainty
- **[seahawks-defense-2026](https://github.com/swiftbotlabs/seahawks-defense-2026)**: a season of American football defence, play by play
- **[paper-slip](https://github.com/swiftbotlabs/paper-slip)**: finds one scholarly paper from a half-remembered citation

## Accessibility and everyday life

- **[Signform](https://gitlab.com/swiftbotlab/signform)**: answer forms in American Sign Language; the service desk reads them in English. [Try it](https://signform.swiftbotlab.workers.dev)
- **[dresscode](https://github.com/swiftbotlabs/dresscode)**: plans an outfit from the clothes you own and shows it on you. [Try it](https://dresscode.swiftbotlab.workers.dev)
- **[liq-guard](https://github.com/swiftbotlabs/liq-guard)**: a trading alarm for smart glasses: the distance to liquidation at a glance
- **[two-tab-undo](https://github.com/swiftbotlabs/two-tab-undo)**: undo in one tab takes back only its own change and keeps the other tab's work

## Games and films

- **[driftgold](https://github.com/swiftbotlabs/driftgold)**: a sealed-bid strategy game for people and AI agents in the same match
- **[prism-warden](https://github.com/swiftbotlabs/prism-warden)**: an arena game about bending coloured light through mirrors
- **[dial-up-time-machine](https://github.com/swiftbotlabs/dial-up-time-machine)**: dial a year from 1996 to 2012 and browse the archived web of that time
- **[snake-showdown](https://github.com/swiftbotlabs/snake-showdown)**: a typing game for children
- **[Our films](https://www.youtube.com/@SwiftBotLabs)**: product films, animated stories and field tests

## Have something that must work, or must not fail?

[Tell us about it](https://t.me/SwiftBotLabsBot?start=quote) · [Telegram](https://t.me/swiftbotlabs) · [X](https://x.com/swiftbotlab) · [YouTube](https://www.youtube.com/@SwiftBotLabs) · [Instagram](https://www.instagram.com/swiftbotlabs/)
