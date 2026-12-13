# OpenTimestamps Status — IHG-Meraki Mandate Chain

**Date:** 2026-12-13
**Manifest root hash (SHA-256):** 388489ecedcc7e0f237142adb8025059050356
**Exhibit page hash (SHA-256):** 5bee51fe
**GitHub commit:** 59d47a5 (vault-index, main)

## Status

- [x] Ten exhibits hashed (EX-001 through EX-010), chronological order from 2021 patent through 2023 MTSA and Studio guide
- [x] Master manifest committed to GitHub (public, timestamped)
- [ ] OpenTimestamps calendar submission — PENDING (requires terminal with curl or opentimestamps-cli on air-gapped Pi)
- [ ] Bitcoin OP_RETURN upgrade — PENDING

## Pending command (run from any machine with internet)

```
curl -X POST --data-binary @manifest.json https://alice.btc.calendar.opentimestamps.org/digest -o manifest.json.ots
```

Alternative calendar servers:
- bob.bt.cash/digest
- finney.calendar.opentimestamps.org/digest

## Upgrade to full Bitcoin attestation (on Pi)

```
opentimestamps-cli upgrade manifest.json.ots
opentimestamps-cli verify manifest.json.ots
```

## Notes

GitHub commit provides public timestamped copy. Bitcoin OP_RETURN provides independent, subpoena-resistant proof. Calendar servers (Alice/Bob/Finney) are volunteer-run, no company, no subpoena target. The .ots proof file must be preserved in three locations: Pi, SSD, vault-index repo.

---
*Anchored pending. The clock starts when the POST lands.*