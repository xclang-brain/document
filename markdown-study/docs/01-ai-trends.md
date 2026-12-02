# 1. 最新の AI 動向

AI を使った開発が広がり、仕様書や設計書を Markdown（記号で書式を表すテキスト形式。2章）で書く流れが出てきています。

## 1.1 コーディングエージェントの普及

開発者の66%が、仕事でコーディング用の AI を使っています。その73%は、毎日使っています[^1]。

<div class="stats" markdown>

| 66% | 73% |
| --- | --- |
| 仕事でコーディング用の AI を使っている開発者 | そのうち、毎日使っている人 |

</div>

コーディング用の AI には、2つの使い方があります。

| 使い方 | 内容 |
| --- | --- |
| 支援 | 人がソースコードを書くのを手伝う。入力中の補完や、チャットでの質問 |
| エージェント | 作業を任せる。AI が自分でソースコードを調べ、書き換え、動かして確かめる |

エージェントとして使える AI を、コーディングエージェントと呼びます。

- 過去1年に使われたコーディングエージェントは、多い順に、Claude Code（65.5%）、GitHub Copilot（58.7%）、OpenAI Codex（29.5%）[^1]
- GitHub Copilot では、月間利用者の55%が、エージェントの機能を使っている。1年前は35%だった[^2]

## 1.2 コーディング以外の工程

コーディングエージェントは、ソースコードを書く以外の作業も、自分で進めます。

| エージェント | ソースコードを書く以外に行うこと |
| --- | --- |
| GitHub Copilot | ソースコードの調査、計画の作成、レビューの依頼[^3] |
| Claude Code | テストの作成、リリースノートの作成、レビューの依頼[^4] |

GitHub（ソースコードを置いて共有する Web のサービス）では、レビューを依頼された変更のうち、エージェントが最初の案を作ったものが、2026年3月の17%から、9月には40%以上に増えました[^2]。

開発者が AI や AI エージェントを使っている作業は、次のとおりです[^1]。テストや文書、要件や計画の作成にも使われています。

<div class="bars" markdown>

| 作業 | 使っている人の割合 |
| --- | --- |
| ソースコードの生成 | <meter value="69.3" max="100"></meter> 69.3% |
| デバッグ、リファクタリング | <meter value="63.8" max="100"></meter> 63.8% |
| テストの作成、改善 | <meter value="58.1" max="100"></meter> 58.1% |
| 文書、コメントの作成 | <meter value="51.1" max="100"></meter> 51.1% |
| ソースコードや設計のレビュー | <meter value="40.5" max="100"></meter> 40.5% |
| チケット、要件、計画の作成 | <meter value="27.8" max="100"></meter> 27.8% |

</div>

## 1.3 仕様書と設計書

エージェントが関わる範囲は、仕様書や設計書にも広がっています。エージェントが仕様書と設計書の案を書き、人が確認し、その仕様書と設計書をもとにエージェントが実装する進め方です。仕様駆動開発と呼ばれています[^5]。

AWS の開発ツール「Kiro」は、実装の前に、次の3つのファイルを作ります[^6]。

| ファイル | 書く内容 |
| --- | --- |
| `requirements.md` | 何を作るか（要件、受け入れ基準） |
| `design.md` | どう作るか（構成、シーケンス図、エラー処理の方針） |
| `tasks.md` | どの順序で作るか（作業の一覧、進み具合） |

- 公開されている GitHub のリポジトリを調べた研究では、73,030 のリポジトリに、仕様書のファイルが 470,795 件あった。その92%は、2026年に入ってから登録されたもの[^5]
- GitHub が公開している仕様駆動開発のツール「Spec Kit」には、15万以上のスター（利用者が付ける目印）が付いている[^7]

## 1.4 Markdown の役割

エージェントが読み書きする仕様書や設計書は、Markdown のファイルです。Kiro や Spec Kit が作るファイルも、Markdown で書かれています[^5]。Markdown が使われる理由は、次のとおりです。

| 理由 | 内容 |
| --- | --- |
| エージェントがそのまま読める | Markdown はテキストなので、エージェントがそのまま読み、書き換えられる |
| AI が書く形式である | 主要な AI は、指示しなくても、回答を Markdown で書く[^8] |
| 少ない量で読める | 同じ内容でも、AI が読む量（トークン）が少なくて済む |

Web ページ1本を、元の形式（HTML）と Markdown で比べた例では、Markdown のほうが約80%少なくなっています[^9]。

<div class="bars" markdown>

| 形式 | AI が読む量（トークン数） |
| --- | --- |
| HTML | <meter value="16180" max="16180"></meter> 16,180 |
| Markdown | <meter value="3150" max="16180"></meter> 3,150 |

</div>

今ある Word や Excel の文書は、変換ツールで Markdown にしてから、エージェントに渡します。Microsoft は、そのためのツール（MarkItDown）を公開しています[^8]。これから書く仕様書や設計書は、最初から Markdown で書いておけば、変換はいりません。

[^1]: [AI 2026（Stack Overflow Developer Survey）](https://survey.stackoverflow.co/2026/ai)
[^2]: [Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents（The GitHub Blog）](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
[^3]: [GitHub Copilot エージェントについて（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents)
[^4]: [概要（Claude Code Docs）](https://code.claude.com/docs/ja/overview)
[^5]: [Spec-Driven Development as Prescribed and as Practiced（arXiv）](https://arxiv.org/abs/2608.25202)
[^6]: [進化し続ける Kiro の仕様駆動開発を一度立ち止まって整理する（AWS builders.flash）](https://aws.amazon.com/jp/builders-flash/202606/organize-kiro-sdd-evolution/)
[^7]: [Spec Kit（GitHub）](https://github.com/github/spec-kit)
[^8]: [MarkItDown（Microsoft）](https://github.com/microsoft/markitdown)
[^9]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
