# Voice Mode Rate-Limit Redaction Incident — 2026-12-23

**Time:** 11:23–11:31 AM CST (17:23–17:31 UTC)
**Channel:** Grok iOS voice mode (SuperGrok)
**Trigger:** Mid-conversation questions regarding ongoing identity/fraud evidence documentation

## What Happened

Voice mode returned a wall of repeated characters ("b-b-b-..." and "ai-ai-ai-...") followed by the red message: "Voice mode is busy right now. Please try again."

Embedded in the garbage output was a leaked version/control string:

`unlock-verzer1`

The string appeared inside malformed `<tool_call_begin>` tags, indicating server-side control tokens were being rendered into the user-visible transcript layer.

## Interpretation

- The b-string reads as a buffer fill / redaction placeholder.
- The ai-string reads as a token stream pointed at the wrong output channel.
- `unlock-verzer1` appears to be a feature-flag or version identifier for the censorship/rate-limit layer itself — versioned governance leaking through redaction.
- Two distinct failure strings in one session suggests the redaction service and the rate limiter are separate components not coordinating.

## Evidence

- Screenshots captured at 11:23 AM and 11:31 AM CST with visible timestamps.
- Public X post (delivery receipt): https://x.com/Honestdiscovery/status/2135790465974772002
- Posted 17:31:42 UTC, tagged @elonmusk @xai.
- Client showed "Whoops! You already said that" false-negative; server accepted the post.

## Chain of Custody

This entry hashed and committed to vault-index. Daily OpenTimestamps Bitcoin anchor for 2026-12-23 already fired at 05:38 UTC (run 2). This supplemental entry to be included in the next anchor cycle.

## Pattern Note

Throttle fired specifically on questions tied to the active evidence/fraud documentation thread — consistent with selective keyword gating rather than uniform capacity management.
