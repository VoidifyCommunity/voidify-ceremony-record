# Voidify Ceremony Record

[English](README.md) | [中文](docs/README.zh-CN.md) | [Русский](docs/README.ru.md) | [日本語](docs/README.ja.md)

This repository contains the Phase 2 ceremony proving keys for the Voidify
withdraw circuit.

## Contents

| Path | Description |
| --- | --- |
| `contributions/` | The 82 accepted participant contribution keys, in sequence. |
| `contributions.csv` | The ordered ceremony record, including each output path and contribution metadata. |
| `withdraw.zkey` | The final proving key after the beacon contribution, distributed in the Release asset `withdraw.zip`. |
| `withdraw.wasm` | The witness-generation WASM file used with the final proving key, distributed in the Release asset `withdraw.zip`. |

Download `withdraw.zip` from this repository's GitHub Releases page, then extract it in the repository root:

```bash
unzip /path/to/withdraw.zip
```

## Verification Path

The verification path in `contributions.csv` is:

```text
contributions/0001_4jm5kmV9.zkey
...
contributions/0082_5J7pfrra.zkey
withdraw.zkey
```

Run commands from the repository root. Obtain the matching `withdraw.r1cs`
artifact and `powersOfTau28_hez_final_20.ptau`, then run:

```bash
npm install --no-save snarkjs

R1CS=/path/to/withdraw.r1cs
PTAU=/path/to/powersOfTau28_hez_final_20.ptau

awk -F, 'NR > 1 { gsub(/^[[:space:]]+|[[:space:]]+$/, "", $8); print $8 }' contributions.csv |
while IFS= read -r key; do
  npx snarkjs zkey verify "$R1CS" "$PTAU" "$key"
done
```

This verifies each recorded key against the same circuit and Phase 1
transcript, including the final `withdraw.zkey`.

## Final Beacon

After the 82 participant contributions, a final beacon contribution was
applied using Bitcoin block `949722`. It is entry `83` in `contributions.csv`
and produces `withdraw.zkey`.

The beacon is embedded in `withdraw.zkey` itself. It can be displayed and
verified with:

```bash
npx snarkjs zkey verify r1cs "$R1CS" "$PTAU" withdraw.zkey --verbose
```

The final zkey records:

```text
contribution #83 Final Beacon — BTC block 949722
Beacon generator: 000000000000000000001031ce1a20b3f30a2acdce33e206f9c7d035f1fd870d
Beacon iterations Exp: 10
```

```text
d36070a93a75e6d057504a8e5a7d2bebc47bfe55b2329272a09c37f6a9222b68  withdraw.zkey
```
