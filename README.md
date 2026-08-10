# Voidify Ceremony Record

[English](README.md) | [中文](docs/README.zh-CN.md) | [Русский](docs/README.ru.md) | [日本語](docs/README.ja.md)

This is the shared public record for Voidify's two independent Phase 2
ceremonies. **Classic** uses the `withdraw` circuit; **Nova** uses the
`transaction2` circuit. Both use Groth16 on BN254, but their proving keys,
verification keys, witness generators, circuits, and proof inputs are not
interchangeable.

```text
classic/  Classic withdraw ceremony artifacts and contribution chain
nova/     Nova transaction2 ceremony artifacts and contribution chain
README.md This shared record
docs/     Localized versions of this shared record
```

No private contribution material is stored in this repository.

## Classic

The Classic record is contained entirely in [`classic/`](classic/). It has 82
participant contribution keys followed by the final beacon key for the
`withdraw` circuit.

| Artifact | Path | SHA-256 |
| --- | --- | --- |
| Final proving key | [`classic/withdraw.zkey`](classic/withdraw.zkey) | `d36070a93a75e6d057504a8e5a7d2bebc47bfe55b2329272a09c37f6a9222b68` |
| Witness generator | [`classic/withdraw.wasm`](classic/withdraw.wasm) | `4e03b14c32524b9d707c883d17a92f84ff9a95d599fdc7249bd2ca90525541f2` |
| Verification key | [`classic/verification_key.json`](classic/verification_key.json) | `92fedf9991a3ba017c4b2ab87c68e25942f28d47030d356b48fbb95f699e1ab2` |
| Ordered contribution record | [`classic/contributions.csv`](classic/contributions.csv) | Included in [`classic/SHA256SUMS`](classic/SHA256SUMS) |
| Contribution chain | [`classic/contributions/`](classic/contributions/) | Included in [`classic/SHA256SUMS`](classic/SHA256SUMS) |

The public verification key was exported from `classic/withdraw.zkey`. It
reports Groth16 / BN254 with eight public inputs.

### Verify Classic

Run from the repository root. The matching `withdraw.r1cs` and
`powersOfTau28_hez_final_20.ptau` are required separately.

```bash
(cd classic && shasum -a 256 -c SHA256SUMS)

R1CS=/path/to/withdraw.r1cs
PTAU=/path/to/powersOfTau28_hez_final_20.ptau

cd classic
awk -F, 'NR > 1 { gsub(/^[[:space:]]+|[[:space:]]+$/, "", $8); print $8 }' contributions.csv |
while IFS= read -r key; do
  npx --yes snarkjs@0.7.6 zkey verify "$R1CS" "$PTAU" "$key"
done
```

### Classic Final Beacon

The final key is entry `83` in `classic/contributions.csv` and records:

```text
contribution #83 Final Beacon — BTC block 949722
Beacon generator: 000000000000000000001031ce1a20b3f30a2acdce33e206f9c7d035f1fd870d
Beacon iterations Exp: 10
```

Display the final transcript with:

```bash
npx --yes snarkjs@0.7.6 zkey verify "$R1CS" "$PTAU" withdraw.zkey --verbose
```

## Nova

The Nova record is contained entirely in [`nova/`](nova/). It contains the
`transaction2` source and R1CS, the Phase 2 genesis key, 86 participant
checkpoints, and the final beacon key.

| Artifact | Path | SHA-256 |
| --- | --- | --- |
| Phase 2 genesis key | [`nova/genesis.zkey`](nova/genesis.zkey) | `1b4e91d504ceda91d21c396dba6e6340e15e8842422ca8a9bad46fdb800bb635` |
| Participant checkpoints | [`nova/contributions/`](nova/contributions/) | Included in [`nova/SHA256SUMS`](nova/SHA256SUMS) |
| Final proving key | [`nova/final.zkey`](nova/final.zkey) | `57d4dd83a219cf7b8a864e2897b51c734dd7420dfa0c7b905dfc56167153788f` |
| Verification key | [`nova/verification_key.json`](nova/verification_key.json) | `5a5608c0861a89ac368e51ad544a114004cae10d8c5f4d096076ab9d1f535b11` |
| Circuit constraints | [`nova/transaction2.r1cs`](nova/transaction2.r1cs) | `f989d8584704226a147e9f870dc6b959523d42e1a6b78bb307eeb42c12310de2` |
| Witness generator | [`nova/nova-transaction.wasm`](nova/nova-transaction.wasm) | `8315c2285a321b43144cc1d990bc086a2dd7a6fecf179c6b692b81c8f6a9537f` |
| Circuit source | [`nova/transaction2.circom`](nova/transaction2.circom), [`nova/transaction.circom`](nova/transaction.circom), [`nova/keypair.circom`](nova/keypair.circom), [`nova/merkleProof.circom`](nova/merkleProof.circom) | Included in [`nova/SHA256SUMS`](nova/SHA256SUMS) |
| Ordered contribution record | [`nova/contributions.csv`](nova/contributions.csv) | Included in [`nova/SHA256SUMS`](nova/SHA256SUMS) |

`nova/final.zkey` is byte-identical to the product frontend artifact named
`nova-transaction.zkey`. The public verification key reports Groth16 / BN254
with five public inputs: `root`, `publicAmount`, `extDataHash`,
`inputNullifier`, and `outputCommitment`.

### Verify Nova

Run from the repository root. Obtain the matching Phase 1 transcript
`powersOfTau28_hez_final_20.ptau`, whose expected SHA-256 is
`159d3f938d941e06767d99f30b9fe59a245400a4aae138cf8e411732d7a2f6cd`.
The coordinator source references the
[Hermez transcript download](https://storage.googleapis.com/zkevm/ptau/powersOfTau28_hez_final_20.ptau).

```bash
cd nova
shasum -a 256 -c SHA256SUMS

PTAU=/path/to/powersOfTau28_hez_final_20.ptau
printf '%s  %s\n' '159d3f938d941e06767d99f30b9fe59a245400a4aae138cf8e411732d7a2f6cd' "$PTAU" |
  shasum -a 256 -c -

npx --yes snarkjs@0.7.6 zkey verify transaction2.r1cs "$PTAU" genesis.zkey
awk -F, 'NR > 1 && $1 >= 1 { print $3 }' contributions.csv |
while IFS= read -r key; do
  npx --yes snarkjs@0.7.6 zkey verify transaction2.r1cs "$PTAU" "$key"
done

npx --yes snarkjs@0.7.6 zkey export verificationkey final.zkey verification_key.rebuilt.json
cmp verification_key.json verification_key.rebuilt.json
```

### Nova Final Beacon

The final zkey transcript records:

```text
contribution #87 Final Beacon - BTC block 957683
Beacon generator: 000000000000000000001d7e96a4824da79cecfcebed7277d157fa9a99343941
Beacon iterations Exp: 10
```

## Do Not Mix Tracks

Use only the keys, verification key, R1CS, witness generator, and proof inputs
within the same directory. A Classic proof cannot be verified with Nova
artifacts, and a Nova proof cannot be verified with Classic artifacts.
