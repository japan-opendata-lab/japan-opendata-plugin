# Japan Open Data Plugin (`japan-opendata`)

**Japan Open Data Lab（デタマチ）** が公開している **自治体スクリーナー MCP サーバー**（全国 1,741 市区町村 × 50 公表統計指標・API キー不要）への接続設定、自治体コード（5 桁）× 法人番号（13 桁）の横断検索スキル、および出典明記ルールをまとめた **マルチプラットフォーム対応の公開プラグイン** です。

- リモート MCP エンドポイント（Streamable HTTP・認証不要）: `https://mcp.jpopendata.jp/mcp`
- リモート MCP ヘルスチェック: https://mcp.jpopendata.jp/health
- Web UI（自治体スクリーナー）: https://jpopendata.jp/screener/
- MCP サーバー本体（公開リポジトリ）: https://github.com/japan-opendata-lab/municipality-screener
- 公開データエンドポイント: `https://jpopendata.jp/screener/screener-data.json`（実行時取得・データ非同梱）

---

## 対応プラットフォームと導入方法

1 リポジトリで以下の主要 AI コーディングエージェント／CLI に対応しています。

### 前提条件
- **追加の環境構築は不要（Python / `uvx` 不要）**：デフォルトで Cloudflare Workers 上のリモート MCP（`https://mcp.jpopendata.jp/mcp`）へ直接接続します。
- ローカル（stdio）で実行したい場合の任意オプションとして、**[uv](https://docs.astral.sh/uv/) (`uvx`)** または以下の `pip` インストールで `municipality-screener-mcp` を起動する構成も利用できます。

```bash
pip install "git+https://github.com/japan-opendata-lab/municipality-screener.git#subdirectory=mcp"
```

### 1. Google Antigravity
```bash
agy plugin install https://github.com/japan-opendata-lab/japan-opendata-plugin
```
（手動配置の場合は本リポジトリを `~/.gemini/config/plugins/japan-opendata/` に配置）

### 2. Claude Code
```bash
claude plugin marketplace add japan-opendata-lab/japan-opendata-plugin
claude plugin install japan-opendata@japan-opendata-lab
```
（または Claude Code 内で `/plugin` を開き、Discover タブから `japan-opendata` を導入）

### 3. OpenAI Codex
```bash
codex plugin marketplace add japan-opendata-lab/japan-opendata-plugin
```
（または Codex 内で `/plugins` を開いて `japan-opendata` を有効化）

### 4. Gemini CLI
```bash
gemini extensions install https://github.com/japan-opendata-lab/japan-opendata-plugin
```

### 5. Cursor
本リポジトリを `~/.cursor/plugins/local/japan-opendata` にクローンするか、Cursor の **Customize → Plugins** から `.cursor-plugin/plugin.json` として読み込んでください。

### 6. Agent Skills 単体導入（`skills.sh` — 各種エージェント横断）
スキル（`japan-opendata-cross-search`）のみを Claude Code / Cursor / Codex / GitHub Copilot 等へ追加する場合：

```bash
npx skills add japan-opendata-lab/japan-opendata-plugin
```

---

## 同梱構成

```text
japan-opendata-plugin/
├── plugin.json                                     # Antigravity マニフェスト
├── mcp_config.json                                 # Antigravity 用 MCP 設定
├── .mcp.json                                       # Claude Code / Codex / Cursor 共用 MCP 設定
├── gemini-extension.json                           # Gemini CLI 拡張マニフェスト
├── GEMINI.md                                       # Gemini CLI 用コンテキスト（出典ルール＋MCPガイド）
├── .claude-plugin/
│   ├── plugin.json                                 # Claude Code プラグインマニフェスト
│   └── marketplace.json                            # Claude Code マーケットプレイス定義
├── .codex-plugin/
│   └── plugin.json                                 # OpenAI Codex プラグインマニフェスト
├── .agents/
│   └── plugins/
│       └── marketplace.json                        # OpenAI Codex マーケットプレイス定義
├── .cursor-plugin/
│   └── plugin.json                                 # Cursor プラグインマニフェスト
├── .cursor/
│   └── rules/
│       └── japan-opendata-attribution.mdc          # Cursor 常時適用ルール
├── rules/
│   └── japan-opendata-attribution.md               # Antigravity 条件付き適用ルール（出典・欠損厳守）
├── skills/
│   └── japan-opendata-cross-search/
│       └── SKILL.md                                # 共通スキル（5桁自治体コード×13桁法人番号 横断検索）
├── assets/
│   ├── logo.svg                                    # 公式ロゴ（透過SVG 256×256）
│   └── logo.png                                    # 公式ロゴ（透過PNG 256×256）
├── LICENSE                                         # MIT License
└── README.md
```

---

## 利用可能な MCP ツール（すべて読み取り専用）

| ツール名 | 用途 |
| :--- | :--- |
| `list_indicators` | 全 50 指標の定義・単位・一次出典・注記・分布統計を確認 |
| `search_municipalities` | 指標の範囲条件・都道府県・沿岸/鉄道フラグ・人口 1 万人あたり換算で 1,741 市区町村を絞り込み |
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
