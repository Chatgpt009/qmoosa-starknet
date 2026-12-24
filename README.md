# Starknet — QMoosa PQC Project Collection (`qmoosa-starknet`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **Starknet** (`starknet`)
- **Ecosystem / VM:** ZK-Rollup · `Cairo VM`
- **Primary Wallets:** Argent / Braavos
- **PQC Migration Note:** STARK proofs are hash-based & post-quantum friendly
- **Total Unique Projects in this Repo:** **2,500** (creature: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-starknet/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **Starknet**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified until run with Rattle toolchain on Linux x86-64)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 7 | `LEV` | Leviathan Prime | `creature` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 47 | `DRA` | Dragon Prime | `creature` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 87 | `TEN` | Tengu Prime | `creature` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 127 | `MUN` | Muninn Prime | `creature` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 167 | `OURO` | Ouroboros Alpha | `creature` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 207 | `JORM` | Jormungandr Alpha | `creature` | `B3/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 247 | `CHIM` | Chimera Alpha | `creature` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 287 | `CSUC` | Unicorn Alpha | `creature` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 327 | `JWJA` | Kraken Beta | `creature` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 367 | `QZXY` | Makara Beta | `creature` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 407 | `YDMW` | Ziz Beta | `creature` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 447 | `FHBU` | Garuda Gamma | `creature` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 487 | `MKQS` | Thunderbird Gamma | `creature` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 527 | `TOFQ` | Anzu Gamma | `creature` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 567 | `ARUO` | Quetzalcoatl Gamma | `creature` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
