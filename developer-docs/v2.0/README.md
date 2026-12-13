---
description: How independent participants turn signed measurements into a shared energy account.
icon: code-merge
cover: ../../.gitbook/assets/monzov2-OG.png
coverY: -67.4265339626058
---

# V2.0 · Protocol architecture

A household and a solar cooperative can agree to pay for each watt-hour that crosses a meter. They need a way to agree on the meter, which readings have already been counted, and which history their agreement follows. They can do this even if they use different gateways, keep different archives and never use the same proving service.

The common record in v2 is small. For each M3ter, an Ethereum Rollup holds a cumulative energy account in whole watt-hours and the nonce of its last accepted action. Anyone can submit a proof that advances the record under the Rollup’s rules. A contract on that chain can then use the account directly. The tariff, the parties to the agreement and the decision to pay belong to the application.

## Follow one reading

1. **The device signs once.** Its signature covers a sequence number and an energy increment. The NFT owner chooses which key may speak for that meter on a particular Rollup. [Meter identity](../m3ters.md) · [Signed actions](data-payload-format.md)
2. **The publisher chooses how the reading travels.** A gateway can send the same action directly to a known prover and simultaneously publish it on shared networks. A prover that the household has never heard of can receive it there. The gateway can also preserve a copy at archive destinations it chooses. [Delivery and independent provers](running-a-prover.md) · [Archives and recovery](archives.md)
3. **A prover accounts for it.** Starting at the last accepted nonce, a prover collects consecutive signed actions and proves the change in watt-hours. Ethereum verifies the update against the Rollup’s current state and registered keys. A second delivery of the same action cannot advance that account again. [Verified energy state](state-evaluation-rollup.md)
4. **Each application chooses the history it uses.** The cooperative can pin a Rollup or follow an address published under an ENS name of its choice. A neighboring cooperative can make a different choice with the same meter hardware and message format. [Forks and fork choice](forks.md) · [Building on verified state](applications.md)

## Where trust enters

| Participant | What others can establish | What still depends on that participant |
| --- | --- | --- |
| Meter and NFT owner | The reading was signed by the key enrolled for the meter | The device is installed on the intended circuit and measures it accurately |
| Publisher, relay or archive | Anyone with the bytes and the relevant key can check the signature | Someone retains the bytes and makes them available |
| Prover | The chosen Rollup accepted a proof under its verification rules | Someone obtains the next consecutive readings and pays to submit a valid update |
| Application | Its chosen branch exposes an energy account at an identifiable Ethereum block | Its fork choice, finality policy and agreement determine what that account means for its users |

An independent implementation can replace any delivery service, storage provider or prover. To contribute to the same history it must preserve the signed bytes, follow the accounting rules and produce an update accepted by that Rollup. A change to those rules can be offered as a fork for participants to evaluate.
