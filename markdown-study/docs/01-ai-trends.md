# 1. 最新の AI 動向

AI が書く文書（1.1）にも、AI に読ませる文書（1.2〜1.4）にも、Markdown が使われています。

## 1.1 AI の回答

AI は、回答を Markdown で書いて返します。Copilot Chat の画面は、それを整形して表示しています。

```markdown title="AI が返す回答の例"
### 原因

受信バッファ `rx_buf` の空きを確認せずに、書き込んでいます。

### 対策

1. 書き込む前に、空きを確認する
2. 空きがないときは、受信データを捨てて、**エラーカウンタを加算**する
```

<div class="preview" markdown>

Copilot Chat の画面での表示

<p class="sample-heading">原因</p>

受信バッファ `rx_buf` の空きを確認せずに、書き込んでいます。

<p class="sample-heading">対策</p>

1. 書き込む前に、空きを確認する
2. 空きがないときは、受信データを捨てて、**エラーカウンタを加算**する

</div>

- 主要な AI は、指示しなくても回答に Markdown を使う[^1]
- 図も、Mermaid（5章）のコードで返せる[^2]
- 回答は、そのまま Markdown の文書に貼り付けられる

## 1.2 Markdown への変換

AI に読ませるために、今ある文書を Markdown に変換する動きがあります。

| 変換するもの | ツール | 公開元 |
| --- | --- | --- |
| Word、Excel、PowerPoint、PDF | MarkItDown[^1] | Microsoft |
| Web ページ（HTML） | Markdown for Agents[^3] | Cloudflare（2026年2月） |

Microsoft は、Markdown にする理由に、主要な AI がよく理解でき、トークンも少なく済むことを挙げています[^1]。トークンは、AI が文章を処理するときの単位です。AI が一度に読める量も、利用量も、トークンで数えます。

Cloudflare のブログ記事1本の場合、HTML では 16,180 トークン、Markdown では 3,150 トークンで、約80%少なくなります[^3]。

```mermaid
---
config:
  xyChart:
    width: 640
    height: 200
  themeVariables:
    xyChart:
      plotColorPalette: "#0b7a75"
---
xychart-beta horizontal
    x-axis ["HTML", "Markdown"]
    y-axis "トークン数" 0 --> 18000
    bar [16180, 3150]
```

最初から Markdown で書いた文書は、変換せずに AI に渡せます。

## 1.3 指示ファイル

Copilot に守らせたいルールは、Markdown のファイル（指示ファイル）に書いて、プロジェクトに置きます[^4]。

指示ファイル（`AGENTS.md`）の例です。特別な書式はなく、見出しと箇条書きで書きます。

```markdown
# AGENTS.md

## ビルド

- `make all` でビルドする
- 警告が出たら、エラーと同じように直す

## コーディング規約

- 関数名はモジュール名から始める（例：`uart_send`）
- 動的メモリ確保は使わない
```

指示ファイルには、次の種類があります。

| ファイル | 書く内容 |
| --- | --- |
| `.github/copilot-instructions.md` | Copilot 向けの指示。プロジェクト全体に適用する |
| `AGENTS.md` | Copilot 以外のツール（Codex、Cursor、Gemini CLI など）も読む、共通の指示[^5] |
| `SKILL.md` | 特定の作業の手順[^6] |

`AGENTS.md` は、6万以上のオープンソースプロジェクトが使っています。2025年12月には、Linux Foundation の下にある Agentic AI Foundation に寄贈されました[^7]。

## 1.4 仕様書からの実装

仕様書を Markdown で書き、それをもとに AI に実装させる進め方が出てきています。

- GitHub が公開している「Spec Kit」は、仕様書 → 計画 → タスク → コードの順に、AI と開発を進めるツールキット[^8]
- 仕様書、計画、タスクは、Markdown のファイルとしてリポジトリの中に残る[^9]

[^1]: [MarkItDown（Microsoft）](https://github.com/microsoft/markitdown)
[^2]: [ダイアグラムの作成（GitHub Docs）](https://docs.github.com/ja/copilot/tutorials/copilot-chat-cookbook/communicate-effectively/creating-diagrams)
[^3]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
[^4]: [GitHub Copilot 用のリポジトリ カスタム命令の追加（GitHub Docs）](https://docs.github.com/ja/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
[^5]: [AGENTS.md](https://agents.md/)
[^6]: [エージェントのスキル（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/agents/about-agent-skills) ／ [Agent Skills Specification](https://agentskills.io/specification)
[^7]: [OpenAI co-founds Agentic AI Foundation, donates AGENTS.md（OpenAI）](https://openai.com/index/agentic-ai-foundation/)
[^8]: [Spec Kit（GitHub）](https://github.com/github/spec-kit)
[^9]: [Examine GitHub Spec Kit Workflows and Optional Commands（Microsoft Learn）](https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-enterprise-developers/3-examine-github-spec-kit)
