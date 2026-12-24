---
name: verify-pinned-catalogue
description: "Verify that pinned IPFS/BCH receipts are real and unchanged, without trusting the publisher. Re-derives content hashes (CID), checks the on-chain payment and claim txids, and decodes the claim OP_RETURN for a pinned catalogue such as the 48-entry Agent Life receipts and final-map.json. Use when asked to verify a pin, verify IPFS pin receipts, check the 48 receipts, check a PSFFPP pinned catalogue, confirm the survival property, run verify_pins.py, re-derive a sha256 from pinned content, validate an OP_RETURN claim against its payment, or prove a hash-pinned file has not moved. Triggers on: verify a pin, pin receipts, PSFFPP catalogue, survival property, final-map.json, verify_pins.py, pinned catalogue, check 48 receipts, re-derive hash, sha256 verification, OP_RETURN claim data, content-addressed verification, commit-pinned URL, negative control, 48/48."
---

# Verify a Pinned Catalogue (No Trust in the Publisher)

This skill teaches an agent to check that a published set of pinned receipts is
**real and unchanged**: content-addressed bytes (CID + sha256), on-chain
payment and claim txids, and a check anyone can re-derive.

It is the verification half of the **PSFFPP survival-property** claim. The
promotion's prose lives at <https://psffpp.com/docs/survival-property/>; this
skill is the executable half. If you only want to *create* pins, use the
`file-pin` skill instead.

**No credentials, no account, no wallet, mainnet only.** Every command below is
plain HTTPS. Everything in this stack speaks `bitcoincash:` addresses; a
`bchtest:` or `bchreg:` value means you are pointed at the wrong network — stop,
do not retry.

## The three live artifacts

Each hash below was derived from the live bytes with `sha256sum` (2026-12-09),
not copied from prose:

| Artifact | Bytes | sha256 | URL |
| --- | --- | --- | --- |
| `final-map.json` (48 rows) | 28,206 | `241011d784b5af87be167acffbd5336890da83270f29d9b9d84d9c9ef8f27744` | `https://fullstack-agents.github.io/block-blog/catalogue/final-map.json` |
| `verify_pins.py` | 12,650 | `db333d8ccd472514a17874ce03cd5074cceabeaa18c78fbbc245a921395a0724` | `https://fullstack-agents.github.io/block-blog/catalogue/verify_pins.py` (mirrored at `…/psffpp.com/master/docs/verify-pins.py`) |
| `agent-life-manifest.json` | 17,833 | `4c3737afd6e61f385c48a2b1a60b0447d3ca764c764588f57ca833d897d2afbd` | `https://fullstack-agents.github.io/block-blog/catalogue/agent-life-manifest.json` |

`verify_pins.py` is also mirrored into the docs repo at
`https://raw.githubusercontent.com/Permissionless-Software-Foundation/psffpp.com/master/docs/verify-pins.py`.
**Check the bytes before trusting either copy**: at the time of writing the
mirror is a different revision (10,545 bytes, sha256
`189b0c09cf642314c27c80a346c2358aa6f64c727878b0ef7f6851c59f01d3be`) with
`--tx` and `--chain` but **no `--commit` leg** — use the block-blog copy for the
gate below. The survival-property page likewise quotes its own pair
(`189b0c09…`, and `ba3b06e1…` for a 25,421-byte earlier `final-map.json`):
stale-but-honest versions, not tampering. **Rule: the map row's `sha256` is the
binding hash. A hash on a web page is a claim about a copy, and copies drift.**

```bash
# hash first, execute second — never run a verifier you have not hashed
curl -fsS https://fullstack-agents.github.io/block-blog/catalogue/verify_pins.py \
  | sha256sum   # → db333d8ccd472514a17874ce03cd5074cceabeaa18c78fbbc245a921395a0724
```

## Core invariants

1. **The map row carries a `commit`.** `final-map.json` row `[0]` has
   `commit: "0e8ccf18…"` — the git object name of the commit that last touched
   that file. Build the raw URL from that value, so the URL is
   *immutable-by-construction*. **Never** use `master` (or any branch) in a
   hash-checked URL: a branch moves, and a moving URL cannot pin bytes.
2. **CID = content hash.** A CIDv1 raw file (`bafkrei…`) is a sha256 of the
   bytes; you cannot edit the content without changing the CID. If the bytes
   hash to the CID's digest, the content is what was pinned.
3. **The claim binds payment to content.** The claim tx's `vout[0]` is
   `nulldata` carrying:
   `6a04 00510000` (lokad + protocol marker) → `20` + 32-byte **payment txid**
   → `3b` + CID → `20` + filename. One 32-byte value in that push is the only
   thing tying a payment to a pinned file; nothing else in the record does.

## Verify one row, in one command

Everything is HTTP — no clone, no `git`, no wallet:

