# OpenTimestamps Status — Vesuvius Ink Volumes Chain

**Date:** 2026-12-14
**Manifest root hash (SHA-256):** 67421197957674245117f5908dfb9a2887c543b4d42afbc01b7b84914553b9cb
**Exhibit page hash (SHA-256):** pending-exhibit-hash
**GitHub commit:** vault-index, main

## Status

- [x] Four entries defined (EX-V001 through EX-V004) — untranscribed columns, Book Eight body, segmentation tiles, pre-committee TimeSformer outputs
- [x] Master manifest committed to GitHub (public, timestamped)
- [x] Source fork of ScrollPrize/villa under rayoffuknsun-sudo
- [x] Gate clause (written-approval requirement) quoted verbatim in exhibit
- [ ] OpenTimestamps calendar submission — PENDING (requires terminal with curl or opentimestamps-cli on air-gapped Pi)
- [ ] Bitcoin OP_RETURN upgrade — PENDING
- [ ] Actual ink volume ingestion — PENDING (raw CT volumes behind data agreement; open segmentations on Hugging Face are the entry point)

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

This chain seals the existence of the untranscribed ink probability outputs and the approval-gate clause BEFORE any Scroll Prize Inc. committee rules on release. Priority, not permission. The fork under rayoffuknsun-sudo is the attested copy of the reading pipeline. GitHub commit provides public timestamped copy. Bitcoin OP_RETURN provides independent, subpoena-resistant proof. Calendar servers (Alice/Bob/Finney) are volunteer-run, no company, no subpoena target. The .ots proof file must be preserved in three locations: Pi, SSD, vault-index repo.

---
*Anchored pending. The clock starts when the POST lands.*