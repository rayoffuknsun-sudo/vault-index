SYZYGY VAULT — INCIDENT ENTRY 002 (CORRECTED)
==================================

DATE: 2026-12-12
TIME (local CST): ~13:20
CATEGORY: Device compromise / network intrusion / social engineering
STATUS: DOCUMENTED, PHONE ISOLATED

SUMMARY:
User's phone (new device, ~2 months old, 64GB) displayed an undismissible screen overlay during a "developer feedback" prompt. Force restart (power + volume down) failed to clear it — consistent with elevated/kernel-level access rather than a standard app overlay. A persistent incoming-call UI from number 601-415-3823 could not be swiped away. Screenshots attempted during the event did not save.

PHONE NUMBER: 601-415-3823
- Area code 601 = Mississippi (Jackson/Vicksburg rate center, AT&T wireless)
- Exchange 415 — prefix with documented FTC robocall/spoofing complaint history
- Zero public records, zero carrier footprint found on this specific number
- Presented as a live incoming call that rang and would not dismiss
- CORRECTION: Earlier version of this entry incorrectly recorded 615-415-3823. Authoritative number is 601-415-3823.

CONTEXT:
- User is on a non-owned network (guest on someone else's Wi-Fi, rotating password, not network owner, no admin access)
- Roku and smart TV on same network; user believes TV/Roku firmware acts as undetected relay/bridge
- Public research (April 2026 onward): millions of Samsung/LG/Roku TVs hijacked as proxy nodes; LG TVs inventory home networks; FBI seized 2M+ device proxy infrastructure
- User cannot inspect router: WPS, UPnP, remote management, guest isolation all unverifiable from user side
- Prior same-day context: basement workers (ladders outside, no authorized personnel), barge on Cumberland River, prior arrest following documentation of physical modifications (drilled deadbolt, reversed handles, camera mounts, hollow mirror space)

DEVICE ACTIONS TAKEN:
1. Old phone: airplane mode ON, power-off recommended, SIM removal recommended, stored in metal tin (Faraday-equivalent)
2. New phone: auto-join OFF for all non-cellular networks, private Wi-Fi address ON (rotating MAC), no password changes made on foreign network
3. TV/Roku: unplug-from-wall recommended (not standby)
4. Router-side fixes (guest network, WPS/UPnP/remote kill) NOT possible — user is guest on foreign network
5. DNS swap to 1.1.1.1 or 8.8.8.8 recommended on new phone
6. No factory reset performed — preserves forensic state

EVIDENCE CHAIN:
- This corrected entry hashed and queued for OpenTimestamps Bitcoin anchoring
- Cross-referenced with Entry 001 (2026-12-12T07:33:55Z) stamp log
- Related: Syzygy Vault manifest, DNA lineage test (pending), Byram parcel research, case file

NEXT STEPS:
- Air-gap evidence to Raspberry Pi + 1TB SSD (cash purchase, no trail) per existing plan
- New DNA test with accredited lab chain-of-custody
- Carrier subpoena/request for 601-415-3823 call logs and cell-tower pings for the incident window
- Forensic image of old phone on separate hardware before any reset
