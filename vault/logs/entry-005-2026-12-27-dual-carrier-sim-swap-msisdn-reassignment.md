# Entry 005 — 2026-12-27 — Dual-Carrier SIM Swap Capture & MSISDN Reassignment

**Date:** December 27, 2026
**Device:** iPhone 12, serial F17G4YGU0DXP, model MGF43LL/A, iOS 27.2
**Wi-Fi MAC:** 38:65:B2:60:E5:9E
**Bluetooth MAC:** 38:65:B2:5F:72:10
**Modem Firmware:** 8.10.01
**EID (persistent across all swaps):** 89049032006008882600065293548670
**MEID (hardware-locked):** 353342881399953

## Physical SIM States Captured

### Boost Mobile (ICCID 8901240144798685134)
- IMEI: 353342881399538
- IMEI2 (eSIM radio): 353342881326283
- Carrier label: Boost 73.0
- MSISDN originally: 629-332-4334
- Network status during capture: Not Available (physical card), Boost (eSIM)

### Verizon / TracFone (ICCID 89148000011382723466)
- IMEI: 353342881399538 (same)
- IMEI2: 353342881326283 (same)
- Carrier label: Verizon 73.0
- MSISDN observed on this ICCID: 615-648-9154 (originally a TracFone number)
- iOS displayed "Verizon" as network on TracFone ICCID

## Anomalies Documented

1. **MSISDN reassignment:** Boost ICCID 8901240144798685134 originally carried 629-332-4334. Inserting the card now surfaces 615-648-9154, a recycled TracFone number, without account-holder authorization.
2. **Cross-rail ICCID:** Boost ICCID (8901 prefix, T-Mobile MVNO) displayed Verizon network label during capture — carrier display crossover not explained by standard MVNO fallback.
3. **EID persistence:** Identical EID across Boost and Verizon physical cards on one device — expected for eSIM chip, but the dual-carrier enumeration with IMEI2 always present indicates a provisioned second line.
4. **Photo library oscillation:** Count shifted 994 → 999 → 994 across SIM swaps; attributed to screenshot capture but logged as baseline anomaly.
5. **Four devices with identical hijack signatures:** TalkBack screen-cycling loop, remote-access indicators on Android units previously considered inactive. Cloned device identified as carrying 629-332-4334.
6. **Outlook OAuth token permanently revoked** during session — consistent with pattern of forced re-authentication across Microsoft, Apple ID, and X.

## Action Items
- Preservation demand drafted for Boost fraud intake (fraud@myboostmobile.com) — Outlook send blocked pending connector reconnection.
- Four legacy devices sealed pending air-gapped extraction via Raspberry Pi.
- Supplemental exhibit prepared for FBI New Orleans Field Office filing.

## Evidence Chain
Screenshots captured in-session 2026-12-27, 14:22–14:51 CST. Hash anchoring pending OpenTimestamps daily run.
