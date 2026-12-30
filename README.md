<p align="center"><img src="assets/banner.png" alt="Swift Bot Labs: we build it, break it, and prove what holds" width="100%"></p>

# Swift Bot Labs

We build software and then try to break it, across about twenty fields: databases and real-time systems, security and post-quantum cryptography, firmware, payments on more than fifteen blockchains, AI agents and the controls around them, data services, research tools, data journalism, sports analytics, forecasting, accessibility, health, fashion, wearables, games, and film. Below are 71 of our public projects, each with its code.

**What others did with our work:**

- **immudb** merged a repair for our report: a new server that lost its power in its first half minute did not start again. [Report](https://github.com/codenotary/immudb/issues/2190) · [Repair](https://github.com/codenotary/immudb/pull/2191)
- **virtax**: seven faults reported, six of them gone in our own re-runs on 0.1.23. The heaviest had cost a database cluster 497 of 2,612 confirmed writes. [All seven](https://github.com/swiftbotlabs/blackout#what-it-found-in-virtax)
- **A Bittensor subnet team** merged our incentive check into its own CI: scripted honest and cheating miners run against its scorer. [The pull request](https://github.com/AncungAulia/assay/pull/2)
- **OpenWrt** corrected the version numbers in its software bills of materials after our report. [The change](https://github.com/openwrt/openwrt/commit/a09165fb9e27b5d684ce8ea7be900518ce5422d1)

## Databases, clusters and real-time systems

- **[blackout](https://github.com/swiftbotlabs/blackout)**: freezes a running database cluster at one instant and cuts the power in every combination of its servers, with the real database. It names the confirmed writes that are gone and the file that was not flushed. [Cut the power yourself](https://swiftbotlabs.github.io/blackout/) · [Film](https://youtu.be/cxb4_Zj0Nl4)
- **[qnx-qgate](https://github.com/swiftbotlabs/qnx-qgate)**: a regression gate for the QNX 8.0 real-time system: it reads kernel traces for priority inversion and message timing, and stays exact under emulation
- **[cronproof](https://github.com/swiftbotlabs/cronproof)**: cron schedules that stay right when the clocks change: correct next and previous runs across daylight saving time, explained and checked
- **[two-tab-undo](https://github.com/swiftbotlabs/two-tab-undo)**: undo in one browser tab takes back only its own change and keeps the other tab's work
- **[crunchco-warehouse-monday](https://github.com/swiftbotlabs/crunchco-warehouse-monday)**: supply chain software that decides which supplier the warehouse calls first on a Monday morning

## Security, cryptography and firmware

- **[qready](https://github.com/swiftbotlabs/qready)**: reads the deployed code of Solana programs and finds the cryptography that a quantum computer would break, with the way out for each case. [41 of the 100 most-used programs can be upgraded with a single Ed25519 key](https://github.com/swiftbotlabs/qready/blob/main/docs/readiness/count.md)
- **[bomcheck-iot](https://github.com/swiftbotlabs/bomcheck-iot)**: checks what a device maker says is inside its firmware (SBOM, CBOM and AI-BOM claims) against the firmware itself
- **[pq-receipt](https://github.com/swiftbotlabs/pq-receipt)**: receipts signed with post-quantum signatures (ML-DSA-87) and verified on chain against the registered key
- **[payables-sentinel-nearmiss](https://github.com/swiftbotlabs/payables-sentinel-nearmiss)**: measured repeats of what goes wrong when a payment agent loses its ledger, sends twice or is killed halfway
- **[tacit-explainer](https://github.com/swiftbotlabs/tacit-explainer)**: an explainer of confidential assets on Bitcoin, with zero-knowledge proofs, every claim sourced

## Payments and finance, on more than fifteen blockchains

- **[Ringback](https://gitlab.com/swiftbotlab/ringback)**: a payment vault on Stellar: money to a new supplier wallet moves only after a person approved that exact wallet with a post-quantum key. [Try it](https://ringback.swiftbotlab.workers.dev)
- **[standing-order](https://github.com/swiftbotlabs/standing-order)**: subscriptions that pay themselves on Bitcoin Cash, with covenants
- **[aldia](https://github.com/swiftbotlabs/aldia)**: rent that updates and collects itself, in pesos, on Celo
- **[caremandate](https://github.com/swiftbotlabs/caremandate)**: pay mum's carer only for the visits that happened
- **[hsk-meter](https://github.com/swiftbotlabs/hsk-meter)**: one agent pays another for every API request, settled on chain per request
- **[portal-meter](https://github.com/swiftbotlabs/portal-meter)**: pay-per-request metering, settled on chain
- **[sluice-pay](https://github.com/swiftbotlabs/sluice-pay)**: pay any seller on Solana from any chain, through one link
- **[kuza](https://github.com/swiftbotlabs/kuza)**: savings goals that grow in your own stake, and friends can chip in
- **[handshake](https://github.com/swiftbotlabs/handshake)**: bounties that settle themselves: the winner is paid the moment the chain proves the work, on whichever chain it happened
- **[tapebill](https://github.com/swiftbotlabs/tapebill)**: pay-per-call invoices priced by a hardware circuit, on X Layer
- **[clerk](https://github.com/swiftbotlabs/clerk)**: an accounts-payable clerk: the AI stages payments, an on-chain identity decides who gets paid
- **[dreamdex-perps-copilot](https://github.com/swiftbotlabs/dreamdex-perps-copilot)**: trade perpetual futures from Telegram, with exits that execute on chain
- **[demo-first-escrow](https://github.com/swiftbotlabs/demo-first-escrow)**: escrow in which the buyer sees a working demo before the money moves
- **[usdc-split](https://github.com/swiftbotlabs/usdc-split)**: every incoming payment divided between a team the moment it lands
- **[usdc-vesting](https://github.com/swiftbotlabs/usdc-vesting)**: vesting schedules in USDC
- **[usdc-allowance](https://github.com/swiftbotlabs/usdc-allowance)**: spending limits on chain for automated services
- **[usdc-pay-per-request](https://github.com/swiftbotlabs/usdc-pay-per-request)**: an HTTP 402 paywall: agents pay per request, APIs verify on chain
- **[usdc-meter](https://github.com/swiftbotlabs/usdc-meter)**: metered billing in USDC, settled on chain

## AI agents, and what keeps them honest

- **[incentive-ci](https://github.com/swiftbotlabs/incentive-ci)**: attacks the reward code of a Bittensor subnet with honest and cheating miners and fails the build when a change pays the cheats. [Try it](https://apps.swiftbotlab.workers.dev/incentive-ci/) · [Package](https://pypi.org/project/incentive-ci/)
- **[cosign](https://github.com/swiftbotlabs/cosign)**: a treasury agent on Hedera that trades alone inside an allowance the ledger enforces, and needs its owner for the rest
- **[donecheck](https://github.com/swiftbotlabs/donecheck)**: ask before your agent says "done": submit, fix or hold, with a receipt on chain. MCP server, command line, JavaScript and Python
- **[Done Check for Jira](https://gitlab.com/swiftbotlab/codegeist-done-check)**: keeps a Jira work item out of Done until every acceptance criterion has evidence
- **[payables-sentinel](https://github.com/swiftbotlabs/payables-sentinel)**: a household-bills agent: the model proposes, a fixed policy decides, held items wait for you, a kill switch stops it
- **[bartab](https://github.com/swiftbotlabs/bartab)**: give your agent a tab, not your wallet: spending limits enforced by a Gno realm
- **[gig-guard](https://github.com/swiftbotlabs/gig-guard)**: an agent that pays only accountable agents, with every receipt checked
- **[gig-guard-ccd](https://github.com/swiftbotlabs/gig-guard-ccd)**: the same on Concordium, with registry badges and an anchored audit trail
- **[twiceshy](https://github.com/swiftbotlabs/twiceshy)**: a buying agent that remembers which sellers burned it, measured against one that does not
- **[treasury-watch](https://github.com/swiftbotlabs/treasury-watch)**: an hourly agent that buys market intelligence within a budget and checks every paid answer
- **[repro-scribe](https://github.com/swiftbotlabs/repro-scribe)**: turns a failing command into a checked bug report without duplicates
- **[dark-factory](https://github.com/swiftbotlabs/dark-factory)**: four agents that build, serve and verify their own work
- **[night-shift](https://github.com/swiftbotlabs/night-shift)**: a crew of AI agents that repairs a codebase overnight
- **[flagsmith-flag-hygiene](https://github.com/swiftbotlabs/flagsmith-flag-hygiene)**: retires dead feature flags end to end, with a person signing off before production
- **[auntie-acrylic](https://github.com/swiftbotlabs/auntie-acrylic)**: tell her about a terrible holiday gift: one model writes a thank-you note without a lie in it, a second checks every sentence, and the gift ends up knitted on an ugly sweater. [Try it](https://auntie-acrylic-b74ss.sprites.app)

## Data services and research tools

- **[filing-watch](https://github.com/swiftbotlabs/filing-watch)**: answers questions about company filings from public records, with a live check endpoint
- **[register-extract](https://github.com/swiftbotlabs/register-extract)**: looks a company up by name or LEI in the GLEIF records and open national registers, and says which source said what
- **[paper-slip](https://github.com/swiftbotlabs/paper-slip)**: finds one scholarly paper from a title, DOI, PMID or a half-remembered citation, with the open record behind every field
- **[proof-ledger](https://github.com/swiftbotlabs/proof-ledger)**: Bitcoin mining revenue and Ethereum validator records, recomputed from chain data
- **[chain-receipt](https://github.com/swiftbotlabs/chain-receipt)**: transactions, payment claims, balances and token supply, read from public nodes
- **[weather-record](https://github.com/swiftbotlabs/weather-record)**: weather now, forecasts and past days for any place
- **[localise-check](https://github.com/swiftbotlabs/localise-check)**: checks machine translations and planted defects before they ship: submit, fix or hold
- **[afterlaunch](https://github.com/swiftbotlabs/afterlaunch)**: how long new Solana tokens really last: live survival curves per launchpad
- **[dreamdex-feedback](https://github.com/swiftbotlabs/dreamdex-feedback)**: reproducible feedback reports for a trading SDK, its docs, indexer and app

## Data journalism, maps and forecasts

- **[rat-map-311](https://github.com/swiftbotlabs/rat-map-311)**: rat complaints from the public 311 data of 13 US cities, standardised in one map, with export
- **[corruption-tracker](https://github.com/swiftbotlabs/corruption-tracker)**: a searchable, sourced database of reported corruption and conflicts of interest
- **[cowboys-misery-index](https://github.com/swiftbotlabs/cowboys-misery-index)**: how much it hurt to be a Dallas Cowboys fan since 2000, measured from game data
- **[seahawks-defense-2026](https://github.com/swiftbotlabs/seahawks-defense-2026)**: a season of Seattle defence, play by play, cross-checked
- **[launch-day-viewers](https://github.com/swiftbotlabs/launch-day-viewers)**: an hour-by-hour forecast of launch-day viewers, with five quantiles

## Accessibility, health and everyday life

- **[Signform](https://gitlab.com/swiftbotlab/signform)**: answer forms in American Sign Language: an avatar signs each question, the answer is signed back, and the service desk reads it in English. [Try it](https://signform.swiftbotlab.workers.dev)
- **[Settle](https://gitlab.com/swiftbotlab/settle)**: a breathing coach that listens first: it reads breathing and pulse through an ordinary camera and paces you from where you are
- **[dresscode](https://github.com/swiftbotlabs/dresscode)**: say where you are going and see the whole outfit on you, planned from the clothes you own. [Try it](https://dresscode.swiftbotlab.workers.dev)
- **[Shelfshot](https://gitlab.com/swiftbotlab/shelfshot)**: turns quick phone photos of products into clean, store-ready images
- **[liq-guard](https://github.com/swiftbotlabs/liq-guard)**: a trading alarm for smart glasses: the distance to liquidation at a glance, fixed with one press
- **[receipts](https://github.com/swiftbotlabs/receipts)**: a decision log for teams: a receipt for every decision in ten seconds, found again with one search
- **[lastlook](https://github.com/swiftbotlabs/lastlook)**: a pre-flight check for a social media queue: broken links, wrong days and stale offers caught before posting
- **[show-of-hands](https://github.com/swiftbotlabs/show-of-hands)**: one question a day, answered from your own wallet, recounted by anyone

## Games

- **[driftgold](https://github.com/swiftbotlabs/driftgold)**: a sealed-bid strategy game in which people and AI agents play in the same match
- **[prism-warden](https://github.com/swiftbotlabs/prism-warden)**: an arena defence game about bending coloured light through mirrors
- **[hushdice](https://github.com/swiftbotlabs/hushdice)**: Liar's Dice in which nobody sees the dice: the dice stay encrypted with fully homomorphic encryption
- **[stealmas](https://github.com/swiftbotlabs/stealmas)**: a live gift swap with a secret peek: the TV shows the pile, the phones steal
- **[spot-the-scam](https://github.com/swiftbotlabs/spot-the-scam)**: trains the eye for modern scams: tap the red flags, call it
- **[dial-up-time-machine](https://github.com/swiftbotlabs/dial-up-time-machine)**: dial a year from 1996 to 2012 and browse the archived web of that year in its own browser
- **[snake-showdown](https://github.com/swiftbotlabs/snake-showdown)**: a typing game for children: type the words to beat the snakes

## Films

- **[Our channel](https://www.youtube.com/@SwiftBotLabs)**: product films, animated stories and field tests with real recordings at real speed

Languages: Python, TypeScript, JavaScript, Rust, Solidity, Go, C, Gno, ObjectScript.

## Have something that must work, or must not fail?

[Tell us about it on Telegram](https://t.me/swiftbotlabs) · [X](https://x.com/swiftbotlab) · [YouTube](https://www.youtube.com/@SwiftBotLabs) · [Instagram](https://www.instagram.com/swiftbotlabs/)
