# JSON Validation Errors That Point At The Exact Fix

![logo](logo.png)

'data[3].tvl is not of type number' is a riddle, not an error. This skill validates JSON against a schema and reports every violation at its exact path in plain English — plus infers schemas from real payloads and proves them by round-trip.

This repository is a **showcase**: it shows real output from real runs. The full skill (script + instructions) is available on Agensi.

## Real proof (real subjects, measured)

Your validator says "data[3].tvl is not of type number" and stops. This one tells you what to fix, everywhere it is broken, in one run:

```
$ node scripts/schema.mjs validate examples/variants/multi-error.json examples/board.schema.json
INVALID — 3 errors, 0 warnings
  data: multi-error.json   schema: board.schema.json
  $.rows[0].rank: expected integer, got string "1"
  $.rows[6].name: missing required property "name"
  $.rows[7].launch_likelihood: expected one of [40, 45, 50, 55, 60, 65, 70], got integer 99
[exit 1]
```

No schema yet? Infer one from the payload itself — with the reasoning printed, not hidden:

```
$ node scripts/schema.mjs roundtrip board.json
infer: 1 sample -> 24 schema nodes, 20 properties (20 required)
  enum $.rows[].token_status: 1 distinct value across 182 samples -> ["pre-token"]
  enum $.rows[].launch_likelihood: 7 distinct values across 182 samples -> [40,45,50,55,60,65,70]
  no enum $.rows[].category: >10 distinct values across 182 samples (threshold: <= 10 distinct and >= 20 samples)
  format $.rows[].listed_at: "date" (all 177 strings match)
PASS board.json — 0 errors, 0 warnings (formats strict)
ROUNDTRIP PASS — inferred schema accepts the data it was inferred from
```

## Get the full skill

**→ [Mas Boy's creator profile on Agensi](https://www.agensi.io/r/MASBOY?to=/creators/masboyalexandria)** — $9.99; the direct listing link replaces this line the moment it goes live.

## Pair it with

API Doc Generator documents the endpoints that produce your JSON; JSON Schema Validator Pro validates the payloads they return; Seed Data Generator creates realistic test data to validate against. Document the API, generate the data, prove the contract — each skill does the part the others don't, and the three chain into one API-confidence pass.

---

Disclosure: links to Agensi on this page are affiliate links — if you sign up through them, Mas Boy may earn a commission at no extra cost to you.