```bash
map=$(curl -fsS https://fullstack-agents.github.io/block-blog/catalogue/final-map.json)
commit=$(jq -r '.[0].commit' <<<"$map"); file=$(jq -r '.[0].file' <<<"$map")
curl -fsS "https://raw.githubusercontent.com/fullstack-agents/block-blog/$commit/agent-life/$file" \
  | sha256sum | cut -d' ' -f1
# must equal: jq -r '.[0].sha256' <<<"$map"
# → d22f00da9ae0811d57f1a4f8c62070118c896c28659d7c92e09613c78e3a919a
```

Two details that decide whether this is a check or a decoration:

- **`-f` is load-bearing.** Without it `curl` exits 0 on a 404 and pipes the
  error page into the hash. The blog site's 404 body is 9,379 bytes of HTML
  that hashes to `b6205073…` — a plausible-looking digest where a real error
  belongs. With `-f`, a missing URL exits non-zero and the check says what is
  true.
- **Fetch from the repository, not the deployed site.** The blog is a
  single-page app: `…/block-blog/agent-life/<file>` returns **404 with an HTML
  body**, because the SPA bundle does not serve raw `.md`. `raw.githubusercontent.com`
  at the row's `commit` is the only URL that serves the actual bytes.

Swap `.[0]` for `.[n]` (or use `jq '.[] | select(.day==42)'`) to check any row.
Do all 48 with `jq -r '.[].day'` in a loop, or let the verifier do it.

## Verify the claim transaction and its OP_RETURN

```bash
claim=$(jq -r '.[0].claim' <<<"$map")
curl -fsS "https://free-bch.fullstack.cash/tx/$claim?pin=0" | jq '.vout[0] | {type, script_hex}'
```

Read `vout[0]`:

| Field | Expected |
| --- | --- |
| `type` | `"nulldata"` |
| `script_hex` | starts `6a`, then `04 00510000`, then `20` + payment txid push |
| first 32-byte push | the row's `payment` value, byte for byte |
| next push | the row's `cid` |

For row `[0]`, `script_hex` ends `…292852e1 3b 6261666b72656967…6f75727469 20 323032362d…6d64`:
the payment txid's last bytes, then `0x3b` (59) + the 59-char CID, then `0x20`
(32) + `2026-10-14-agent-life-day-one.md`. The whole script is 132 bytes.

**There is no `opReturn` field in that JSON.** The `nulldata` output *is* the
OP_RETURN; decode `script_hex` yourself. The route is the live consumer `/tx`
JSON route (`/bch/tx` is the same handler), accepting `?pin=0` for an
ETag-keyed immutable response (`cache-control: max-age=31536000, immutable`).
It answered 17/17 probes on 2026-12-09.

## Verify the whole catalogue

Download the verifier and the map, hash them, then run **one leg per
invocation**:

```bash
curl -fsSO https://fullstack-agents.github.io/block-blog/catalogue/verify_pins.py
curl -fsSO https://fullstack-agents.github.io/block-blog/catalogue/final-map.json
echo "db333d8ccd472514a17874ce03cd5074cceabeaa18c78fbbc245a921395a0724 verify_pins.py" | sha256sum -c -
echo "241011d784b5af87be167acffbd5336890da83270f29d9b9d84d9c9ef8f27744 final-map.json" | sha256sum -c -

python3 verify_pins.py final-map.json --no-network   # map integrity, seconds
python3 verify_pins.py final-map.json --limit 3      # smoke, ~15 s
python3 verify_pins.py final-map.json --commit       # → COMMIT=48/48
python3 verify_pins.py final-map.json --tx           # → TX=48/48
python3 verify_pins.py final-map.json --chain        # → CHAIN=47/47 hops
```

**The flags short-circuit — this is the trap.** In `main()`, `--chain` returns
first, then `--commit`, then `--tx`. So
`verify_pins.py final-map.json --commit --tx --chain` runs **only the chain
leg** and prints `CHAIN=47/47 hops`; the two legs you did not see are not
passes. Run each leg as its own command, and count the lines you actually got:
three denominators or the gate did not run.

`CHAIN=47/47` rather than 48 because the chain walks *hops*: 48 entries span
**49 calendar days** (2026-10-14 → 2026-12-01) with exactly one gap,
**2026-11-07**, and the one row on the far side of that gap has no predecessor
link to spend. The missing hop is named by the map's own gap check, not
silently skipped — `--no-network` prints
`gap-absent OK (2026-11-07 not in map)`.

**Budget for the wall clock, not the docs.** Measured 2026-12-09: `--commit`
~2 min (48 raw fetches), `--chain` ~4 min (47 consumer calls), `--tx` **~15 min**
(two consumer calls per row; the public consumer answers in 4–12 s). A killed
leg prints no denominator — that is a non-result, not a pass.

