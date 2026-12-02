# 1. 最新の AI 動向

AI を使った開発が広がり、AI はコードだけでなく、文書も読み書きするようになりました。その文書に使われているのが Markdown です。

## 1.1 コーディングエージェントの普及

開発者の多くが、仕事で AI を使っています。中心になっているのは、Claude Code、GitHub Copilot、Codex などのコーディングエージェントです。コーディングエージェントは、指示を受けると、自分でコードを調べ、書き換え、動かして確かめる AI のツールです。

<div class="stats" markdown>

| 83% | 66% | 73% |
| --- | --- | --- |
| 仕事で AI を使っている | コーディング用の AI を使っている | そのうち、毎日使っている |

</div>

Stack Overflow が2026年に行った開発者調査（有効回答 約3万件）の結果です[^1]。同じ調査で、過去1年に使われたコーディングエージェントは次のとおりです。

<div class="bars" markdown>

| コーディングエージェント | 使った人の割合 |
| --- | --- |
| Claude Code | <meter value="65.5" max="100"></meter> 65.5% |
| GitHub Copilot | <meter value="58.7" max="100"></meter> 58.7% |
| OpenAI Codex | <meter value="29.5" max="100"></meter> 29.5% |
| Cursor | <meter value="25.5" max="100"></meter> 25.5% |

</div>

## 1.2 コード以外の工程

コーディングエージェントは、コードを書くだけでなく、調査、計画、テスト、プルリクエストの作成までを、自分で進めます。

- GitHub Copilot のエージェントは、リポジトリを調査し、計画を作り、ブランチで変更して、レビュー用のプルリクエストを開く[^3]
- GitHub では、2026年9月のプルリクエストの40%以上が、エージェントの作った最初の案から始まっている。同じ年の3月は17%だった[^2]

開発者が AI を使っている作業は、次のとおりです[^1]。コードを書く以外の作業にも使われています。

<div class="bars" markdown>

| 作業 | AI を使っている人の割合 |
| --- | --- |
| コードの生成 | <meter value="69.3" max="100"></meter> 69.3% |
| デバッグ、リファクタリング | <meter value="63.8" max="100"></meter> 63.8% |
| テストの作成、改善 | <meter value="58.1" max="100"></meter> 58.1% |
| 文書、コメントの作成 | <meter value="51.1" max="100"></meter> 51.1% |
| コードや設計のレビュー | <meter value="40.5" max="100"></meter> 40.5% |
| チケット、要件、計画の作成 | <meter value="27.8" max="100"></meter> 27.8% |

</div>

## 1.3 エージェントと文書

コーディングエージェントは、文書を読んでから作業し、文書も書きます。

### 読む文書

エージェントは、作業の前に、プロジェクトに置かれた指示ファイルを読みます。指示ファイルには、ビルドの方法やコーディング規約など、エージェントに守らせたいルールを書きます。

| エージェント | 指示ファイル |
| --- | --- |
| Claude Code | `CLAUDE.md`[^4] |
| Codex | `AGENTS.md`[^5] |
| GitHub Copilot | `.github/copilot-instructions.md`、`AGENTS.md`[^6] |

- `AGENTS.md` は、6万以上のオープンソースプロジェクトが使っている[^7]
- 1,925 のリポジトリにある指示ファイル 2,303 件を調べた研究では、テストの手順（75.9%）、実装の詳細（70.8%）、アーキテクチャ（68.1%）がよく書かれていた[^8]
- 仕様書を先に書き、それをもとにエージェントに実装させる進め方もある。GitHub の「Spec Kit」は、そのためのツールキット[^9]

### 書く文書

エージェントは、文書の作成や更新も行います。人気のあるリポジトリのプルリクエストを調べた2025年の研究では、文書の変更が占める割合は、5つのエージェントのうち4つで、人より高くなっています[^10]。

<div class="bars" markdown>

| プルリクエストの作成者 | 文書の変更が占める割合 |
| --- | --- |
| OpenAI Codex | <meter value="21.3" max="25"></meter> 21.3% |
| Claude Code | <meter value="13.9" max="25"></meter> 13.9% |
| Devin | <meter value="12.0" max="25"></meter> 12.0% |
| GitHub Copilot | <meter value="9.8" max="25"></meter> 9.8% |
| Cursor | <meter value="6.9" max="25"></meter> 6.9% |
| 人 | <meter value="7.8" max="25"></meter> 7.8% |

</div>

## 1.4 Markdown の役割

エージェントが読み書きする文書は、Markdown で書かれています。指示ファイル（`AGENTS.md`）の例です。

```markdown
# AGENTS.md

## ビルド

- `make all` でビルドする
- 警告が出たら、エラーと同じように直す

## コーディング規約

- 関数名はモジュール名から始める（例：`uart_send`）
- 動的メモリ確保は使わない
```

- 指示ファイルは Markdown で書く。Claude Code の公式ドキュメントは、`CLAUDE.md` を「Claude に永続的な指示を与えるマークダウンファイル」と説明している[^4]
- 主要な AI は、指示しなくても、回答を Markdown で書いて返す[^11]
- Word、Excel、PowerPoint、PDF を Markdown に変換して AI に渡すツール（MarkItDown）を、Microsoft が公開している[^11]

Markdown は、AI が少ないトークンで読めます。トークンは、AI が文章を処理するときの単位で、AI が一度に読める量も、利用量も、トークンで数えます。Cloudflare のブログ記事1本の場合、Markdown にすると約80%少なくなります[^12]。

<div class="bars" markdown>

| 形式 | トークン数 |
| --- | --- |
| HTML | <meter value="16180" max="16180"></meter> 16,180 |
| Markdown | <meter value="3150" max="16180"></meter> 3,150 |

</div>

最初から Markdown で書いた文書は、変換せずにエージェントに渡せます。

[^1]: [AI 2026（Stack Overflow Developer Survey）](https://survey.stackoverflow.co/2026/ai)
[^2]: [Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents（The GitHub Blog）](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
[^3]: [GitHub Copilot エージェントについて（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents)
[^4]: [Claude があなたのプロジェクトを記憶する方法（Claude Code Docs）](https://code.claude.com/docs/ja/memory)
[^5]: [Custom instructions with AGENTS.md（OpenAI）](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
[^6]: [GitHub Copilot 用のリポジトリ カスタム命令の追加（GitHub Docs）](https://docs.github.com/ja/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
[^7]: [AGENTS.md](https://agents.md/)
[^8]: [Agent READMEs: An Empirical Study of Context Files for Agentic Coding（arXiv）](https://arxiv.org/abs/2511.12884)
[^9]: [Spec Kit（GitHub）](https://github.com/github/spec-kit)
[^10]: [The Rise of AI Teammates in Software Engineering (SE) 3.0（arXiv）](https://arxiv.org/abs/2507.15003)
[^11]: [MarkItDown（Microsoft）](https://github.com/microsoft/markitdown)
[^12]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
