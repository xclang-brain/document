# 1. 最新の AI 動向

AI に読ませる文書も、AI が書く文書も、Markdown が使われています。ここでは Markdown に関わる動向を4つ紹介します。

| 動向 | 例 |
| --- | --- |
| AI への指示を Markdown で書く | `copilot-instructions.md`、`AGENTS.md`、`SKILL.md` |
| AI の回答が Markdown で返る | Copilot Chat の回答 |
| AI に読ませる文書を Markdown に変換する | MarkItDown（Microsoft）、Markdown for Agents（Cloudflare） |
| 仕様書を Markdown で書き、AI に実装させる | Spec Kit（GitHub） |

## 1.1 AI への指示を Markdown で書く

Copilot は、リポジトリに置かれた指示ファイルを読んでから作業します。指示ファイルは Markdown で書きます[^1]。

| ファイル | 書く内容 |
| --- | --- |
| `.github/copilot-instructions.md` | リポジトリ全体に適用する指示 |
| `AGENTS.md` | AI エージェント向けの指示。Copilot のほか、Codex、Cursor、Gemini CLI などのツールも読む[^2] |
| `SKILL.md` | 特定の作業の手順（agent skill）[^3] |

`AGENTS.md` の例です。特別な書式はなく、見出しと箇条書きで書きます。

```markdown
# AGENTS.md

## ビルド

- `make all` でビルドする
- 警告が出たら、エラーと同じように直す

## コーディング規約

- 関数名はモジュール名から始める（例：`uart_send`）
- 動的メモリ確保は使わない
```

- `AGENTS.md` は 2025年12月に、Linux Foundation の下にある Agentic AI Foundation に寄贈された。6万以上のオープンソースプロジェクトが使っている[^4]

## 1.2 AI の回答が Markdown で返る

- 主要な LLM は、指示しなくても回答に Markdown を使う[^5]
- Copilot Chat の画面は、回答の Markdown を見出しや表に整形して表示している
- 図も Mermaid（5章）のコードで返せる[^6]
- 回答は、そのまま Markdown の文書に貼り付けられる

## 1.3 AI に読ませる文書を Markdown に変換する

- Microsoft は、Word・Excel・PowerPoint・PDF を Markdown に変換するツール「MarkItDown」を公開している。主要な LLM は Markdown をよく理解でき、トークンも少なく済むことを理由に挙げている[^5]
- Cloudflare は 2026年2月に、Web ページを Markdown に変換して AI に返す機能を公開した。同社のブログ記事の場合、HTML では 16,180 トークン、Markdown では 3,150 トークンで、約80%少ない[^7]

トークンは、AI が文章を処理するときの単位です。AI が一度に読める量も、利用量も、トークンで数えます。

最初から Markdown で書いた文書は、変換せずに AI に渡せます。

## 1.4 仕様書を Markdown で書き、AI に実装させる

- GitHub が公開している「Spec Kit」は、仕様 → 計画 → タスク → コードの順に、AI と開発を進めるツールキット[^8]
- 仕様、計画、タスクは Markdown のファイルとして残る[^9]

[^1]: [GitHub Copilot 用のリポジトリ カスタム命令の追加（GitHub Docs）](https://docs.github.com/ja/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
[^2]: [AGENTS.md](https://agents.md/)
[^3]: [エージェントのスキル（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/agents/about-agent-skills) ／ [Agent Skills Specification](https://agentskills.io/specification)
[^4]: [OpenAI co-founds Agentic AI Foundation, donates AGENTS.md（OpenAI）](https://openai.com/index/agentic-ai-foundation/)
[^5]: [MarkItDown（Microsoft）](https://github.com/microsoft/markitdown)
[^6]: [ダイアグラムの作成（GitHub Docs）](https://docs.github.com/ja/copilot/tutorials/copilot-chat-cookbook/communicate-effectively/creating-diagrams)
[^7]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
[^8]: [Spec Kit（GitHub）](https://github.com/github/spec-kit)
[^9]: [Examine GitHub Spec Kit Workflows and Optional Commands（Microsoft Learn）](https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-enterprise-developers/3-examine-github-spec-kit)
