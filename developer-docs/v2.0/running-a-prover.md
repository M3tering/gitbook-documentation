---
description: Receive signed actions, diagnose nonce gaps and submit proven state changes.
---

# Running a prover

A prover subscribes to signed meter actions, validates them against the active Rollup and stores eligible readings in PostgreSQL. Its worker selects consecutive actions, executes the accounting program locally, requests a Groth16 proof from the SP1 network and submits the result to Ethereum. Anyone running a compatible prover can submit a valid update.

## Start a node

The `propter-polar-bear` release packages the API, worker and guest program. From a machine with Git and Docker Compose:

```sh
git clone --branch propter-polar-bear https://github.com/M3tering/Prover.git
cd Prover
./node setup
./node start
./node status
```

Select the target chain and Rollup during setup. To collect readings before paying for proofs, leave scheduled proving disabled. Paid operation needs ETH for the submitting wallet on the target chain and PROVE credits for its SP1 network account. The worker checks local execution limits, estimated transaction gas and funding before requesting a proof. Batch size depends on the readings and the node’s budgets. [Prover setup and configuration](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/README.md)

## Choose how readings arrive

A Console can publish a reading over all its configured paths concurrently. A prover can receive gossip from publishers that have never been given its URL. Configure matching destinations on the two sides. An empty destination disables that path.

| Path | Console publishes using | Prover receives using |
| --- | --- | --- |
| Direct HTTPS | `core/prover` and `PREFERRED_PROVER_NODE` | `HTTP_PORT` behind a TLS reverse proxy, route `POST /batch-payloads` |
| Streamr | `core/streamr` and `STREAMR_STREAM_ID`; publisher needs stream permission | `STREAM_ID`, subscribed to the same stream |
| Waku | `core/waku` and `WAKU_REST_URL` for the Console’s edge client | `WAKU_REST_URL` for the prover’s edge client, matching content topic (default `/m3tering/1/actions/raw`) |

Console groups pending actions by meter and can rebroadcast them until their nonces appear in finalized Rollup state. In a managed deployment central normally publishes for its gateways. During a central outage a gateway can publish the readings it handles through its own configured paths. Multiple deliveries are expected. The prover deduplicates by meter ID and nonce. [Console publishing and outage behavior](https://github.com/M3tering/Console/blob/ea7c785fa7aa9ac3ee610b55aacf44886e5faf32/docs/deployment-guide.md#publishing-readings-prover-streamr-waku)

HTTPS and Streamr carry the JSON action described in the [payload specification](data-payload-format.md). The reference Waku frame starts with an eight-byte big-endian meter ID followed by up to 100 signed 72-byte actions for that meter. The edge REST interface represents the frame as base64. [Waku receiver](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/services/ingestion/waku.js)

## Check a reading that has not settled

1. Read `nonce(id)` and `publicKey(id)` on the node’s **active Rollup**. Verify that the device signed under that key and that its action is newer than the stored nonce.
2. Run `./node gaps` to see missing ranges in the pending queue. If 11 is missing and 12 is queued, republish the original signed action 11. The device’s nonce and signature must match.
3. Run `./node status` and `./node logs worker` to inspect scheduling, funding or an outstanding SP1 request. `PROVE_INTERVAL_SECONDS` is an operator setting. For a daily schedule set it to `86400` and apply the configuration with `./node start`.
4. Follow `StateCommitted` or read the meter at a finalized block. A queued action, a successful HTTP response and a fulfilled proof request each precede on-chain settlement.

If an HTTPS batch receives `413`, send smaller groups. The API limits both the JSON body size and the number of actions. A `429` or a transient `503` can be retried with the same signed actions. Back up the database and proofs volume together so the worker can recover paid requests and signed transactions after a restart. [HTTP receiver](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/services/ingestion/http.js) · [Worker recovery](https://github.com/M3tering/Prover/blob/53998e9203e66c7b64f17251f27620ddfe0b4f8a/services/proving/scheduler.js)
