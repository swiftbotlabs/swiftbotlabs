<p align="center"><img src="assets/banner.png" alt="Swift Bot Labs: we find where critical systems fail, and prove it" width="100%"></p>

# Swift Bot Labs

We test the systems that money and data depend on: databases, clusters, blockchains and the reward rules of open networks. We make them fail on purpose, show exactly why, and send the repair.

## What came of it

- **immudb** merged a repair for our report: a new server that lost its power in its first half minute did not start again. [Report](https://github.com/codenotary/immudb/issues/2190) · [Repair](https://github.com/codenotary/immudb/pull/2191)
- **virtax**, a platform for virtual machines: seven faults reported, six of them gone in our own re-runs on 0.1.23. The heaviest had cost a database cluster 497 of 2,612 confirmed writes. [All seven](https://github.com/swiftbotlabs/blackout#what-it-found-in-virtax)
- **OpenWrt** corrected the version numbers in its software bills of materials after our report. [The change](https://github.com/openwrt/openwrt/commit/a09165fb9e27b5d684ce8ea7be900518ce5422d1)
- **Solana:** 41 of the 100 most-used programs can be upgraded with a single Ed25519 key, the kind of signature that a large quantum computer could forge. [The count and how to repeat it](https://github.com/swiftbotlabs/qready/blob/main/docs/readiness/count.md)

## The work

**blackout** freezes a running database cluster at one instant, then cuts the power in every possible combination of its servers, with the real database. It shows which confirmed writes are gone and which file had not been flushed.<br>
[Cut the power yourself](https://swiftbotlabs.github.io/blackout/) · [Code](https://github.com/swiftbotlabs/blackout) · [Film](https://youtu.be/cxb4_Zj0Nl4)

**qready** reads the deployed code of a Solana program and finds the cryptography in it that a quantum computer would break, with the way out for each case. On 22 programs it had not seen before it found all 11 uses, with no false alarm; a later scan of 100 live programs turned up one, since fixed.<br>
[Code](https://github.com/swiftbotlabs/qready) · [How we measured it](https://github.com/swiftbotlabs/qready/blob/main/docs/accuracy.md)

**Incentive CI** attacks the reward code of a Bittensor subnet with honest and cheating miners, and stops the change that would pay the cheats.<br>
[Try it](https://apps.swiftbotlab.workers.dev/incentive-ci/) · [Code](https://github.com/swiftbotlabs/incentive-ci) · [Package](https://pypi.org/project/incentive-ci/)

**Ringback** is a payment vault on Stellar (testnet): money to a new supplier wallet moves only after a person has approved that exact wallet with a post-quantum signature (ML-DSA-65).<br>
[Try it](https://ringback.swiftbotlab.workers.dev) · [Code](https://gitlab.com/swiftbotlab/ringback)

**Signform** lets people answer forms in American Sign Language: an avatar signs each question, the answer is signed back, and the service desk reads it in English.<br>
[Try it](https://signform.swiftbotlab.workers.dev) · [Code](https://gitlab.com/swiftbotlab/signform)

**Dresscode** plans an outfit from the clothes you own and shows it on you, with a colour check on every layer.<br>
[Try it](https://dresscode.swiftbotlab.workers.dev) · [Code](https://github.com/swiftbotlabs/dresscode)

## Have a system that must not fail?

[Tell us about it](https://t.me/SwiftBotLabsBot?start=quote) · [Telegram](https://t.me/swiftbotlabs) · [X](https://x.com/swiftbotlab) · [YouTube](https://www.youtube.com/@SwiftBotLabs)
