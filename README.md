# Japan Open Data Plugin (`japan-opendata`)

Antigravity 向けの公開プラグインです。
**Japan Open Data Lab（デタマチ）** が公開している **自治体スクリーナー MCP サーバー**（全国 1,741 市区町村 × 50 公表統計指標）への接続設定、自治体コード（5桁）・法人番号（13桁）での横断検索スキル、および出典明記ルールを 1 パッケージにまとめています。

- Web UI（自治体スクリーナー）: https://jpopendata.jp/screener/
- MCP サーバー本体（公開リポジトリ）: https://github.com/japan-opendata-lab/municipality-screener
- 公開データエンドポイント: `https://jpopendata.jp/screener/screener-data.json`（API キー不要・実行時取得）

---

## 含まれる構成

```text
japan-opendata-plugin/
├── plugin.json                                     # プラグインマニフェスト
├── mcp_config.json                                 # 自治体スクリーナー MCP 接続設定
├── skills/
│   └── japan-opendata-cross-search/
│       └── SKILL.md                                # 自治体コード(5桁)×法人番号(13桁) 横断検索スキル
├── rules/
│   └── AGENTS.md                                   # 出典明記・ライセンス・欠損値厳守ルール
├── assets/
│   └── logo.svg                                    # 公式ロゴ（透過SVG）
├── LICENSE                                         # MIT License
└── README.md
```

---

## 前提条件とインストール

### 前提条件
- `mcp_config.json` は公開リポジトリ（`japan-opendata-lab/municipality-screener`）の MCP サーバーを **`uvx`**（[uv](https://docs.astral.sh/uv/)）経由で起動します（Python 3.10 以上）。
- `uvx` を使わず既存の Python 環境で動かしたい場合は、以下でパッケージをインストールしたうえで、`mcp_config.json` の `command` を `"municipality-screener-mcp"`、`args` を `[]` に差し替えてください。

```bash
pip install "git+https://github.com/japan-opendata-lab/municipality-screener.git#subdirectory=mcp"
```

### Antigravity への導入

公開リポジトリから導入する場合：

```bash
agy plugin install https://github.com/japan-opendata-lab/japan-opendata-plugin
```

ローカル配置で試す場合：
本ディレクトリを `~/.gemini/config/plugins/japan-opendata/` に配置すると、Antigravity が自動認識します。

---

## 利用可能な MCP ツール（すべて読み取り専用）

| ツール名 | 用途 |
| :--- | :--- |
| `list_indicators` | 全 50 指標の定義・単位・一次出典・注記・分布統計を確認 |
| `search_municipalities` | 指標の範囲条件・都道府県・沿岸/鉄道フラグ・人口1万人あたり換算で 1,741 市区町村を絞り込み |
| `get_municipality` | 5 桁の全国地方公共団体コードまたは日本語自治体名で全 50 指標プロフィールを取得 |
| `compare_municipalities` | 2〜5 自治体の指標を横並び比較 |

---

## 利用プロンプト例

- 「人口増減率がプラスで財政力指数 1.0 以上の自治体を上位 10 件、一次出典付きで抽出して」
- 「自治体コード `13101`（千代田区）と `27100`（大阪市）の主要指標を比較して」
- 「法人番号から所在地の自治体コードを特定し、その地域の人口・事業所数・一般病院数を出典付きでまとめて」

---

## ライセンス・免責事項

- **プラグイン構成・コード**: [MIT License](LICENSE)
- **自治体スクリーナー編集データセット**: **CC BY 4.0（Japan Open Data Lab）**。原典（各府省庁・自治体等）の利用条件が異なる場合は、原典の条件が優先されます。
- **独立性**: Japan Open Data Lab（デタマチ）は独立したオープンデータ研究プロジェクトであり、日本政府・各府省庁・地方自治体の公式サービスではありません。
