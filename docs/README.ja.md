# Voidify Ceremony Record

[English](../README.md) | [中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

このリポジトリには、Voidify の withdraw 回路に対する Phase 2 ceremony
の証明鍵記録が保存されています。

## 内容

| パス | 説明 |
| --- | --- |
| `contributions/` | 順番に保存された、参加者による 82 個の受理済み貢献鍵。 |
| `contributions.csv` | 各出力パスと貢献メタデータを含む、順序付き ceremony 記録。 |
| `withdraw.zkey` | beacon 貢献後の最終証明鍵。Release アセット `withdraw.zip` で配布されます。 |
| `withdraw.wasm` | 最終証明鍵と共に使用する witness 生成用 WASM ファイル。Release アセット `withdraw.zip` で配布されます。 |

このリポジトリの GitHub Releases ページから `withdraw.zip` をダウンロードし、リポジトリのルートで展開します：

```bash
unzip /path/to/withdraw.zip
```

## 検証パス

`contributions.csv` に記録されている検証パスは次のとおりです：

```text
contributions/0001_4jm5kmV9.zkey
...
contributions/0082_5J7pfrra.zkey
withdraw.zkey
```

コマンドはリポジトリのルートで実行してください。対応する
`withdraw.r1cs` と `powersOfTau28_hez_final_20.ptau` を用意し、
次を実行します：

```bash
npm install --no-save snarkjs

R1CS=/path/to/withdraw.r1cs
PTAU=/path/to/powersOfTau28_hez_final_20.ptau

awk -F, 'NR > 1 { gsub(/^[[:space:]]+|[[:space:]]+$/, "", $8); print $8 }' contributions.csv |
while IFS= read -r key; do
  npx snarkjs zkey verify "$R1CS" "$PTAU" "$key"
done
```

このコマンドは、同一の回路および Phase 1 transcript に対して、最終の
`withdraw.zkey` を含む記録済みの各鍵を検証します。

## 最終 Beacon

82 回の参加者貢献の後、Bitcoin ブロック `949722` を用いた最後の
beacon 貢献が適用されました。これは `contributions.csv` の項目 `83`
として記録され、出力は `withdraw.zkey` です。

beacon データは `withdraw.zkey` 自体に埋め込まれています。次のコマンドで
表示および検証できます：

```bash
npx snarkjs zkey verify r1cs "$R1CS" "$PTAU" withdraw.zkey --verbose
```

最終 zkey には次の情報が記録されています：

```text
contribution #83 Final Beacon — BTC block 949722
Beacon generator: 000000000000000000001031ce1a20b3f30a2acdce33e206f9c7d035f1fd870d
Beacon iterations Exp: 10
```

```text
d36070a93a75e6d057504a8e5a7d2bebc47bfe55b2329272a09c37f6a9222b68  withdraw.zkey
```
