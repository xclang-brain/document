# 1. 最新の AI 動向

AI を使った開発が広がり、仕様書や設計書を Markdown で書く流れが出てきています。

## 1.1 コーディングエージェントの普及

Stack Overflow が2026年に行った開発者調査（有効回答 約3万件）では、開発者の多くが、仕事で AI を使っています[^1]。

<div class="stats" markdown>

| 83% | 66% |
| --- | --- |
| 仕事で AI を使っている | コーディング用の AI を使っている |

</div>

- コーディング用の AI を使う人の73%は、毎日使っている
- 過去1年に使われたコーディング用の AI は、多い順に、Claude Code（65.5%）、GitHub Copilot（58.7%）、OpenAI Codex（29.5%）
- Claude Code や Codex は、コーディングエージェントと呼ばれる。指示を受けると、自分でコードを調べ、書き換え、動かして確かめる
- GitHub Copilot も、エージェントとして動かせる。月間利用者の55%が、エージェントの機能を使っている（1年前は35%）[^2]

## 1.2 コード以外の工程

コーディングエージェントは、コードを書く以外の作業も、自分で進めます。

- GitHub Copilot のエージェントは、ソースコードの調査、計画の作成、変更、レビューの依頼までを行う[^3]
- GitHub では、レビューに出された変更（プルリクエスト）のうち、エージェントが作り始めたものが、2026年3月の17%から、9月には40%以上に増えた[^2]

開発者が AI を使っている作業は、次のとおりです[^1]。テスト、文書、レビュー、要件や計画の作成にも使われています。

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

## 1.3 仕様書と設計書

仕様書や設計書を先に書き、それをコーディングエージェントに読ませて実装させる進め方が、広がっています。仕様駆動開発と呼ばれています[^4]。

AWS の開発ツール「Kiro」は、次の3つのファイルを作り、人が確認してから、実装に進みます[^5]。

| ファイル | 書く内容 |
| --- | --- |
| `requirements.md` | 何を作るか（ユーザーストーリー、受け入れ基準） |
| `design.md` | どう作るか（アーキテクチャ、シーケンス図、エラー処理の方針） |
| `tasks.md` | どの順序で作るか（実装タスクの一覧、進み具合） |

- 公開されている GitHub のリポジトリを調べた研究では、73,030 のリポジトリに、仕様書のファイルが 470,795 件あった。その92%は、2026年に入ってから登録されたもの[^4]
- GitHub が公開している仕様駆動開発のツール「Spec Kit」には、15万以上のスター（利用者が付ける目印）が付いている[^6]
- エージェントは、文書も書く。エージェントがレビューに出した変更のうち、文書の変更が占める割合は、OpenAI Codex で 21.3% だった。人の場合は 7.8%。調べた5つのエージェントのうち4つで、人より高い[^7]

## 1.4 Markdown の役割

エージェントに読ませる仕様書や設計書は、Markdown で書きます。Kiro や Spec Kit が作る仕様書や設計書も、Markdown のファイルです[^4]。

| 理由 | 内容 |
| --- | --- |
| AI がよく理解できる | 主要な AI は Markdown をよく理解し、指示しなくても、回答を Markdown で書く[^8] |
| 少ない量で読める | 同じ内容でも、Markdown のほうが、AI が読む量（トークン）が少ない |
| 変換がいらない | Word や Excel の文書は、Markdown に変換してから AI に渡す。変換ツール（Microsoft の MarkItDown）はあるが、AI に読ませるための変換で、元の見た目を再現するものではない[^8] |

トークンは、AI が文章を処理するときの単位です。AI が一度に読める量には、トークンの上限があります。Cloudflare のブログ記事1本を、Web ページの形式（HTML）と Markdown で比べると、Markdown のほうが約80%少なくなります[^9]。

<div class="bars" markdown>

| 形式 | トークン数 |
| --- | --- |
| HTML | <meter value="16180" max="16180"></meter> 16,180 |
| Markdown | <meter value="3150" max="16180"></meter> 3,150 |

</div>

仕様書や設計書を最初から Markdown で書いておけば、変換せずに、エージェントに読ませることも、書き換えさせることもできます。

[^1]: [AI 2026（Stack Overflow Developer Survey）](https://survey.stackoverflow.co/2026/ai)
[^2]: [Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents（The GitHub Blog）](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
[^3]: [GitHub Copilot エージェントについて（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents)
[^4]: [Spec-Driven Development as Prescribed and as Practiced（arXiv）](https://arxiv.org/abs/2608.25202)
[^5]: [進化し続ける Kiro の仕様駆動開発を一度立ち止まって整理する（AWS builders.flash）](https://aws.amazon.com/jp/builders-flash/202606/organize-kiro-sdd-evolution/)
[^6]: [Spec Kit（GitHub）](https://github.com/github/spec-kit)
[^7]: [The Rise of AI Teammates in Software Engineering (SE) 3.0（arXiv）](https://arxiv.org/abs/2507.15003)
[^8]: [MarkItDown（Microsoft）](https://github.com/microsoft/markitdown)
[^9]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
