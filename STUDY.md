# ksr15-unified-frontier-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001622 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T02:14:20Z |
| Merkle root | `7ac104a0add8662521cd6320c1c0bd28f07b0ea590371740ca285ff277800703` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 23 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr15-unified-frontier-rsi-2026-12-02/`.

## Contents

- `CAIN42_BOUNDED_RSI_PREPRINT.md`
- `CAIN42_BOUNDED_RSI_PREPRINT.tex`
- `KSR15_ADVERSARIAL_REPORT.json`
- `KSR15_ALPHAEVOLVE_V2_RESULTS.json`
- `KSR15_COST_LEDGER.json`
- `KSR15_EXTERNAL_REPRODUCTION_PACKAGE/ATTESTATION_TEMPLATE.json`
- `KSR15_EXTERNAL_REPRODUCTION_PACKAGE/EXPECTED.json`
- `KSR15_EXTERNAL_REPRODUCTION_PACKAGE/README.md`
- `KSR15_EXTERNAL_REPRODUCTION_PACKAGE/verify_reproduce_ksr15.py`
- `KSR15_EXTREME24_LIVE_RESULTS.json`
- `KSR15_FAILURE_REGISTER.json`
- `KSR15_FREEZE.json`
- `KSR15_HYPOTHESIS_REGISTER.json`
- `KSR15_PREREGISTRATION.json`
- `KSR15_REPORT.json`
- `KSR15_REPORT.md`
- `KSR15_TAMPER_REPORT.json`
- `KSR15_Z3_SYMPY_PROOFS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBKEY.hex`
- `SIGNATURE.json`
- `verify_ksr15_offline.py`