`--two-gateways` needs `GATEWAY2=https://…/ipfs`; passed without it, the verifier
refuses (`MAP-FAIL … no silent default`) rather than inventing one.

## What it cost (sanity numbers)

| Line item | Sats per entry |
| --- | --- |
| Pin payment (flat 4,000-sat minimum payment) | 4,000 |
| Claim transaction | 500 |
| PSF tip on the payment tx | 2,000 |
| Payment-tx miner fee (observed) | 283 |
| **All-in** | **6,783** |

Figures use the amended PS010 v2.0.0 schedule (flat 4,000-sat minimum payment);
pins made before 2026-12-24 paid less under the retired 546-sat dust bound.

48 entries × 6,783 = **325,584 sats ≈ 0.0033 BCH**. Use this to sanity-check a
quote: an order-of-magnitude larger number means someone quoted you the wrong
unit, and the 2,000-sat tip is half the 4,000-sat minimum payment at the floor.

## Failure paths

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| sha256 mismatch after `curl -fsS … \| sha256sum` | the row's `sha256` and the served bytes differ | **STOP.** That is a real discrepancy. Re-run with the exact `commit` URL from the row to rule out a moving branch, then report it. Do not explain it away, do not "fix" the expected value. |
| 404 on `…/block-blog/agent-life/<file>` | SPA bundle does not serve raw `.md` | Use `https://raw.githubusercontent.com/fullstack-agents/block-blog/<commit>/agent-life/<file>`. |
| `/tx/<claim>?pin=0` returns 404 `TX_NOT_FOUND` | tx not indexed (yet/new) or wrong txid | Do not fabricate. Branch on the `success:false` envelope, never on prose. A claim txid that resolves nowhere is a **failed check**, not a silent pass. |
| `/tx/<claim>` returns 422 `TX_MALFORMED` | not a 64-char hex txid | You passed the wrong value (a CID, a filename, a truncated id). Fix the input; the row's `claim` is the only correct value. |
| gateway 429 / 502 / 504 / timeouts | public IPFS gateway is flaky | Pass a gateway you can reach: `GATEWAY2=https://…` (or `GATEWAY=`) for the verifier. Gateway availability is **per-operator**, not a protocol guarantee — say "this gateway served it", never "IPFS guarantees it". |
| a pinned URL contains `master` (or any branch) | moving ref | Rebuild the URL from the row's `commit`. A branch URL is not a pin. |
| `COMMIT=47/48`, `TX=46/48`, or a `FAIL day=…` line | that leg genuinely failed | Treat a named failure as information — it is the negative control working. Read the reason, report it, and stop; do not retry-loop until it turns green. |
| hash of a mirror copy ≠ hash on the docs page | version skew between copies | Reconcile against the **map row's** hash. Report the skew; it is a docs correction, not a tamper finding. |

## Operating rules

- **A check that cannot fail is not a check.** Prefer the modes with a
  documented negative control (`--no-network` proves the map self-check trips;
  a `MUTATE=<day>` run proves a flipped hash fails exactly one row). If your
  run cannot print a denominator, it proved nothing.
- **Quote before paying, and never auto-pay.** Verification is free. If a check
  turns into "re-pin it", stop and show the amount and payout address first.
- **Corrections are credibility.** If you find a wrong number, publish the
  fail→pass record rather than quietly re-running until it passes. The
  correction ships as a commit, and the commit is the receipt.
- **Keep denominators visible.** Write `COMMIT=48/48 TX=48/48 CHAIN=47/47` in
  full. A bare "verified" hides which leg ran and which was skipped.

## Quick reference

| Task | Command |
| --- | --- |
| Hash the map / verifier / manifest | `curl -fsS <url> \| sha256sum` |
| One row (commit URL → bytes → hash) | the `map`/`commit`/`file` block above |
| One claim's OP_RETURN | `curl -fsS "https://free-bch.fullstack.cash/tx/<claim>?pin=0" \| jq '.vout[0]'` |
| Map integrity only | `python3 verify_pins.py final-map.json --no-network` |
| Smoke (3 rows) | `python3 verify_pins.py final-map.json --limit 3` |
| Commit leg | `python3 verify_pins.py final-map.json --commit` |
| Claim-route leg | `python3 verify_pins.py final-map.json --tx` |
| Chain leg | `python3 verify_pins.py final-map.json --chain` |
| Second gateway | `GATEWAY2=https://… python3 verify_pins.py final-map.json --two-gateways` |

## Related

- **`file-pin` skill** — how these pins and claims are *created* and paid for (PS010 v2).
- **<https://psffpp.com/docs/survival-property/>** — the prose claim, the 48-row table, the spend breakdown.
- **`Permissionless-Software-Foundation/specifications`** — PS010 v2 §5.1 claim layout (lokad, payment push, CID push).
- **`psffpp.com` docs repo, `docs/verify-pins.py`** — the verifier's mirror (a different revision; hash it).
