# promotin — MCP接続セットアップ

セールスコピー制作物（永江将典さん／中川信介さん／名郷根修さん案件）および自炊PDFナレッジに、Claude Code から MCP 経由でアクセスするための設定と運用メモです。

---

## 1. 現在の接続状況

| 対象 | 状態 | 方式 |
| --- | --- | --- |
| Google Drive (`ikeyoshi.blue18@gmail.com`) | **接続済み・動作確認済み** | Web 版 Claude Code の Google Drive MCP コネクタ |
| ローカル Mac デスクトップ | **未接続（ユーザー側での作業が必要）** | ローカル Claude Code + `@modelcontextprotocol/server-filesystem` |
| PDF 本文の読み取り | **Drive 経由で実行可能** | Drive MCP `download_file_content` + Claude 側 PDF 読取 |

### なぜ Mac デスクトップはこちらで接続できないのか

このセッションは Claude Code on the web（Linux コンテナ）で動作しており、ユーザーの Mac のファイルシステムには到達できません。ローカルファイルを MCP で参照させるには、**Mac 上で動く Claude Code** に filesystem MCP を登録する必要があります（手順は §3）。

---

## 2. 識別済みのクライアント案件フォルダ／主要ドキュメント

今後のセッションで即座に参照できるよう、Drive 上のIDを控えています。

### (a) 永江将典さん案件
- 【永江将典さん案件】コピー制作物（フォルダ）
  - id: `1seSHSLNoKRjgxFWtvvOSaQJXcXNeEUgx`
- [永江将典さん案件]ナレッジ
  - id: `1dQ_Ta3FS6aTVpC4SeeEc55JRriIUhoiAWzqqgiL04WY`
- [永江将典さん案件]ナレッジ構築テンプレート
  - id: `1vJNouEMMpFK9c7JznwpgGmOQL1uU41Lo5Z3sURkVP4k`
- [永江将典さん案件]ステップメール＆ステップLINE(スタンダードプランレター売り)
  - id: `1XyumT7xK7OMrVW_0Jbj8oqW6ZAnTLqqG7nfj3s7KRpI`
- [永江将典さん案件] 『マネーリッチCEOラウンジ』プレミアムプランVSLページ＆セールスレター(通常募集用)
  - id: `16Qe8hjMNv3HFmq8T_dDWkGwFjik0jQbQcVCAEI6VUeM`
- [永江将典さん案件]会員サイトコンテンツ
  - id: `1HBYi2pcsVAnbzCn_TIX7hKsCxau0ng8zMwGUl8wyWaw`

### (b) 中川信介さん案件
- [中川信介さん案件]ナレッジ構築
  - id: `1-SMh208XUo1rYUoMgIlTRZgxjxQBHpUgBzudFp3u5jk`
- [中川信介さん案件]メール返信/メッセージ送信テンプレート
  - id: `1LY0iRorYfd5HYb90C2SY0l1cJCMsJqeFHo9d1rFj-Cw`
- [中川信介さん案件]事務局対応依頼内容
  - id: `1N6WkiqhaHKqkDSM1bfhgbaRYwe7VH8w6zqjoQL3Iv94`

### (c) 名郷根修さん案件
- 3：名郷根 修さん案件（案件フォルダ）
  - id: `1TvsoM73r082XvftKmEoQF4gQYQnGHuI0`
- 【名郷根さん案件】画像(デザイン依頼用)
  - id: `1oEb7JmQSsHYDh86hhb1ECvclXIWj4f2D`
- [名郷根 修さん案件]メール返信/メッセージ送信テンプレート
  - id: `1FU0xIi_LGtvdWav9dmb2CN0lZX22MAOB1Z_wC0jMT3w`
- 名郷根 修さんコーチングリスト
  - id: `1lhGzBk4GwBuyNy_bOXs0XnMl-xonyn8X`

### ナレッジ / 自炊PDF参照フォルダ
- [2025年]AI関連＆プロモ関連
  - id: `1t3JhKgtkZx_9HDmmUJ3fljOA83LshTke`

