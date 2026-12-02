# 1. 最新の AI 動向

AI に読ませる文書にも、AI が書く文書にも、Markdown が使われています。ここでは Markdown に関わる動向を4つ紹介します。

```mermaid
flowchart LR
    subgraph IN["AI に読ませる文書（Markdown）"]
        I["指示ファイル（1.1）"]
        D["Word や Web ページから<br/>変換した文書（1.3）"]
        S["仕様書（1.4）"]
    end
    subgraph OUT["AI が書く文書（Markdown）"]
        A["回答（1.2）"]
    end
    I --> AI(["AI"])
    D --> AI
    S --> AI
    AI --> A
```

## 1.1 指示ファイル

Copilot に守らせたいルールは、Markdown のファイル（指示ファイル）に書いて、プロジェクトに置きます[^1]。

```mermaid
flowchart LR
    F["指示ファイル<br/>（ビルド方法、規約など）"] -->|"作業の前に読む"| C(["Copilot"])
    Q["開発者の依頼"] --> C
    C --> R["ルールに沿った<br/>回答やコード"]
```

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
| `AGENTS.md` | Copilot 以外のツール（Codex、Cursor、Gemini CLI など）も読む、共通の指示[^2] |
| `SKILL.md` | 特定の作業の手順[^3] |

`AGENTS.md` は、6万以上のオープンソースプロジェクトが使っています。2025年12月には、Linux Foundation の下にある Agentic AI Foundation に寄贈されました[^4]。

## 1.2 AI の回答

主要な AI は、指示しなくても、回答を Markdown で書いて返します[^5]。

```mermaid
flowchart LR
    AI(["AI"]) --> R["回答<br/>（Markdown）"]
    R -->|"見出しや表に整形して表示"| V["Copilot Chat の画面"]
    R -->|"そのまま貼り付け"| D["Markdown の文書"]
```

図も、Mermaid（5章）のコードで返せます[^6]。

## 1.3 Markdown への変換

AI に読ませるために、今ある文書を Markdown に変換する動きがあります。

```mermaid
flowchart LR
    O["Word・Excel<br/>PowerPoint・PDF"] -->|"MarkItDown<br/>（Microsoft）"| M["Markdown"]
    W["Web ページ<br/>（HTML）"] -->|"Markdown for Agents<br/>（Cloudflare）"| M
    M --> AI(["AI"])
```

トークンは、AI が文章を処理するときの単位です。AI が一度に読める量も、利用量も、トークンで数えます。

- Microsoft は MarkItDown を公開した理由に、主要な AI が Markdown をよく理解でき、トークンも少なく済むことを挙げている[^5]
- Cloudflare は 2026年2月に Markdown for Agents を公開した[^7]

Cloudflare のブログ記事1本の場合、HTML では 16,180 トークン、Markdown では 3,150 トークンで、約80%少なくなります[^7]。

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

## 1.4 仕様書からの実装

仕様書を Markdown で書き、それをもとに AI に実装させる進め方が出てきています。

```mermaid
flowchart LR
    S["仕様書<br/>（Markdown）"] -->|"AI"| P["計画<br/>（Markdown）"] -->|"AI"| T["タスク<br/>（Markdown）"] -->|"AI"| C["コード"]
```

- GitHub が公開している「Spec Kit」は、この順に AI と開発を進めるツールキット[^8]
- 仕様書、計画、タスクのファイルは、リポジトリの中に残る[^9]

[^1]: [GitHub Copilot 用のリポジトリ カスタム命令の追加（GitHub Docs）](https://docs.github.com/ja/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
[^2]: [AGENTS.md](https://agents.md/)
[^3]: [エージェントのスキル（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/agents/about-agent-skills) ／ [Agent Skills Specification](https://agentskills.io/specification)
[^4]: [OpenAI co-founds Agentic AI Foundation, donates AGENTS.md（OpenAI）](https://openai.com/index/agentic-ai-foundation/)
[^5]: [MarkItDown（Microsoft）](https://github.com/microsoft/markitdown)
[^6]: [ダイアグラムの作成（GitHub Docs）](https://docs.github.com/ja/copilot/tutorials/copilot-chat-cookbook/communicate-effectively/creating-diagrams)
[^7]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
[^8]: [Spec Kit（GitHub）](https://github.com/github/spec-kit)
[^9]: [Examine GitHub Spec Kit Workflows and Optional Commands（Microsoft Learn）](https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-enterprise-developers/3-examine-github-spec-kit)
