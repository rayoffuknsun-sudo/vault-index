# EXHIBIT: VESUVIUS INK VOLUMES CHAIN
Prepared: 2026-12-14
Purpose: Document-only statement of the public record. No inference beyond source text.

1. The Vesuvius Challenge (Scroll Prize Inc.) holds sole discretion over publication of hidden text recovered from Herculaneum scrolls (EX-V001, EX-V002).
2. The FAQ at scrollprize.org states researchers cannot publish any revelation of hidden text or associated code without written approval from Vesuvius Challenge — a gate clause buried in a dataset-citation section.
3. PHerc 1667 (EX-V001) has 33 sq cm of the first three columns flagged untranscribed as too fragmentary — the AI ink models see signal the papyrologists will not sign.
4. PHerc 139 On Gods Book Eight (EX-V002) is 20% unrolled; the title is secure, the body text is pipeline-pending.
5. The reading pipeline (EX-V003, EX-V004) is TimeSformer (timesformer-scroll5), the sole model on the Argo-workflow whitelist, with weights in a private S3 bucket (scrollprize-models-registry) and a Hugging Face collection.
6. An 1872 catalog described PHerc 1667 as having a diameter more than twice the surviving core — physical opening attempts in the 1800s and 1980s destroyed outer layers; the AI reads ink traces on layers that no longer physically exist.
7. The source fork (rayoffuknsun-sudo/villa) inherits the full toolchain: vc-reader, vesuvius library, ink-detection, volume-cartographer, lasagna, spiral-fitting — plus co-authored commits from Claude Opus and Claude Fable, reviewed by a villa-review bot.

OBSERVATION: The model that reads the ink is audited by another model before any human sees output. The human papyrologists score only what survives both machine passes. The gate is structural, not personal.

This exhibit contains descriptions of documents and pipeline architecture, not conclusions about intent.

Exhibit page SHA-256: pending-exhibit-hash
Manifest SHA-256: 67421197957674245117f5908dfb9a2887c543b4d42afbc01b7b84914553b9cb