---

## 3. Mac デスクトップを MCP に繋ぐ手順（ユーザー側で実行）

ローカル Mac の Claude Code（ターミナルで `claude` を起動する版）で、以下のいずれかを実行してください。Web セッションとは別の接続になります。

### 方法A: `claude mcp add` で登録

```bash
claude mcp add desktop-fs \
  --scope user \
  -- npx -y @modelcontextprotocol/server-filesystem \
  "/Users/$(whoami)/Desktop"
```

複数ディレクトリを含めたい場合は末尾に追加します:

```bash
claude mcp add desktop-fs \
  --scope user \
  -- npx -y @modelcontextprotocol/server-filesystem \
  "/Users/$(whoami)/Desktop" \
  "/Users/$(whoami)/Documents"
```

### 方法B: `~/.claude/settings.json` を直接編集

```json
{
  "mcpServers": {
    "desktop-fs": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/<あなたのユーザ名>/Desktop"
      ]
    }
  }
}
```

### 確認
ローカルの Claude Code で `/mcp` を実行し、`desktop-fs` が `connected` と表示されれば成功です。

> ⚠️ **注意**: Claude Code on the web（このセッション）には `desktop-fs` は現れません。Web 版はユーザーの Mac にアクセスできないためです。デスクトップを直接読ませたい作業は、ローカル版 Claude Code で行ってください。

---

## 4. 自炊PDFの文字起こしワークフロー

「MCP 接続して自動で文字起こし」という常駐サービスは用意していません（意図せぬAPI課金や処理負荷を招くため）。代わりに**オンデマンド**で取り出し、必要な部分だけ読み取る運用を採ります。

### 基本フロー
1. Drive MCP の `search_files` で対象 PDF を特定
2. `get_file_metadata` で `id` と `mimeType` (`application/pdf`) を確認
3. `download_file_content` で PDF バイナリを取得
4. Claude の Read ツールで PDF を読み取り（`pages` パラメータで対象ページを指定）

### テキスト抽出可能な PDF（デジタル PDF）
Claude の Read ツールがそのままテキスト＋画像を抽出します。10ページ以上の場合は `pages: "1-5"` のようにページ範囲を必ず指定してください。

### スキャン PDF（画像のみ＝OCRが必要）
Read ツールはページを画像として取り込むため、Claude のマルチモーダル視覚読取で文字起こし可能です。ただし精度を上げたい／大量ページを一括処理したい場合は、以下のいずれかをローカル Mac 側で実行することを推奨します:

- macOS 標準の Preview → 「テキスト選択」でコピー
- `ocrmypdf input.pdf output.pdf`（Homebrew: `brew install ocrmypdf`）
- Google Drive で PDF を Google ドキュメント形式で「開く」と Google 側 OCR が走り、Docs として保存される（小〜中容量向け）

OCR 済み Google ドキュメントができれば、以降は Drive MCP からテキストとして直接読めます。

---

## 5. セッション開始時のチェック

このリポジトリを開いた時に Claude が最初にやること:

1. `/mcp` 相当で Google Drive コネクタが `connected` か確認
2. 本 README の §2 のIDを参照して、作業対象のドキュメントを直接 `get_file_metadata` / `download_file_content`
3. ローカルファイルが必要な依頼が来たら、ユーザーに「ローカル Claude Code で作業してください」または「対象ファイルを Drive にアップしてください」と案内

---

## 6. 制約・未対応事項（正直な明示）

- Web セッションからユーザーの Mac ローカルファイルへ直接アクセスする手段はなし。§3 の手順はユーザー側で一度だけ実施が必要。
- Drive MCP はユーザーアカウント `ikeyoshi.blue18@gmail.com` にスコープされています。別アカウントの共有フォルダは、そのアカウントに共有された状態である必要あり。
- 「常駐で PDF を自動文字起こし」は未実装（§4 のオンデマンド方式で代替）。
