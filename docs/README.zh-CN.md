# Voidify Ceremony Record

[English](../README.md) | [中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

本仓库存放 Voidify 提款电路 Phase 2 ceremony 的证明密钥记录。

## 文件内容

| 路径 | 说明 |
| --- | --- |
| `contributions/` | 按顺序保存的 82 个参与者贡献密钥。 |
| `contributions.csv` | 有序的 ceremony 记录，包含每次贡献的输出路径和元数据。 |
| `withdraw.zkey` | 完成 beacon 后生成的最终证明密钥，通过 Release 附件 `withdraw.zip` 发布。 |
| `withdraw.wasm` | 与最终证明密钥配套使用的 witness 生成文件，通过 Release 附件 `withdraw.zip` 发布。 |

从本仓库的 GitHub Releases 页面下载 `withdraw.zip`，然后在仓库根目录解压：

```bash
unzip /path/to/withdraw.zip
```

## 验证路径

`contributions.csv` 中记录的验证路径为：

```text
contributions/0001_4jm5kmV9.zkey
...
contributions/0082_5J7pfrra.zkey
withdraw.zkey
```

请从仓库根目录执行命令。准备匹配的 `withdraw.r1cs` 和
`powersOfTau28_hez_final_20.ptau` 后执行：

```bash
npm install --no-save snarkjs

R1CS=/path/to/withdraw.r1cs
PTAU=/path/to/powersOfTau28_hez_final_20.ptau

awk -F, 'NR > 1 { gsub(/^[[:space:]]+|[[:space:]]+$/, "", $8); print $8 }' contributions.csv |
while IFS= read -r key; do
  npx snarkjs zkey verify "$R1CS" "$PTAU" "$key"
done
```

该命令将基于同一个电路和 Phase 1 transcript 验证记录中的每个密钥，
包括最终的 `withdraw.zkey`。

## 最终 Beacon

在 82 次参与者贡献之后，使用 Bitcoin 区块 `949722` 执行了最后一次
beacon 贡献。它记录为 `contributions.csv` 中的第 `83` 项，输出文件为
`withdraw.zkey`。

beacon 数据本身嵌入在 `withdraw.zkey` 中，可通过以下命令显示并验证：

```bash
npx snarkjs zkey verify r1cs "$R1CS" "$PTAU" withdraw.zkey --verbose
```

最终 zkey 中记录的内容为：

```text
contribution #83 Final Beacon — BTC block 949722
Beacon generator: 000000000000000000001031ce1a20b3f30a2acdce33e206f9c7d035f1fd870d
Beacon iterations Exp: 10
```

```text
d36070a93a75e6d057504a8e5a7d2bebc47bfe55b2329272a09c37f6a9222b68  withdraw.zkey
```
