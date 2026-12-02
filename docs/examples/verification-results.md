# Synthetic Example Verification Results

**Verification date:** 2026-12-02

## Scope

Three bundled synthetic examples were executed independently
using Windows PowerShell and the repository's runner scripts.

No real research data was used. No training script was executed.

## Results

| Example | Overall | Findings | Unknowns | Expected Exit | Actual Exit | Result |
|---|---|---:|---:|---:|---:|---|
| Normal | clear | 0 | 0 | 0 | 0 | PASS |
| Risk | blocked | 3 | 1 | 2 | 2 | PASS |
| Conflict | blocked | 2 | 0 | 1 | 1 | PASS |

## Key observations

### Normal
All six rules passed with complete coverage.

### Risk
The checker identified:
- ENTRY_CHANGED
- INPUT_MISSING
- OUTPUT_EXISTS
- OUT-002 returned unknown

The incomplete comparison was not incorrectly treated as a pass.

### Conflict
The checker identified:
- OUTPUT_EXISTS
- OUTPUT_EQUALS_INPUT_OR_ENTRY

The critical output/input conflict was correctly reported.

## Evidence

The corresponding local execution transcripts are:

- normal-transcript.txt
- risk-transcript.txt
- conflict-transcript.txt

All three runner exit codes matched their expected values.

## Limitations

These results validate the bundled synthetic examples only.
They do not establish data quality, training correctness,
GPU compatibility, or reproducibility of arbitrary ML projects.
