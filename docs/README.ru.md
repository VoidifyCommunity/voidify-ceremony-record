# Voidify Ceremony Record

[English](../README.md) | [中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

Это общая публичная запись двух независимых церемоний Voidify Phase 2.
**Classic** использует схему `withdraw`, а **Nova** — схему `transaction2`.
Обе используют Groth16 на BN254, однако ключи доказательства, ключи
верификации, генераторы witness, схемы и входы доказательств несовместимы
между собой.

```text
classic/  Артефакты ceremony Classic withdraw и цепочка вкладов
nova/     Артефакты ceremony Nova transaction2 и цепочка вкладов
README.md Эта общая запись
docs/     Переводы этой общей записи
```

В этом репозитории не хранится приватный материал вкладов.

## Classic

Полная запись Classic находится в [`classic/`](../classic/). В ней содержатся
82 ключа вкладов участников и финальный beacon-ключ для схемы `withdraw`.

| Артефакт | Путь | SHA-256 |
| --- | --- | --- |
| Финальный ключ доказательства | [`classic/withdraw.zkey`](../classic/withdraw.zkey) | `d36070a93a75e6d057504a8e5a7d2bebc47bfe55b2329272a09c37f6a9222b68` |
| Генератор witness | [`classic/withdraw.wasm`](../classic/withdraw.wasm) | `4e03b14c32524b9d707c883d17a92f84ff9a95d599fdc7249bd2ca90525541f2` |
| Ключ верификации | [`classic/verification_key.json`](../classic/verification_key.json) | `92fedf9991a3ba017c4b2ab87c68e25942f28d47030d356b48fbb95f699e1ab2` |
| Упорядоченная запись вкладов | [`classic/contributions.csv`](../classic/contributions.csv) | Включена в [`classic/SHA256SUMS`](../classic/SHA256SUMS) |
| Цепочка вкладов | [`classic/contributions/`](../classic/contributions/) | Включена в [`classic/SHA256SUMS`](../classic/SHA256SUMS) |

Публичный ключ верификации экспортирован из `classic/withdraw.zkey`. Он
использует Groth16 / BN254 и содержит восемь публичных входов.

### Проверка Classic

Запускайте из корня репозитория. Отдельно потребуются соответствующие
`withdraw.r1cs` и `powersOfTau28_hez_final_20.ptau`.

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

### Финальный Beacon Classic

Финальный ключ — запись `83` в `classic/contributions.csv`; в нём записано:

```text
contribution #83 Final Beacon — BTC block 949722
Beacon generator: 000000000000000000001031ce1a20b3f30a2acdce33e206f9c7d035f1fd870d
Beacon iterations Exp: 10
```

Чтобы вывести финальный transcript, выполните:

```bash
npx --yes snarkjs@0.7.6 zkey verify "$R1CS" "$PTAU" withdraw.zkey --verbose
```

## Nova

Полная запись Nova находится в [`nova/`](../nova/). Она содержит исходный код и
R1CS `transaction2`, ключ Phase 2 genesis, 86 контрольных точек участников
и финальный beacon-ключ.

| Артефакт | Путь | SHA-256 |
| --- | --- | --- |
| Ключ Phase 2 genesis | [`nova/genesis.zkey`](../nova/genesis.zkey) | `1b4e91d504ceda91d21c396dba6e6340e15e8842422ca8a9bad46fdb800bb635` |
| Контрольные точки участников | [`nova/contributions/`](../nova/contributions/) | Включены в [`nova/SHA256SUMS`](../nova/SHA256SUMS) |
| Финальный ключ доказательства | [`nova/final.zkey`](../nova/final.zkey) | `57d4dd83a219cf7b8a864e2897b51c734dd7420dfa0c7b905dfc56167153788f` |
| Ключ верификации | [`nova/verification_key.json`](../nova/verification_key.json) | `5a5608c0861a89ac368e51ad544a114004cae10d8c5f4d096076ab9d1f535b11` |
| Ограничения схемы | [`nova/transaction2.r1cs`](../nova/transaction2.r1cs) | `f989d8584704226a147e9f870dc6b959523d42e1a6b78bb307eeb42c12310de2` |
| Генератор witness | [`nova/nova-transaction.wasm`](../nova/nova-transaction.wasm) | `8315c2285a321b43144cc1d990bc086a2dd7a6fecf179c6b692b81c8f6a9537f` |
| Исходный код схемы | [`nova/transaction2.circom`](../nova/transaction2.circom), [`nova/transaction.circom`](../nova/transaction.circom), [`nova/keypair.circom`](../nova/keypair.circom), [`nova/merkleProof.circom`](../nova/merkleProof.circom) | Включён в [`nova/SHA256SUMS`](../nova/SHA256SUMS) |
| Упорядоченная запись вкладов | [`nova/contributions.csv`](../nova/contributions.csv) | Включена в [`nova/SHA256SUMS`](../nova/SHA256SUMS) |

`nova/final.zkey` побайтно совпадает с артефактом продуктового фронтенда,
названным `nova-transaction.zkey`. Публичный ключ верификации использует
Groth16 / BN254 и имеет пять публичных входов: `root`, `publicAmount`,
`extDataHash`, `inputNullifier` и `outputCommitment`.

### Проверка Nova

Запускайте из корня репозитория. Получите соответствующий Phase 1 transcript
`powersOfTau28_hez_final_20.ptau`; ожидаемый SHA-256:
`159d3f938d941e06767d99f30b9fe59a245400a4aae138cf8e411732d7a2f6cd`.
Исходный код координатора ссылается на
[загрузку transcript Hermez](https://storage.googleapis.com/zkevm/ptau/powersOfTau28_hez_final_20.ptau).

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

### Финальный Beacon Nova

В transcript финального zkey записано:

```text
contribution #87 Final Beacon - BTC block 957683
Beacon generator: 000000000000000000001d7e96a4824da79cecfcebed7277d157fa9a99343941
Beacon iterations Exp: 10
```

## Не смешивайте системы

Используйте ключи, ключ верификации, R1CS, генератор witness и входы
доказательств только из одного каталога. Доказательство Classic нельзя
верифицировать артефактами Nova, и наоборот.
