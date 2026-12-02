# 1. 最新の AI 動向

AI を活用した開発が広がるなかで、仕様書や設計書を Markdown で書く動きが出てきています。Markdown は、記号で書式を表すテキスト形式です（2章）。

## 1.1 コーディングエージェントの普及

Stack Overflow が2026年に実施した開発者調査（回答者 約1万7千人）では、66%が業務でコーディング用の AI を使っており、そのうち73%は毎日使っています[^1]。

<div class="stats" markdown>

| 66% | 73% |
| --- | --- |
| 業務でコーディング用の AI を使っている人 | そのうち毎日使っている人 |

</div>

コーディング用の AI の使い方は、大きく2つに分かれます。

| 使い方 | 内容 |
| --- | --- |
| 支援 | 人がソースコードを書くのを補助する。コード補完やチャットでの質問対応 |
| エージェント | 作業そのものを任せる。AI がソースコードの調査、修正、動作確認までを自律的に行う |

エージェントとして動く AI は、コーディングエージェントと呼ばれます。

- コーディング用の AI を使った人のうち、この1年で利用が多かったのは、Claude Code（65.5%）、GitHub Copilot（58.7%）、OpenAI Codex（29.5%）の順（複数回答）[^1]
- GitHub Copilot では、月間利用者の55%がエージェント機能を使っている（1年前は35%）[^2]

## 1.2 コーディング以外の工程

コーディングエージェントが担うのは、コーディングだけではありません。調査やテスト、レビューの依頼といった前後の工程も自律的にこなします。

| エージェント | コーディング以外に行う作業 |
| --- | --- |
| GitHub Copilot | ソースコードの調査、計画の作成、レビューの依頼[^3] |
| Claude Code | テストの作成、リリースノートの作成、レビューの依頼[^4] |

GitHub は、ソースコードを共有するための Web サービスです。GitHub 上でレビューに出された変更のうち、エージェントが最初の案を作成したものの割合は、2026年3月の17%から9月には40%超まで増えました[^2]。

次の表は、同じ調査で、AI を使っている作業を聞いた結果です（回答者 約1万2500人。主な作業を抜粋）[^1]。コーディングだけでなく、テスト、ドキュメントの作成、レビュー、要件や計画の作成にも使われています。

<div class="bars" markdown>

| 作業 | AI を使っている人の割合 |
| --- | --- |
| 慣れた分野でのコード生成 | <meter value="69.3" max="100"></meter> 69.3% |
| デバッグ、リファクタリング | <meter value="63.8" max="100"></meter> 63.8% |
| テストの作成・改善 | <meter value="58.1" max="100"></meter> 58.1% |
| ドキュメントやコメントの作成 | <meter value="51.1" max="100"></meter> 51.1% |
| ソースコードや設計のレビュー | <meter value="40.5" max="100"></meter> 40.5% |
| チケット、要件、計画の作成 | <meter value="27.8" max="100"></meter> 27.8% |

</div>

## 1.3 仕様書と設計書

エージェントの活用は、仕様書や設計書の作成にも広がっています。エージェントが仕様書と設計書の案を作り、人がレビューしたうえで、その内容に沿ってエージェントが実装するという進め方です。この進め方は「仕様駆動開発」と呼ばれています[^5]。

たとえば AWS の開発ツール「Kiro」は、実装に入る前に次の3つのファイルを作成します[^6]。

| ファイル | 内容 |
| --- | --- |
| `requirements.md` | 何を作るか（要件、受け入れ基準） |
| `design.md` | どう作るか（アーキテクチャ、シーケンス図、エラー処理の方針） |
| `tasks.md` | どの順序で作るか（実装タスクの一覧、進捗） |

- GitHub の公開リポジトリを対象にした研究では、73,030 のリポジトリから 470,795 件の仕様書ファイルが見つかった。その92%は、2026年に入ってから（7月まで）に追加されたもの[^5]
- GitHub が公開している仕様駆動開発用のツール「Spec Kit」は、15万以上のスター（利用者による評価）を集めている[^7]

## 1.4 Markdown の役割

こうした仕様書や設計書は、Markdown で書くのが一般的です[^5]。Kiro や Spec Kit が作成するファイルも Markdown です。Markdown が使われる理由は、主に3つあります。

| 理由 | 内容 |
| --- | --- |
| エージェントがそのまま扱える | テキスト形式なので、エージェントが直接読み取り、書き換えられる |
| AI の出力形式でもある | 主要な AI は、指示がなくても回答を Markdown で出力する[^8] |
| データ量が少ない | HTML などに比べて書式の記述が少なく、AI が処理するデータ量（トークン数）を抑えられる |

トークンは、AI が文章を処理するときの単位です。ある Web ページを、HTML のままの場合と Markdown に変換した場合とで比べた例では、Markdown のほうがトークン数が約80%少なくなりました[^9]。

<div class="bars" markdown>

| 形式 | トークン数 |
| --- | --- |
| HTML | <meter value="16180" max="16180"></meter> 16,180 |
| Markdown | <meter value="3150" max="16180"></meter> 3,150 |

</div>

既存の Word や Excel の文書をエージェントに読ませるときは、Markdown に変換して渡す方法があります。Microsoft も、そのための変換ツール「MarkItDown」を公開しています[^8]。これから作る仕様書や設計書は、最初から Markdown で書いておけば変換の手間がかかりません。

[^1]: [AI data 2026（Stack Overflow Developer Survey）](https://survey.stackoverflow.co/2026/ai/data)
[^2]: [Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents（The GitHub Blog）](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
[^3]: [GitHub Copilot エージェントについて（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents)
[^4]: [概要（Claude Code Docs）](https://code.claude.com/docs/ja/overview)
[^5]: [Spec-Driven Development as Prescribed and as Practiced（arXiv）](https://arxiv.org/abs/2608.25202)
[^6]: [進化し続ける Kiro の仕様駆動開発を一度立ち止まって整理する（AWS builders.flash）](https://aws.amazon.com/jp/builders-flash/202606/organize-kiro-sdd-evolution/)
[^7]: [Spec Kit（GitHub）](https://github.com/github/spec-kit)
[^8]: [MarkItDown（Microsoft）](https://github.com/microsoft/markitdown)
[^9]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
