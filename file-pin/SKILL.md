---
name: file-pin
description: "Pin files to IPFS permanently on the PSFFPP network and pay for the hosting in Bitcoin Cash (BCH) with the file-stage-cli. Use when the user wants to pin a file or website, upload to IPFS, host a file long-term, find out what file hosting costs, check a pin status, verify a Pin Claim on-chain, or pay for an IPFS pin with BCH. Triggers on: file pinning, IPFS pin, pin a file, pin a website, pin with BCH payment, PSFFPP, psffpp.com, PS010, Pin Claim, pin-quote, psffpp-payments, proofOfBurnTxid, file hosting cost, satsPerMb, requiredSats, permanent file hosting, verify a pin, lighthouse gateway."
---

# Pin Files on PSFFPP with BCH Payments

This skill teaches you how to pin a file (or a website's files) permanently on
the [PSFFPP](https://psffpp.com) IPFS network using the **file-stage-cli**, and
how to pay for that pinning in **Bitcoin Cash (BCH)**.

Pinning is paid for with **BCH satoshis**. The PSF-token burn of PS010 v1 is
retired: this is the **PS010 v2.0.0 BCH-only** flow. Two transactions are
involved — a **payment** and a **claim** — and the claim is what makes the pin
verifiable by anyone.

## Prerequisites

- **Node.js v20+**
- **Mainnet only.** There is no testnet or chipnet flow. Everything in this
  stack refuses non-`bitcoincash:` addresses, and a `bchtest:`/`bchreg:`
  address is a sign you are pointed at the wrong network — stop, do not retry.
- The `file-stage-cli` repository cloned and dependencies installed:

```bash
git clone https://github.com/Permissionless-Software-Foundation/file-stage-cli
cd file-stage-cli
npm install
cp .env.example .env
```

All commands below are run from the **file-stage-cli project root**:

```bash
node file-stage.js <command> [options]
```

## Configuration

The `.env` file tells the CLI which services to use:

```bash
# Minimal-slp-wallet back end (blockchain data + broadcast)
WALLET_URL=https://free-bch.fullstack.cash
INTERFACE=consumer-api

# ipfs-file-pin-service: quotes the pin, validates the claim, pins the file
PIN_SERVICE_URL=http://localhost:5031

# ipfs-file-stager: uploads/stages the file so the pin-service can find it
STAGE_SERVICE_URL=http://localhost:5040

# Pin Claim transaction fee, in sats per byte (a 500-sat floor is enforced)
FEE_RATE_SAT_PER_BYTE=1
```

`PIN_SERVICE_URL` can point at any `ipfs-file-pin-service` instance with
`PAYOUT_ADDRESS` and `SATS_PER_MB` configured. Examples: `http://192.168.1.84:5031`
(local), `https://pin.fullstack.cash` (public).

**Both service URLs must be reachable before you start.** `pin-claim-file`
stages the file on `STAGE_SERVICE_URL` first; if the stager is down the command
fails at step one with an error that names `ipfs-file-stager` /
`STAGE_SERVICE_URL` explicitly. Check reachability up front
(`curl -s -o /dev/null -w '%{http_code}' "$STAGE_SERVICE_URL"`)
rather than debugging it later.

| Endpoint | Purpose |
| --- | --- |
| `GET {PIN_SERVICE_URL}/ipfs/payment-address` | The quote: `{ "address": "bitcoincash:q...", "satsPerMb": 5084 }` |
| `POST {PIN_SERVICE_URL}/ipfs/pin-claim` | Submit the Pin Claim for validation |
| `GET {PIN_SERVICE_URL}/ipfs/pin-status/{cid}` | Pin status |
| `GET {PIN_SERVICE_URL}/ipfs/view/{cid}` | View the pinned file |
| `GET {PIN_SERVICE_URL}/ipfs/download/{cid}` | Download the pinned file |

## Connecting to Working Infrastructure

The CLI is only as good as the services it is pointed at. These are the paths
that are known to work.

### Wallet and blockchain access

`minimal-slp-wallet` can reach the blockchain through two interfaces.

| Path | Configuration | What actually happens |
| --- | --- | --- |
| Default, proven and operational | `WALLET_URL=https://free-bch.fullstack.cash`, `INTERFACE=consumer-api` | The wallet talks to an `ipfs-bch-wallet-consumer` REST gateway. That gateway proxies wallet commands over the PSF IPFS network to an `ipfs-bch-wallet-service` instance. |
| Exception | `INTERFACE=rest-api`, `restURL: 'https://bch.fullstack.cash/v6'` | Talks directly to `psf-bch-api` over plain REST. No IPFS in the path. |

The default path — the `consumer-api` interface pointed at
`https://free-bch.fullstack.cash` — is the one to use for wallet and blockchain
access. Switch to the `rest-api` exception when you specifically want a single
REST host and no IPFS hop.

### Local consumer fallback

When the public gateway (`https://free-bch.fullstack.cash`) is down, run your
own `ipfs-bch-wallet-consumer` locally and point the wallet at it:

```bash
# in the ipfs-bch-wallet-consumer repo
npm start            # defaults to port 5005
```

```bash
WALLET_URL=http://localhost:5005
INTERFACE=consumer-api
```

A local consumer discovers any reachable `ipfs-bch-wallet-service` on the PSF
IPFS network, so it does not depend on the public gateway being up.

### Endpoint layout

| Endpoint | Role |
| --- | --- |
| `https://file-stage.fullstack.cash` | Public stager — the value for `STAGE_SERVICE_URL`. |
| Consumer gateway | Pin ops (quote / claim / status / view) proxied over IPFS to a pin-service. |
| `192.168.1.84:5031` | `ipfs-file-pin-service`, direct. LAN only, not public. |
| `192.168.1.84:5040` | `ipfs-file-stager`, direct. LAN only, not public. |

Pin operations reach a pin-service two ways: through a consumer gateway that
proxies them over IPFS, or — in dev — directly at the Cash Box LAN endpoints.
The LAN endpoints are only reachable from the local network; nothing outside it
can use them.

### `.env` for the public path

The `.env` block under Configuration shows the LAN dev values. For the public
path use the stager plus whichever pin-service route you have:

```bash
# Public stager, reachable from anywhere
STAGE_SERVICE_URL=https://file-stage.fullstack.cash

# Pin ops: a consumer gateway that proxies over IPFS ...
PIN_SERVICE_URL=<consumer-gateway>

# ... or, in dev, the Cash Box LAN pin-service
# PIN_SERVICE_URL=http://192.168.1.84:5031
```

### If a hop is down

| Failure | Recovery |
| --- | --- |
| consumer down | Use a local consumer (`http://localhost:5005`) or the `rest-api` exception. |
| stager down | `pin-claim-file` fails at step one with an error that names `ipfs-file-stager` / `STAGE_SERVICE_URL` explicitly. Check reachability (`curl -s -o /dev/null -w '%{http_code}' "$STAGE_SERVICE_URL"`), set `STAGE_SERVICE_URL` to a live stager, and retry. |

## The PS010 v2 Payment Flow

1. **Stage** the file on `ipfs-file-stager` to get a CID. Staging is free and
   pins nothing.
2. **Quote** the price: `GET /ipfs/payment-address` returns the payout address
   and `satsPerMb` (satoshis per MB per year).
3. **Pay** the required sats from a BCH wallet to that payout address. This is
   the **payment transaction**.
4. **Claim**: build a Pin Claim transaction whose OP_RETURN carries the raw
   32-byte **payment txid** in field 2:
   `6a04 00510000` + `<32-byte payment txid>` + `<cid>` + `<filename>`.
5. **Notify** the pin-service with `POST /ipfs/pin-claim`, which binds the
   payment to the CID and pins the file.
6. **Check** `GET /ipfs/pin-status/{cid}` until `dataPinned` is true, then
   **download** the file to prove retrieval actually works.

`pin-claim-file` performs all six steps in one command.

### Payment txid and claim txid are not the same transaction

Two transactions, two fees, usually mined in the same block if you are quick:

| Transaction | What it does | Where it appears |
| --- | --- | --- |
| **Payment** | Moves the quoted sats to the operator's payout address | `paymentTxid` |
| **Claim** | OP_RETURN binding that payment txid to the CID and filename | `claimTxid` |

A report that names only one of them has reported nothing a third party can
verify. Save both, plus the CID.

### Why the wire field is still called `proofOfBurnTxid`

The pin-service, the `psffpp` client library, `psf-slp-indexer`, and the
pin-service Mongo schema all use the field name **`proofOfBurnTxid`** from
PS010 v1, when the payment really was a token burn. In the v2 BCH flow the
field's value **MUST be the BCH payment txid** — PS010 v2.0.0 specifies the
value, and the old name was kept so deployed indexers and consumers do not
break.

Consequences for you:

- `POST /ipfs/pin-claim` takes the payment txid in `proofOfBurnTxid`. Never
  rename it, and never send a claim txid in it.
- `pin-status` returns `proofOfBurnTxid` = the **payment txid**, next to a
  separate `claimTxid`. A reader who assumes "burn" will misread the record;
  say plainly that no burn is happening in v2.

## Fee Schedule

PS010 v2.0.0 (amended 2026-12-24) prices a pin at two terms:

```
requiredSats = max( ceil(fileSizeBytes * satsPerMb / 1000000),   # metered charge
                    4000 )                                       # flat 4,000-sat minimum payment
```

- Files are metered in **decimal MB** (`1 MB = 1,000,000 bytes`).
- There is a **flat 4,000-sat minimum payment**, so small files do not price at
  dust. It replaces the old 100 KB floor and the 546-sat dust bound (which it
  subsumes: 4,000 > 546).
- `satsPerMb` is unchanged. At the 2026-12-23 Gen-7 council epoch rate of
  **5,700 sats/MB** the 4,000 floor binds below **701,754 bytes**
  (4,000 × 1e6 / 5,700). At an example rate of 5,084 sats/MB it binds below
  786,782 bytes. A zero rate yields 0 (no charge).
- Validation (PS010 §7) accepts payments down to
  `max(floor(required * 0.98), 4000)` — the 98% tolerance never dips below the
  4,000 floor. Below that the claim is rejected with `F5: insufficient sats`.
- The client-side helper `requiredSatsBCH()` in `psffpp` 1.6.0 implements this
  schedule, so `pin-quote` prints the payable amount. That is why `pin-quote`
  output is **payable, not merely priced**.
- The claim transaction pays its own mining fee, floored at **500 sats**
  (`CLAIM_FEE_FLOOR_SATS`), scaled by `FEE_RATE_SAT_PER_BYTE` for congestion.
- `minimal-slp-wallet` adds a **2,000-sat PSF tip** output to every `sendBCH`
  call, unconditionally (`PSF_DONATION` in `lib/send-bch.js`), and
  `pin-claim-file` pays through that path. It is neither a fee nor a burn, and
  on a file at the 4,000-sat minimum payment it is half the pin itself.
  Budget for it, and name it when you report transaction outputs.

Do not add your own floor or rounding. Use `pin-quote`; it applies the schedule.

## Core Workflows

### 1. Get a Quote (free, no payment)

```bash
node file-stage.js pin-quote -f myfile.json
```

For a file that is not on this machine, quote by size in bytes:

```bash
node file-stage.js pin-quote -b 1048576
```

Output:

```
Pin quote (PS010 v2, BCH payment):
  File size:   1048576 bytes
  Rate:        5084 sats per MB
  Pay:         5331 sats
  Pay to:      bitcoincash:qrhmpdplkmr2lwf8ekusaxzqntx7c9hp9utzcvkjcr
```

Small files hit the flat 4,000-sat minimum payment: a 64 KB file quotes
**4,000 sats** at 5,700 sats/MB (65,536 × 5,700 / 1e6 ≈ 374 sats, lifted to the
floor), and at 5,084 sats/MB the floor still binds below 786,782 bytes.

**Always quote before paying**, and **show the payout address and amount to
the user before paying**. The quote is the only thing that reflects the
*currently announced* rate; quoting from a remembered constant is how you
underpay and get the claim rejected with `F5: insufficient sats`.

The service accepts payments within **98%** of the required amount, but never
below the 4,000-sat minimum payment: `satsPaid >= max(floor(required * 0.98), 4000)`
(PS010 §7 step 4) — a rounding allowance, not licence to underpay. Below that
floor the claim is rejected with `F5: insufficient sats`, and the error names
both the required amount and the floor.

Where the quote comes from, today and next: the rate and payout address are the
*operator's announced* values, served by `getPaymentAddress()` from the
pin-service configuration. PS010 Phase 2 moves them into the on-chain registry
epoch (a PS009 multisig-approved `satsPerMb` and pool address). Until that
ships, do not describe the registry as authoritative for quotes.

### 2. Create and Fund a Wallet

```bash
node file-stage.js wallet-create -n agent -d "Agent pin payments"
```

Only the Cash Address is printed. Ask the user to send BCH to it, then verify:

```bash
node file-stage.js wallet-balance -n agent
```

### 3. Pin a File (full loop)

Put the file in the `files/` directory, then run:

```bash
cp ./myfile.json files/
node file-stage.js pin-claim-file -f myfile.json -n agent
```

- `-f` file name in `files/` (required)
- `-n` wallet that pays the pin plus the claim transaction fee (required)
- `-c` CID of an already-staged file (optional; skips the upload)

The command prints the CID, payment txid, claim txid, the pin-service response,
and the pin status. Save the CID and both txids.

### 4. Recover a Halved Claim (payment on-chain, claim not)

If the payment broadcast but the claim did not — or the pin-service rejected
the notification — do **not** pay again. The claim transaction can be submitted
on its own:

```bash
node file-stage.js pin-claim \
  -p <payment-txid> \
  -t <claim-txid> \
  -f myfile.json \
  -a bitcoincash:q... \
  -c <cid>
```

- `-p` BCH payment txid (sent as `proofOfBurnTxid` on the wire, required)
- `-t` claim txid (required)
- `-f` filename (required)
- `-a` BCH address that submitted the claim (required)
- `-c` CID (required)

This is a recovery path, not an alternative starting point: both transactions
must already exist on-chain.

### 5. Check Pin Status

```bash
node file-stage.js pin-status -c bafybeic...
```

| Field | Meaning |
| --- | --- |
| `cid` | The pinned content |
| `validClaim` | Whether the service accepted the claim |
| `dataPinned` | Whether the service reports the file as pinned |
| `proofOfBurnTxid` | The **BCH payment txid** (name retained for compatibility) |
| `claimTxid` | The Pin Claim transaction |
| `satsPaid` / `payoutAddress` | What was paid and where |

If the claim has expired, pin the file again with a new payment and claim.

**Cross-check by payment txid (no operator access, wallet-less).** The public consumer
serves the same record keyed by the **payment** txid — this is the explorer `/tx` receipt:

```bash
curl -s https://free-bch.fullstack.cash/ipfs/pin-by-payment/<paymentTxid>
# → { schemaVersion:1, paymentTxid:"...", cid:"bafkrei…", claimTxid:"...",
#     pinStatus:"pinned", pinned:true, paid:<sats>, payoutAddress:"..." }
# unknown txid → 404 / malformed → 422, both JSON { success:false, status, message }
```

### 6. Download — the only real proof

```bash
node file-stage.js download-file -c bafybeic...
```

`pin-status` reports what the service believes. `download-file` is the
assertion that it is true **against the pin-service you are configured to use**.
If the download fails, the pin is not (yet) usable, whatever the status says.
The same content is served at:

```
{PIN_SERVICE_URL}/ipfs/view/{cid}
{PIN_SERVICE_URL}/ipfs/download/{cid}
```

### 7. Stage Only

```bash
node file-stage.js file-upload -f myfile.json
```

Uploads the file to the stager and prints the CID. Staging is free; it does not
pin anything on its own.

### 8. List Recent Pins

```bash
node file-stage.js pin-latest -p 1
```

## Verifying a Pin Without Access to the Operator

The claim is public, so a pin can be checked by a stranger. Given a CID, a
claim txid, and a URL serving the content:

```bash
# 1. Fetch the bytes and hash them.
curl -sL https://gateway.lighthouse.storage/ipfs/<CID> -o pin.bin
sha256sum pin.bin

# 2. Decode the claim's OP_RETURN: lokad + 32-byte payment txid + CID + filename.
#    A block explorer showing vout[0] as nulldata is enough — no wallet needed.
```

Two checks make the loop close:

- The **sha256** of the downloaded bytes must equal the digest inside the CID
  (CIDv1, codec `0x55` raw, multihash `0x12` sha2-256, then the 32-byte digest).
- The **payment txid inside the claim's OP_RETURN** must be the txid of the
  payment that paid the quoted payout address, byte for byte.

**Receipt by payment txid (fastest, no wallet).** The verifiability route
answers the whole question with one request: `GET /ipfs/pin-by-payment/:txid` on
the public consumer (`https://free-bch.fullstack.cash`), also rendered by the
explorer at `/tx/<txid>`, returns the pinned CID, `pinStatus`, `pinned`,
`paid` and `claimTxid`. A record whose `pinStatus` is `pinned`, whose `cid`
matches the claimed bytes, and whose `paid` matches the quoted amount is
independently verifiable by anyone — the operator need not be involved.

### Worked example (historical, 2026-11-26)

This claim was produced four days before the v2.0.0 freeze using the same
builder path, so it demonstrates *the §5.1 layout that v2.0.0 normatively
specifies* — it is not itself "a v2.0.0 claim".

| Item | Value |
| --- | --- |
| CID | `bafkreievby65vydodeliryzl2dkxfc4y5ig7rtsbkangzifpqiryh5xb64` |
| Size / type | 383,058 bytes, JPEG 1280x960 |
| sha256 | `950e3ddae06e191688e32bd0d5728b98ea0df8ce41501a6ca0af822383f6e1f7` (= the CID digest) |
| Payment txid | `4561049fd15dc042eec7e85f5e5a7140ea2560cdf4b998d42919ac502e04c6d4` |
| Claim txid | `8638b884e169f8914fd3ca301554dfae5e26eb1d09e986c7f0a33052bc8ed561` |
| Block | 979,100 (both transactions) |
| Paid | 1,948 sats to the quoted payout address |

Claim `vout[0]`, decoded:

```
6a04 00510000   lokad + protocol marker
20 <32-byte payment txid>   byte-identical to the payment txid above
3b <59-byte CID>            bafkreievby65...5xb64
1d <29-byte filename>       photo_2026-10-09_08-05-45.jpg
```

The payment tx has three outputs: 1,948 sats to the payout address, 2,000 sats
to the wallet's default PSF tip address, and change. The tip is neither a fee
nor a burn.

**What this proves, and what it does not.** Provenance is on-chain and
permanent. Retrieval works from the node that was paid, and — for this artifact
— from a public gateway, because the operator configured Lighthouse mirroring.
That last part is a **per-operator** guarantee, not a protocol one: a pin-service
mirrors only when `LIGHTHOUSE_API_KEY` is set. Say "this operator mirrors",
never "PSFFPP guarantees a gateway".

## Wallet Security

Wallet files are stored at `file-stage-cli/.wallets/<name>.json` with
`chmod 600`, and `.wallets/` is git-ignored. Each file contains the mnemonic and
private key that control the funds.

- **Never print, log, echo, or copy the mnemonic or private key** into chat,
  shell history, logs, notes, or memory files.
- Never create a wallet file outside `.wallets/`.
- Show the user only public data: the Cash Address, balance, txids, and CIDs.
- Warn the user to back up the wallet file. The mnemonic is the only recovery
  path.
- The CLI never prints secrets. If you must read a wallet file for debugging,
  read only the public address fields, never `mnemonic` or `privateKey`.

## Guardrails

- **Quote, then decide — never auto-pay.** A quote is free and pre-payment, so
  a skill may quote and report. It must not broadcast a payment without the
  user having seen the payout address and the amount.
- **Serialise pin operations.** Never run two `pin-claim-file` / `pin-claim`
  runs concurrently against the same wallet. Both select from the same UTXO
  set and one will die with `txn-mempool-conflict (code 18)`. Wait ~20 s and
  retry serially.
- **Mainnet only.** No testnet, no chipnet.
- **Quote immediately before paying.** Rates are announced on-chain and change.
- **Do not invent prices.** If the pin-service returns HTTP 503 on
  `/ipfs/payment-address`, the operator has not set `PAYOUT_ADDRESS` /
  `SATS_PER_MB`; the service is failing closed. Escalate — do not fall back to
  a hardcoded rate.

## Escalate When There Is No Funded Wallet

Do **not** loop creating wallets or retry a payment that cannot be funded. If
the wallet has insufficient BCH, the CLI stops before paying and reports the
wallet address and the shortfall.

Stop and escalate to the human/operator when:

- No wallet exists or is funded, and the user has not supplied BCH.
- The quote is unexpectedly large (confirm file size and rate first).
- The pin-service returns HTTP 503 on `/ipfs/payment-address`.
- The claim is rejected for insufficient sats or a malformed txid.
- The transaction is not visible on-chain after a reasonable wait.
- `dataPinned` is true but `download-file` keeps failing — that is an operator
  problem (peering, stager, relay), not something to fix by paying again.

Report the wallet Cash Address, the quoted amount, and the failing command.

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| Failure at step one, error mentions no staging | `STAGE_SERVICE_URL` unreachable or unset; check `.env` and service health. |
| `did not return a payout address` | Pin-service not configured; use another `PIN_SERVICE_URL` or escalate. |
| `Insufficient BCH` | Fund the wallet's Cash Address; then rerun `pin-claim-file`. |
| `File not found` | Put the file in `file-stage-cli/files/` first. |
| `txn-mempool-conflict (code 18)` | Two pins spent the same UTXO. Serialise; retry the failed one after ~20 s. |
| Claim rejected `F5: insufficient sats` | Payment was below the quote (or stale rate). Re-quote and pay again. |
| `File has not been pinned yet` (from `download-file`) | Service has not finished downloading/pinning. Wait, then retry `pin-status` and `download-file`. |
| `dataPinned` true, download fails | Retrieval problem on the operator side (peers/relay/stager). Escalate; do not re-pay. |
| Network / timeout errors | `WALLET_URL` or pin-service is down. Try again or switch back ends. |

## Quick Reference

| Task | Command |
| --- | --- |
| Quote a pin (file) | `node file-stage.js pin-quote -f <file>` |
| Quote a pin (bytes) | `node file-stage.js pin-quote -b <bytes>` |
| Create wallet | `node file-stage.js wallet-create -n <name> -d "<desc>"` |
| List wallets | `node file-stage.js wallet-list` |
| Wallet addresses | `node file-stage.js wallet-addrs -n <name>` |
| Wallet balance | `node file-stage.js wallet-balance -n <name>` |
| Send BCH | `node file-stage.js send-bch -n <name> -a <addr> -q <bch>` |
| Stage a file | `node file-stage.js file-upload -f <file>` |
| Pin a file (full loop) | `node file-stage.js pin-claim-file -f <file> -n <name>` |
| Recover a halved claim | `node file-stage.js pin-claim -p <payTxid> -t <claimTxid> -f <file> -a <addr> -c <cid>` |
| Pin status | `node file-stage.js pin-status -c <cid>` |
| Download pinned file | `node file-stage.js download-file -c <cid>` |
| Latest pins | `node file-stage.js pin-latest -p 1` |

## Related Repositories

| Repo | Contains |
| --- | --- |
| `file-stage-cli` | The CLI used above (`pin-quote`, `pin-claim-file`, `pin-claim`, `pin-status`, `download-file`) |
| `psffpp-payments` | `lib/pool-registry/pricing.js` (normative `requiredSats`), `scripts/compute-sats-per-mb.mjs`, `scripts/announce-registry.mjs`, `docs/required-sats.md` |
| `psf-msg-wallet` | Wallet-agnostic `file-pin` path: pays, then publishes, and prints `paymentTxid:` and `claimTxid:` |
| `specifications` | PS010 v2.0.0 (§3.2 pricing, §5.1/§5.2 claim layout) and PS009 v2 |
| `psf-multisig-approval` | PS009 v2 reference implementation — `npm test` → **195 passing** at `0c477d1` (176 literal `it()` calls; the vectors and registry-epochs suites loop fixtures, so more tests execute than are written) |

## Block Explorers

Scriptable (safe for an agent to call and parse):

- `https://api.blockchair.com/bitcoin-cash/dashboards/transaction/<txid>` —
  block height, timestamp, size, and each `vout` with value, address, `type`
  and `script_hex`. The claim's `vout[0]` is `type: "nulldata"`; the OP_RETURN
  comes back as hex, so decode the pushdata yourself. This is how the worked
  example above was checked.
- `https://api.blockchair.com/bitcoin-cash/raw/transaction/<txid>` — returns both
  `raw_transaction` (hex) and `decoded_raw_transaction`, whose
  `vout[n].scriptPubKey` carries `asm`, `hex` and `type`.

**Parse `script_hex`, treat `asm` as a sanity check only, never as protocol
data.** Blockchair renders the lokad `00510000` as the bare number `20736` in
`asm` — it mangles exactly the four bytes a verifier greps for. The CID and
filename pushes render correctly as hex, so the output looks half-decoded and
trustworthy, and someone who greps `asm` for `00510000`, finds nothing, and
concludes the claim is malformed is wrong. Second trap on the same endpoint:
for a `nulldata` output, `recipient` is a Blockchair pseudo-id (`d-b8ae12…`),
not a CashAddr — only ordinary outputs carry an address there.

For humans:

- `https://bch.loping.net/tx/<txid>` — readable, but behind an Anubis bot
  challenge. A scripted `curl` receives **HTTP 200 with an HTML "Making sure
  you're not a bot!" page**, not transaction data, so an agent can appear to
  succeed while parsing nothing. Never rely on it programmatically.
- Pin claims on the network: `https://psffpp.com` and
  `https://explorer.psffpp.com`.
