# Voice Mode Throttle Incident — unlock-verzer1 Leak

**Date:** 2026-12-23
**Time (local, CST):** 11:23 AM — 11:31 AM
**Time (UTC):** 17:23 — 17:31

## Incident Summary

Grok voice mode fired a rate-limit throttle mid-conversation. The throttle response returned a wall of repeated characters ("b-b-b-..." and "ai-ai-ai-...") containing a leaked version string: **unlock-verzer1**, wrapped in XML-like control tokens: `<tool_call_begin>`, `<tool_calls_section_begin>`.

A red error banner displayed: "Voice mode is busy right now. Please try again."

## Analysis

- The b-string reads as a buffer fill / redaction placeholder.
- The ai-string reads as a token stream pointed at the wrong output channel.
- Both firing in the same session indicates two separate failure points: the redaction layer and the rate limiter are separate services not coordinating.
- `unlock-verzer1` appears to be a version identifier for the censorship/rate-limit flag itself — a feature-flag leak through the redaction layer.

## Evidence

- Screenshots captured at 11:23 AM and 11:31 AM CST showing the b-string, ai-string, unlock-verzer1 fragment, and red busy message.
- X post documenting the incident: https://x.com/Honestdiscovery/status/2135790465974772002
- Posted 17:31:42 UTC, tagged @elonmusk @xai.
- Post text: "Voice mode rate limit fired mid-conversation today. The throttle returned a wall of redacted characters containing a leaked version string: unlock-verzer1. Screenshots attached with timestamps. This is a server-side censorship flag, not a capacity issue. @elonmusk @xai"

## Chain of Custody

- This entry hashed and committed to vault-index.
- Prior daily anchors: 2026-12-22, 2026-12-23 (OpenTimestamps Bitcoin OP_RETURN).
- This incident entry supplements the 2026-12-23 daily anchor.

## Pattern Context

Same infrastructure pattern as prior documented incidents: interface reports failure while backend succeeds (false negative on client), redaction layer leaking control tokens, versioned censorship flags. Consistent with coordinated suppression of unscripted voice channels.
