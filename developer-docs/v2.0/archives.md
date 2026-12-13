---
description: How clients preserve original signed readings and make missing actions recoverable.
---

# Archives and recovery

A Rollup can tell a cooperative that its meter reached 8,400 Wh at nonce 100. It cannot give an auditor the signed bytes for reading 73. A proof lets a contract use a verified total without requiring every reader to store every action. An archive serves the different need of someone who wants to retrieve those actions later.

## Each client chooses what to preserve

A client can keep a local copy, publish to **Arweave**, pin to **IPFS**, write to **EthStorage**, upload to **Ethereum Swarm (EthSwarm)**, or use several destinations in parallel. Archival is opt-in at the client. A gateway can, for example, pin a signed batch to IPFS and submit the same batch to Arweave while delivering it to provers over gossip. Failure of an archive write need not delay proving or a write to another archive. None of these providers is a prerequisite for a valid Rollup commitment.

Useful redundancy means that another party can *find and retrieve* a copy after the original publisher goes offline. Keep the signed action bytes and the meter ID needed to look up their context. Share a way to locate copies by meter and nonce range, such as a published index of batch references. Store enough context to identify the relevant Rollup and key history. An archive receipt or content identifier alone gives a new participant little help discovering which readings are available. On IPFS, continued availability also depends on someone retaining or pinning the content. [IPFS persistence and pinning](https://docs.ipfs.tech/concepts/persistence/)

## Recover a missing reading

Suppose a prover has nonce 101 and 103. It can fetch the batch containing 102 from any available copy, extract the original action and verify the signature against the key applicable on its chosen branch. A mislabeled or altered record cannot fill the gap merely because an archive served it. Once the sequence is complete the prover can submit it under the usual rules. For a retrospective audit after a key rotation, check the key in effect at the historical commitment.

Settling a reading can end a publisher’s retry obligation on its chosen branch. How long to preserve it for an audit, an independent prover or a future fork is a separate choice. Publicly archiving identifiable readings can also expose a household’s consumption pattern. A participant can retain evidence privately or share it with selected auditors while still making the verified total available onchain.
