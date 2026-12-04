# e185-audit-of-e184-2026-11-24

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000135 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-24T16:23:07Z |
| Merkle root | `9c4d946362746b7210851cb813a68f36495e004ad2ab3f9d522fb7ca8c0c821e` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 6 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e185-audit-of-e184-2026-11-24/`.

## Contents

- `E185_AUDIT.json`
- `E185_REPORT.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `SIGNATURE.json`
- `verify_e185_offline.py`
