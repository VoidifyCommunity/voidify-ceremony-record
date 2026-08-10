# Voidify Ceremony Record

[English](../README.md) | [中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

これは Voidify の二つの独立した Phase 2 ceremony の共有公開記録です。
**Classic** は `withdraw` 回路、**Nova** は `transaction2` 回路を使用します。
どちらも BN254 上の Groth16 を使いますが、証明鍵、検証鍵、witness 生成
ファイル、回路、証明入力は相互に利用できません。

```text
classic/  Classic withdraw ceremony の成果物と貢献チェーン
nova/     Nova transaction2 ceremony の成果物と貢献チェーン
README.md この共有記録
docs/     この共有記録の各言語版
```

このリポジトリには、いかなる非公開の貢献資料も保存されていません。

## Classic

Classic の完全な記録は [`classic/`](../classic/) にあります。`withdraw` 回路用の
82 個の参加者貢献鍵と最終 beacon 鍵が含まれます。

| 成果物 | パス | SHA-256 |
| --- | --- | --- |
| 最終証明鍵 | [`classic/withdraw.zkey`](../classic/withdraw.zkey) | `d36070a93a75e6d057504a8e5a7d2bebc47bfe55b2329272a09c37f6a9222b68` |
| Witness 生成ファイル | [`classic/withdraw.wasm`](../classic/withdraw.wasm) | `4e03b14c32524b9d707c883d17a92f84ff9a95d599fdc7249bd2ca90525541f2` |
| 検証鍵 | [`classic/verification_key.json`](../classic/verification_key.json) | `92fedf9991a3ba017c4b2ab87c68e25942f28d47030d356b48fbb95f699e1ab2` |
| 順序付き貢献記録 | [`classic/contributions.csv`](../classic/contributions.csv) | [`classic/SHA256SUMS`](../classic/SHA256SUMS) に含まれます |
| 貢献チェーン | [`classic/contributions/`](../classic/contributions/) | [`classic/SHA256SUMS`](../classic/SHA256SUMS) に含まれます |

公開検証鍵は `classic/withdraw.zkey` からエクスポートされています。Groth16 /
BN254 を使用し、公開入力は 8 個です。

### Classic の検証

リポジトリのルートから実行してください。対応する `withdraw.r1cs` と
`powersOfTau28_hez_final_20.ptau` は別途必要です。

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

### Classic の最終 Beacon

最終鍵は `classic/contributions.csv` の項目 `83` であり、次を記録しています：

```text
contribution #83 Final Beacon — BTC block 949722
Beacon generator: 000000000000000000001031ce1a20b3f30a2acdce33e206f9c7d035f1fd870d
Beacon iterations Exp: 10
```

最終 transcript を表示するには、次を実行します：

```bash
npx --yes snarkjs@0.7.6 zkey verify "$R1CS" "$PTAU" withdraw.zkey --verbose
```

## Nova

Nova の完全な記録は [`nova/`](../nova/) にあります。`transaction2` のソースと
R1CS、Phase 2 genesis 鍵、86 個の参加者 checkpoint、最終 beacon 鍵を含みます。

| 成果物 | パス | SHA-256 |
| --- | --- | --- |
| Phase 2 genesis 鍵 | [`nova/genesis.zkey`](../nova/genesis.zkey) | `1b4e91d504ceda91d21c396dba6e6340e15e8842422ca8a9bad46fdb800bb635` |
| 参加者 checkpoint | [`nova/contributions/`](../nova/contributions/) | [`nova/SHA256SUMS`](../nova/SHA256SUMS) に含まれます |
| 最終証明鍵 | [`nova/final.zkey`](../nova/final.zkey) | `57d4dd83a219cf7b8a864e2897b51c734dd7420dfa0c7b905dfc56167153788f` |
| 検証鍵 | [`nova/verification_key.json`](../nova/verification_key.json) | `5a5608c0861a89ac368e51ad544a114004cae10d8c5f4d096076ab9d1f535b11` |
| 回路制約 | [`nova/transaction2.r1cs`](../nova/transaction2.r1cs) | `f989d8584704226a147e9f870dc6b959523d42e1a6b78bb307eeb42c12310de2` |
| Witness 生成ファイル | [`nova/nova-transaction.wasm`](../nova/nova-transaction.wasm) | `8315c2285a321b43144cc1d990bc086a2dd7a6fecf179c6b692b81c8f6a9537f` |
| 回路ソース | [`nova/transaction2.circom`](../nova/transaction2.circom), [`nova/transaction.circom`](../nova/transaction.circom), [`nova/keypair.circom`](../nova/keypair.circom), [`nova/merkleProof.circom`](../nova/merkleProof.circom) | [`nova/SHA256SUMS`](../nova/SHA256SUMS) に含まれます |
| 順序付き貢献記録 | [`nova/contributions.csv`](../nova/contributions.csv) | [`nova/SHA256SUMS`](../nova/SHA256SUMS) に含まれます |

`nova/final.zkey` は、プロダクトフロントエンドで `nova-transaction.zkey` と
名付けられた成果物とバイト単位で同一です。公開検証鍵は Groth16 / BN254 を使用し、
公開入力は `root`、`publicAmount`、`extDataHash`、`inputNullifier`、
`outputCommitment` の 5 個です。

### Nova の検証

リポジトリのルートから実行してください。対応する Phase 1 transcript
`powersOfTau28_hez_final_20.ptau` を別途取得します。期待される SHA-256 は
`159d3f938d941e06767d99f30b9fe59a245400a4aae138cf8e411732d7a2f6cd` です。
コーディネーターのソースは
[Hermez transcript のダウンロード](https://storage.googleapis.com/zkevm/ptau/powersOfTau28_hez_final_20.ptau)を参照しています。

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

### Nova の最終 Beacon

最終 zkey transcript には次が記録されています：

```text
contribution #87 Final Beacon - BTC block 957683
Beacon generator: 000000000000000000001d7e96a4824da79cecfcebed7277d157fa9a99343941
Beacon iterations Exp: 10
```

## 二つの体系を混用しないでください

鍵、検証鍵、R1CS、witness 生成ファイル、証明入力は同じディレクトリ内のものだけ
を使ってください。Classic の証明は Nova の成果物で検証できず、その逆も同様です。
