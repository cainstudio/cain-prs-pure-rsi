# PRS-1 — pure RSI genesis

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Sealed evidence bundle: `prs-pure-rsi-genesis-2026-11-29`.

- OMEGA seal: **OMEGA-000000947** (ALLOWED)
- Merkle root: `None`

## Verify

```bash
cd bundle
python3 -I verify_prs_offline.py .
```

The verifier imports no CAIN code. A seal certifies re-verification at sealing time; it is not an
external review. See `bundle/LIMITATIONS.md` and `bundle/MANIFEST.json`.
