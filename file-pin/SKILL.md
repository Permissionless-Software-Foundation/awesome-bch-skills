---
name: file-pin
description: "Pin files to IPFS permanently on the PSFFPP network and pay for the hosting in Bitcoin Cash (BCH) with the file-stage-cli. Use when the user wants to pin a file or website, upload to IPFS, host a file long-term, find out what file hosting costs, check a pin status, or pay for an IPFS pin with BCH. Triggers on: file pinning, IPFS pin, pin a file, pin a website, pin with BCH payment, ipfs-file-stager, ipfs-file-pin-service, psffpp, psffpp.com, file hosting cost, getBchCost, payment-address, satsPerMb, proofOfBurnTxid, Pin Claim, stage a file, permanent file hosting."
---

# Pin Files on PSFFPP with BCH Payments

This skill teaches you how to pin a file (or a website's files) permanently on
the [PSFFPP](https://psffpp.com) IPFS network using the **file-stage-cli**, and
how to pay for that pinning in **Bitcoin Cash (BCH)**.

Pinning is paid for with **BCH satoshis**. The PSF-token burn of PS010 v1 is
retired: this is the **PS010 v2.0.0 BCH-only** flow.

## Prerequisites

- **Node.js v20+**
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

# Pin Claim transaction fee, in sats per byte (psffpp enforces a 500-sat floor)
FEE_RATE_SAT_PER_BYTE=1
```

`PIN_SERVICE_URL` can point at any instance of `ipfs-file-pin-service` that has
`PAYOUT_ADDRESS` and `SATS_PER_MB` configured. Examples:

- Local box: `http://192.168.1.84:5031`
- Public production: `https://pin.fullstack.cash`

The relevant endpoints are:

| Endpoint | Purpose |
| --- | --- |
| `GET {PIN_SERVICE_URL}/ipfs/payment-address` | The quote: `{ "address": "bitcoincash:q...", "satsPerMb": 5084 }` |
| `POST {PIN_SERVICE_URL}/ipfs/pin-claim` | Submit the Pin Claim for validation |
| `GET {PIN_SERVICE_URL}/ipfs/pin-status/{cid}` | Pin status |
| `GET {PIN_SERVICE_URL}/ipfs/view/{cid}` | View the pinned file |
| `GET {PIN_SERVICE_URL}/ipfs/download/{cid}` | Download the pinned file |

## The PS010 v2 Payment Flow

1. **Stage** the file on `ipfs-file-stager` to get a CID.
2. **Quote** the price: `GET /ipfs/payment-address` returns the payout address
   and `satsPerMb` (satoshis per MB per year).
3. **Pay** the required sats from a BCH wallet to that payout address. This is
   the **payment transaction**.
4. **Claim**: build a Pin Claim transaction whose OP_RETURN contains the raw
   32-byte **payment txid** in field 2:
   `6a04 00510000` + `<32-byte payment txid>` + `<cid>` + `<filename>`.
5. **Notify** the pin-service with `POST /ipfs/pin-claim`. The wire field that
   carries the payment txid is still named **`proofOfBurnTxid`**. The name is
   retained for compatibility: its value is the BCH payment txid, **not** a
   token burn. Never rename it.
6. **Check** `GET /ipfs/pin-status/{cid}` until `dataPinned` is true.

`pin-claim-file` performs all six steps in one command.

## Fee Schedule

The amount to pay is computed by `psffpp.requiredSatsBCH` from the file size and
`satsPerMb`:

```
requiredSats = max(
  ceil(fileSizeBytes * satsPerMb / 1000000),
  max(ceil(satsPerMb / 10), 546)
)
```

- Files are metered in **decimal MB** (`1 MB = 1,000,000 bytes`).
- There is a **locked 100 KB minimum charge** (`ceil(satsPerMb / 10)`).
- The minimum is bounded by the BCH **dust floor of 546 sats**, so a quote is
  always payable.
- The pin-service accepts payments within 98% of the required amount.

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
  File size:   1000000 bytes
  Rate:        5084 sats per MB
  Pay:         5084 sats
  Pay to:      bitcoincash:qrhmpdplkmr2lwf8ekusaxzqntx7c9hp9utzcvkjcr
```

Show the payout address and amount to the user before paying.

### 2. Create and Fund a Wallet

Create a wallet (only the Cash Address is printed):

```bash
node file-stage.js wallet-create -n agent -d "Agent pin payments"
```

Ask the user to send BCH to the printed **Cash Address**, then verify:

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
and the pin status. Save the CID and txids for the user.

### 4. Resume with a Claim (transactions already on-chain)

If the payment transaction and claim transaction already exist, submit only the
claim:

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

### 5. Check Pin Status

```bash
node file-stage.js pin-status -c bafybeic...
```

Key fields in the status record:

| Field | Meaning |
| --- | --- |
| `cid` | The pinned content |
| `validClaim` | Whether the service accepted the claim |
| `dataPinned` | Whether the file is pinned and downloadable |
| `proofOfBurnTxid` | The **BCH payment txid** (wire field name retained) |
| `claimTxid` | The Pin Claim transaction |
| `satsPaid` / `payoutAddress` | What was paid and where |

If the claim has expired, pin the file again with a new payment and claim.

### 6. Download or View the File

```bash
node file-stage.js download-file -c bafybeic...
```

The file is saved into `files/`. The same content is served at:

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
- The CLI never prints secrets. If you need to read a wallet file for debugging,
  read only the public address fields, never `mnemonic` or `privateKey`.

## Escalate When There Is No Funded Wallet

Do **not** loop creating wallets or retry a payment that cannot be funded. If
the wallet has insufficient BCH, the CLI stops before paying and reports the
wallet address and the shortfall.

Stop and escalate to the human/operator when:

- No wallet exists or is funded, and the user has not supplied BCH.
- The quote is unexpectedly large (confirm the file size and rate first).
- The pin-service returns HTTP 503 on `/ipfs/payment-address` (the operator has
  not set `PAYOUT_ADDRESS` / `SATS_PER_MB`; the service is failing closed).
- The claim is rejected for insufficient sats or a malformed txid.
- The transaction is not visible on-chain after a reasonable wait.

Report the wallet Cash Address, the quoted amount, and the failing command.

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| `did not return a payout address` | Pin-service not configured; use another `PIN_SERVICE_URL` or escalate. |
| `Insufficient BCH` | Fund the wallet's Cash Address; then rerun `pin-claim-file`. |
| `File not found` | Put the file in `file-stage-cli/files/` first. |
| Claim rejected `F5: insufficient sats` | The payment was below the quote (or stale rate). Re-quote and pay again. |
| `File has not been pinned yet` | The service has not finished downloading/pinning. Wait and retry `pin-status`. |
| Network / timeout errors | The configured `WALLET_URL` or pin-service is down. Try again or switch back ends. |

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
| Submit an existing claim | `node file-stage.js pin-claim -p <payTxid> -t <claimTxid> -f <file> -a <addr> -c <cid>` |
| Pin status | `node file-stage.js pin-status -c <cid>` |
| Download pinned file | `node file-stage.js download-file -c <cid>` |
| Latest pins | `node file-stage.js pin-latest -p 1` |

## Block Explorers

- Payment / claim transactions: `https://bch.loping.net/tx/<txid>`
- Pin claims on the network: `https://psffpp.com` and `https://explorer.psffpp.com`
