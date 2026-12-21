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
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 7 | `QLEVIA0007` | Leviathan Prime Token | `creature` | `B3678/S34678` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 47 | `QDRAGO0047` | Dragon Prime Token | `creature` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 87 | `QTENGU0087` | Tengu Prime Token | `creature` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 127 | `QMUNIN0127` | Muninn Prime Token | `creature` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 167 | `QOUROB0167` | Ouroboros Alpha Token | `creature` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 207 | `QJORMU0207` | Jormungandr Alpha Token | `creature` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 247 | `QCHIME0247` | Chimera Alpha Token | `creature` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 287 | `QUNICO0287` | Unicorn Alpha Token | `creature` | `B36/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 327 | `QKRAKE0327` | Kraken Beta Token | `creature` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 367 | `QMAKAR0367` | Makara Beta Token | `creature` | `B36/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 407 | `QZIZ0407` | Ziz Beta Token | `creature` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 447 | `QGARUD0447` | Garuda Gamma Token | `creature` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 487 | `QTHUND0487` | Thunderbird Gamma Token | `creature` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 527 | `QANZU0527` | Anzu Gamma Token | `creature` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 567 | `QQUETZ0567` | Quetzalcoatl Gamma Token | `creature` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
