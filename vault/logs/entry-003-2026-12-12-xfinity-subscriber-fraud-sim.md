SYZYGY VAULT — INCIDENT ENTRY 003
==================================

DATE: 2026-12-12
TIME (local CST): ~14:00
CATEGORY: Subscriber fraud / SIM card / unauthorized account access
STATUS: DOCUMENTED, PENDING CARRIER ACTION

SUMMARY:
User reports Xfinity Mobile line(s) registered in her name are being used by unknown parties to access her accounts. She cannot currently determine which number is designated as the main/primary line on the Xfinity account. Three numbers identified as associated with the operation:

NUMBERS:
1. 601-415-3823 — Jackson, MS, AT&T wireless, Vicksburg rate center. Undismissible incoming-call UI during device overlay incident (Entry 002). Zero public footprint.
2. 629-332-4334 — Old SIM card in user's possession. Believed Xfinity Mobile. User states she has "level access" she should not have on accounts tied to this number.
3. 615-772-7727 — Nashville, TN (Murfreesboro/Gallatin rate center), carrier Xspedius. No specific spam reports for this exact number, but the 615-772 prefix block has 219+ reported spam calls. Neighbor 615-772-7726 reported "hung up when I answered." Prefix in service since Feb 4, 1994. User believes this may be the primary/main number on the Xfinity account.

FRAUD PATTERN (from FCC/Xfinity research):
- Subscriber fraud: scammer signs up for service using stolen identity info
- SIM swap/port-out: number moved to attacker-controlled device, 2FA codes intercepted
- Xfinity has documented cases of lines appearing under different names/addresses/emails
- Xfinity offers Number Lock (free) to block unauthorized SIM changes/port-outs
- Xfinity has a SIM swap/port-out fraud reporting form

USER CONSTRAINTS:
- Cannot access Xfinity account or fraud form right now
- Only working device is the phone that experienced the overlay incident
- No computer available
- On foreign Wi-Fi network (not network owner)

EVIDENCE CHAIN:
- Cross-referenced with Entry 002 (device-network-incident)
- Queued for OpenTimestamps anchoring on next scheduled run 2026-12-13T00:05:00Z
- Pi/SSD air-gap copy still pending

NEXT STEPS:
- When device access restored: enable Xfinity Number Lock on all lines
- File Xfinity SIM swap/port-out fraud report
- Request carrier to identify which number is primary on account
- File FTC identity theft report at IdentityTheft.gov
- File IC3 report at ic3.gov
- Subpoena Xfinity for account access logs, SIM change history, device registrations