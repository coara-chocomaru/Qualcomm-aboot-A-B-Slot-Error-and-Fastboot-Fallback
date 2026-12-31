# Qualcomm aboot A/B Slot Error and Fastboot Fallback
`古いQualcomm端末でしか調べてないので端末によって処理やGPT内容は異なります。`

## 1. 処理全体の流れ

```mermaid
flowchart TD
    A[元の GPT: boot が 1 エントリー] --> B[boot を boot_a に変更]
    B --> C[元の boot 領域を 2 分割]
    C --> D[未使用 entry に boot_b を追加]
    D --> E[boot_a / boot_b の Attributes を同じ値に設定]
    E --> F[aboot が boot_a / boot_b のペアを検出]
    F --> G[Priority 4 から 1 の順に候補を検査]
    G --> H{Active bit が 1 で bit 55 が 0 の候補があるか}
    H -->|ある| I[該当 slot を選択]
    H -->|ない| J[selector が -1 を返す]
    J --> K[Active Slot: INVALID]
    K --> L[後続の共通起動処理]
    L --> M{編集したGPTだと通常起動が失敗して fallback 処理に進む}
    M --> O[slot無し+通常起動失敗のfallbackで、Reverting to fastboot mode が設定される]
    O --> P[Fastboot 処理へ進む]
```

## 2. 編集前のGPTの例

編集前のGPT では、`boot` だけあります

| 項目 | 元の値 |
|---|---:|
| GPT entry | 21 |
| Partition name | `boot` |
| First LBA | `242176` |
| Last LBA | `373247` |
| Sector 数 | `131072` |
| 容量 | `64 MiB` |
| Attributes | `0x1000000000000000` |
| Type GUID（raw bytes） | `867f112085e95743b9ee374bc1d8487d` |
| Unique GUID（raw bytes） | `15000000000000000000000000000000` |

## 3. GPTの編集

GPT entry 21 を次のように変更します。

| フィールド | 編集前 | 編集後 |
|---|---|---|
| Partition name | `boot` | `boot_a` |
| First LBA | `242176` | `242176` |
| Last LBA | `373247` | `307711` |
| Attributes | `0x1000000000000000` | `0x1001000000000000` |
| Type GUID | 変更なし | 元の値を維持 |
| Unique GUID | 変更なし | 元の値を維持 |

次に元 GPT で未使用だった entry 66 に、次のエントリーを作成します。

| フィールド | 設定値 |
|---|---|
| Partition name | `boot_b` |
| First LBA | `307712` |
| Last LBA | `373247` |
| Attributes | `0x1001000000000000` |
| Type GUID（raw bytes） | `867f112085e95743b9ee374bc1d8487d` |
| Unique GUID（raw bytes） | `42000000000000000000000000000000` |

パーティション名は GPT entry の Name フィールドに UTF-16LE で格納します。

### 4 A/B 両方の Attributes を同じ値にする

今回の再現構成では、`boot_a` と `boot_b` の Attributes を両方とも次の値にします。

```text
0x1001000000000000
```

GPT 上の 64-bit Attributes 値を little-endian のバイト列で表すと、次のとおりです。

```text
00 00 00 00 00 00 01 10
```

この値に含まれる判定ビットは次のとおりです。

| Attributes のビット | 設定値 | selector 上の意味 |
|---|---:|---|
| `[49:48]` | `01` | Priority 1 |
| `50` | `0` | Active ではない |
| `55` | `0` | selector の bit 55 条件を満たす |
| `60` | `1` | 元の `boot` Attributes から維持 |

重要なのは、A/B 両方の Priority を `1` にし、Active bit 50 を両方 `0` にすることです。これにより、Priority は一致しても有効 slot として選択される entry が存在しなくなります。

## 5. この Attributes で slot 選択エラーになる理由

### 5.1 A/B ペアの検出

aboot は GPT のパーティション名を確認し、`boot` を基準に `_a` と `_b` の suffix を持つエントリーを探します。

今回の GPT では、次の 2 つがペアとして認識される名前になっています。

- `boot_a`
- `boot_b`

### 5.2 selector が Attributes から取り出す値

selector は各 entry の Attributes から、Priority bits `[49:48]`、Active bit `50`、bit `55` を確認します。

今回のgpt例では両 entry は次の値です。

| Partition | Priority `[49:48]` | Active bit 50 | bit 55 |
|---|---:|---:|---:|
| `boot_a` | 1 | 0 | 0 |
| `boot_b` | 1 | 0 | 0 |

### 5.3 Priority 4 から 1 までの検査

selector は Priority `4` から `1` まで順番に検査します。

| 検査 Priority | `boot_a` | `boot_b` | 結果 |
|---:|---|---|---|
| 4 | Priority 不一致 | Priority 不一致 | 候補なし |
| 3 | Priority 不一致 | Priority 不一致 | 候補なし |
| 2 | Priority 不一致 | Priority 不一致 | 候補なし |
| 1 | Priority 一致・Active 0 | Priority 一致・Active 0 | 有効候補なし |

Priority `1` の検査では Priority 自体は一致します。しかし、両方とも Active bit 50 が `0` なので、どちらも選択されません。

Priority `0` の特別処理にも入りません。今回の値は Priority `1` であり、Priority `0` の未初期化 slot 向け処理とは異なる状態にしているためです。

### 5.4 selector の戻り値と INVALID 表示

Priority `4` から `1` まで検査しても有効候補が見つからない場合、selector は `-1` を返します。

呼び出し元は戻り値 `-1` を検出すると、INVALID 状態が設定されます

```text
Active Slot: (INVALID)
```

```text
boot_a: Priority=1, Active=0, bit55=0
boot_b: Priority=1, Active=0, bit55=0
```

処理の関係はこんな感じ

1. GPT Attributes により有効 slot が見つからず、`INVALID` になる。
2. INVALID 表示後、aboot の共通起動処理へ戻る。
3. 通常起動が不可で fallback 処理に進む。
4. slot無し+起動不可のfallback処理でabootによってFastboot fallback へ進む。

   ```text
   ERROR: Could not do normal boot. Reverting to fastboot mode.
   ```

5. その後の Fastboot 処理が起動します。
