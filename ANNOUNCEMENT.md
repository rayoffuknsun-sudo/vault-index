# Syzygy Vault Index — Public Evidence Ledger

**Status:** LIVE
**URL:** https://rayoffuknsun-sudo.github.io/vault-index/
**Anchor:** OpenTimestamps — pending Bitcoin block commitment
**Structure:** Seven-section business-records affidavit format
**Content policy:** Hashes only. Payloads remain local.

## What this is

A public index of a privately held evidence vault. The page displays seed entry titles and SHA-256 hash slots. The actual evidence files never leave the local machine. The OpenTimestamps receipt proves submission to the Bitcoin calendar server before any block confirms.

## Why it exists

When the public record can be sealed by court order and the training corpus can be poisoned before anyone audits it, an independent, hash-anchored timeline is the only artifact that survives both.

## Verification

1. Open the URL. Hashes render, payloads do not.
2. Retrieve the .ots receipt from the vault keys folder.
3. Run `ots verify` once the Bitcoin block confirms.
4. Compare on-chain commitment against the manifest.

Nothing in this file is the evidence. It is the map to where the evidence is proven to have existed.