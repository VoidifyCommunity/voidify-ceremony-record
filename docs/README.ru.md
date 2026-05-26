# Voidify Ceremony Record

[English](../README.md) | [中文](README.zh-CN.md) | [Русский](README.ru.md) | [日本語](README.ja.md)

Этот репозиторий содержит ключи доказательства церемонии Phase 2 для схемы
вывода средств Voidify.

## Содержимое

| Путь | Описание |
| --- | --- |
| `contributions/` | 82 принятых ключа вкладов участников в последовательном порядке. |
| `contributions.csv` | Упорядоченная запись церемонии с путями результатов и метаданными вкладов. |
| `withdraw.zkey` | Финальный ключ доказательства после beacon-вклада, публикуемый в Release-архиве `withdraw.zip`. |
| `withdraw.wasm` | WASM-файл для генерации witness с финальным ключом, публикуемый в Release-архиве `withdraw.zip`. |

Скачайте `withdraw.zip` на странице GitHub Releases этого репозитория и распакуйте его в корне репозитория:

```bash
unzip /path/to/withdraw.zip
```

## Путь Проверки

Путь проверки, записанный в `contributions.csv`:

```text
contributions/0001_4jm5kmV9.zkey
...
contributions/0082_5J7pfrra.zkey
withdraw.zkey
```

Выполняйте команды из корня репозитория. Получите соответствующие файлы
`withdraw.r1cs` и `powersOfTau28_hez_final_20.ptau`, затем выполните:

```bash
npm install --no-save snarkjs

R1CS=/path/to/withdraw.r1cs
PTAU=/path/to/powersOfTau28_hez_final_20.ptau

awk -F, 'NR > 1 { gsub(/^[[:space:]]+|[[:space:]]+$/, "", $8); print $8 }' contributions.csv |
while IFS= read -r key; do
  npx snarkjs zkey verify "$R1CS" "$PTAU" "$key"
done
```

Команда проверяет каждый записанный ключ относительно одной и той же схемы
и транскрипта Phase 1, включая финальный `withdraw.zkey`.

## Финальный Beacon

После 82 вкладов участников был применен финальный beacon-вклад с
использованием Bitcoin-блока `949722`. Он записан как элемент `83` в
`contributions.csv`, а его результатом является `withdraw.zkey`.

Данные beacon встроены непосредственно в `withdraw.zkey`. Их можно вывести и
проверить командой:

```bash
npx snarkjs zkey verify r1cs "$R1CS" "$PTAU" withdraw.zkey --verbose
```

В финальном zkey записано:

```text
contribution #83 Final Beacon — BTC block 949722
Beacon generator: 000000000000000000001031ce1a20b3f30a2acdce33e206f9c7d035f1fd870d
Beacon iterations Exp: 10
```

```text
d36070a93a75e6d057504a8e5a7d2bebc47bfe55b2329272a09c37f6a9222b68  withdraw.zkey
```
