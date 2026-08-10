# Voidify Ceremony Record

[English](../README.md) | [中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

这是 Voidify 两套独立 Phase 2 ceremony 的共享公开记录。**Classic** 使用
`withdraw` 电路，**Nova** 使用 `transaction2` 电路。两者都使用 BN254 上的
Groth16，但证明密钥、验证密钥、witness 生成文件、电路和证明输入均不能混用。

```text
classic/  Classic withdraw ceremony 文件和贡献链
nova/     Nova transaction2 ceremony 文件和贡献链
README.md 本共享记录
docs/     本共享记录的多语言版本
```

本仓库不保存任何私有贡献材料。

## Classic

Classic 的全部记录都位于 [`classic/`](../classic/)。它包含 `withdraw` 电路的
82 个参与者贡献密钥和最后的 beacon 密钥。

| 文件 | 路径 | SHA-256 |
| --- | --- | --- |
| 最终证明密钥 | [`classic/withdraw.zkey`](../classic/withdraw.zkey) | `d36070a93a75e6d057504a8e5a7d2bebc47bfe55b2329272a09c37f6a9222b68` |
| Witness 生成文件 | [`classic/withdraw.wasm`](../classic/withdraw.wasm) | `4e03b14c32524b9d707c883d17a92f84ff9a95d599fdc7249bd2ca90525541f2` |
| 验证密钥 | [`classic/verification_key.json`](../classic/verification_key.json) | `92fedf9991a3ba017c4b2ab87c68e25942f28d47030d356b48fbb95f699e1ab2` |
| 有序贡献记录 | [`classic/contributions.csv`](../classic/contributions.csv) | 已包含在 [`classic/SHA256SUMS`](../classic/SHA256SUMS) 中 |
| 贡献链 | [`classic/contributions/`](../classic/contributions/) | 已包含在 [`classic/SHA256SUMS`](../classic/SHA256SUMS) 中 |

公开验证密钥由 `classic/withdraw.zkey` 导出，使用 Groth16 / BN254，并有 8 个
公开输入。

### 验证 Classic

请从仓库根目录执行。需要另行取得匹配的 `withdraw.r1cs` 和
`powersOfTau28_hez_final_20.ptau`。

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

### Classic 最终 Beacon

最终密钥是 `classic/contributions.csv` 中的第 `83` 项，记录为：

```text
contribution #83 Final Beacon — BTC block 949722
Beacon generator: 000000000000000000001031ce1a20b3f30a2acdce33e206f9c7d035f1fd870d
Beacon iterations Exp: 10
```

显示最终 transcript：

```bash
npx --yes snarkjs@0.7.6 zkey verify "$R1CS" "$PTAU" withdraw.zkey --verbose
```

## Nova

Nova 的全部记录位于 [`nova/`](../nova/)。它包含 `transaction2` 的源码和
R1CS、Phase 2 genesis 密钥、86 个参与者 checkpoint，以及最终 beacon 密钥。

| 文件 | 路径 | SHA-256 |
| --- | --- | --- |
| Phase 2 genesis 密钥 | [`nova/genesis.zkey`](../nova/genesis.zkey) | `1b4e91d504ceda91d21c396dba6e6340e15e8842422ca8a9bad46fdb800bb635` |
| 参与者 checkpoint | [`nova/contributions/`](../nova/contributions/) | 已包含在 [`nova/SHA256SUMS`](../nova/SHA256SUMS) 中 |
| 最终证明密钥 | [`nova/final.zkey`](../nova/final.zkey) | `57d4dd83a219cf7b8a864e2897b51c734dd7420dfa0c7b905dfc56167153788f` |
| 验证密钥 | [`nova/verification_key.json`](../nova/verification_key.json) | `5a5608c0861a89ac368e51ad544a114004cae10d8c5f4d096076ab9d1f535b11` |
| 电路约束 | [`nova/transaction2.r1cs`](../nova/transaction2.r1cs) | `f989d8584704226a147e9f870dc6b959523d42e1a6b78bb307eeb42c12310de2` |
| Witness 生成文件 | [`nova/nova-transaction.wasm`](../nova/nova-transaction.wasm) | `8315c2285a321b43144cc1d990bc086a2dd7a6fecf179c6b692b81c8f6a9537f` |
| 电路源码 | [`nova/transaction2.circom`](../nova/transaction2.circom)、[`nova/transaction.circom`](../nova/transaction.circom)、[`nova/keypair.circom`](../nova/keypair.circom)、[`nova/merkleProof.circom`](../nova/merkleProof.circom) | 已包含在 [`nova/SHA256SUMS`](../nova/SHA256SUMS) 中 |
| 有序贡献记录 | [`nova/contributions.csv`](../nova/contributions.csv) | 已包含在 [`nova/SHA256SUMS`](../nova/SHA256SUMS) 中 |

`nova/final.zkey` 与产品前端名为 `nova-transaction.zkey` 的文件字节完全相同。
公开验证密钥使用 Groth16 / BN254，并有 5 个公开输入：`root`、`publicAmount`、
`extDataHash`、`inputNullifier` 和 `outputCommitment`。

### 验证 Nova

请从仓库根目录执行。需要另行取得匹配的 Phase 1 transcript
`powersOfTau28_hez_final_20.ptau`，其预期 SHA-256 为
`159d3f938d941e06767d99f30b9fe59a245400a4aae138cf8e411732d7a2f6cd`。
协调器源码引用了 [Hermez transcript 下载地址](https://storage.googleapis.com/zkevm/ptau/powersOfTau28_hez_final_20.ptau)。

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

### Nova 最终 Beacon

最终 zkey transcript 记录为：

```text
contribution #87 Final Beacon - BTC block 957683
Beacon generator: 000000000000000000001d7e96a4824da79cecfcebed7277d157fa9a99343941
Beacon iterations Exp: 10
```

## 不要混用两个体系

只能在同一个目录内使用对应的密钥、验证密钥、R1CS、witness 生成文件和证明
输入。Classic 证明无法用 Nova 文件验证，Nova 证明也无法用 Classic 文件验证。
