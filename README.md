# zero-agent-experiment

Vercel Labs の新言語 [Zero](https://zerolang.ai/) v0.1.1 を、リリース翌日（2026-05-17）に macOS で触った検証コード一式。

関連記事: [Vercel Labsの新言語「Zero」のAIエージェント向け機能を試してみた](https://qiita.com/yamazaki-yuki-23)

## 検証環境

- OS: macOS（Darwin 24.6.0, arm64）
- Zero: `0.1.1`

```sh
curl -fsSL https://zerolang.ai/install.sh | bash
export PATH="$HOME/.zero/bin:$PATH"
zero --version
```

## ディレクトリ構成

```
.
├── hello-add/      # 動作確認用の最小サンプル
│   ├── hello.0     # zero run hello.0 で「hello from zero」出力
│   ├── add.0       # zero run add.0 で「math works」出力
│   └── crc-simple.0  # ★ darwin-arm64 direct backend の制約で zero run が落ちる例
├── bugs/           # 検証①: zero check --json で診断 JSON を取るための仕込みバグ
│   ├── bug-undefined.0  # NAM003: unknown identifier
│   ├── bug-type.0       # TYP003: return type mismatch
│   └── bug-raises.0     # check キーワード省略（check では通って run で落ちる）
├── zero-crc/       # CRC-32 CLI（zero new cli zero-crc で生成 → 編集）
│   ├── zero.json
│   ├── src/main.0  # ★ zero check は通るが run で CGEN004 が出る
│   └── README.md
└── graph-size/     # 検証③: zero graph/size --json の出力サンプル
    ├── graph.json
    └── size.json
```

## 再現コマンド

### 動作確認

```sh
zero run hello-add/hello.0
zero run hello-add/add.0
```

### 検証①: 診断 JSON

```sh
zero check --json bugs/bug-undefined.0
zero check --json bugs/bug-type.0
zero check --json bugs/bug-raises.0
```

### 検証②: explain と fix --plan

```sh
zero explain CGEN004 --json
zero fix --plan --json bugs/bug-undefined.0
```

### 検証③: graph / size

```sh
zero graph --json hello-add/hello.0
zero size --json hello-add/hello.0
zero doctor --json
```

### 検証 (失敗)

```sh
zero skills get zero --full
# => zero skills is served by the bin/zero wrapper; run `bin/zero skills` from the checkout.
```

## 既知の制約

- `zero run` は darwin-arm64 で `std` の別モジュール関数呼び出しに対応していない（CGEN004）
- そのため `zero-crc/` の CRC-32 CLI は `check` までしか通らない
- `zero skills` 系コマンドは配布バイナリでは無効化されている

## ライセンス

MIT
