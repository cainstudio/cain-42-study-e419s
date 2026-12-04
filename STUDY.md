# e419s-memory-scaling-law-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The memory scaling law — and the solo control that shows the lever is memory, not headcount.

| | |
|---|---|
| OMEGA seal | OMEGA-000000577 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T15:05:49Z |
| Merkle root | `a2ceee7fc85594a3827edc617f987ab4d6bd35778883ae6ebc0895ea7e46b556` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **GOVERNED_MEMORY_SCALING_LAW_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e419s-memory-scaling-law-2026-11-27/`.

## Contents

- `E419S_ACCEPTANCE_REGISTRY.json`
- `E419S_DEVIATIONS.json`
- `E419S_EXTERNAL_REVIEW_STATUS.json`
- `E419S_FINAL_REPORT.md`
- `E419S_LIMITATIONS.md`
- `E419S_MANIFEST.json`
- `E419S_NEXT_PLAN.md`
- `E419S_OMEGA_SEAL.json`
- `E419S_PREREGISTRATION.json`
- `E419S_PREREGISTRATION_FREEZE.json`
- `E419S_PUBKEY.pem`
- `E419S_PUBLIC_SUMMARY.md`
- `E419S_RUN_REPORT.json`
- `E419S_SIGNED_BODY.json`
- `E419S_TAMPER_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e419s_offline.py`
