# 1. 最新の AI 動向

AI を活用した開発が広がるなかで、仕様書や設計書を Markdown で書く動きが出てきている。Markdown は、記号で書式を表すテキスト形式である（2章）。

## 1.1 コーディングエージェントの普及

Stack Overflow の2026年の開発者調査では、業務での AI の利用を聞いた質問（回答者 約17,500人、複数回答）で、66%がコーディング用の AI を使っていると答えた。そのうち73%は毎日使っている[^1]。

<div class="stats" markdown>

| 66% | 73% |
| --- | --- |
| 業務でコーディング用の AI を使っている人 | そのうち毎日使っている人 |

</div>

この調査の概要は、次のとおり[^2]。

| 項目 | 内容 |
| --- | --- |
| 実施者 | Stack Overflow（プログラミングの Q&A サイト）。毎年実施している |
| 回答者 | 169か国の 30,903人（質問によって回答者数は異なる）。Stack Overflow のサイトやメールで募集した利用者 |
| 回答者の仕事 | 76%が、コードを書くことを主な仕事にしている。職種はフルスタック（27%）とバックエンド（14%）が多く、組み込みは3% |

コーディング用の AI の使い方は、大きく2つに分かれる。

| 使い方 | 説明 |
| --- | --- |
| 支援として使う | 人がソースコードを書き、AI が補助する。コード補完、チャットでの質問への回答など |
| エージェントとして使う | 作業そのものを AI に任せる。ソースコードの修正から動作確認までを AI が自律的に行う |

エージェントとして使う AI を、コーディングエージェントと呼ぶ（以下、エージェント）。

- 同じ調査で、この1年に使った製品を聞いた質問（回答者 約12,300人、複数回答）では、多い順に Claude Code（65.5%）、GitHub Copilot（58.7%）、OpenAI Codex（29.5%）[^1]
- GitHub Copilot では、月間利用者の55%がエージェント機能を使っている（1年前は35%）[^3]

## 1.2 コーディング以外の工程

エージェントに任せる作業は、コーディングだけではなくなっている。調査、計画、テストの作成、レビューの依頼まで、エージェントが自律的に行う[^4]。

GitHub は、ソースコードを共有するための Web サービスである。GitHub 上でレビューに出された変更のうち、エージェントが下書きを作成したものは、2026年3月には17%だったが、9月には40%を超えた[^3]。

次の表は、1.1 の Stack Overflow の調査で、AI をどの作業に使っているかを聞いた結果である（回答者 約12,500人。主な作業を抜粋）[^1]。コーディングだけでなく、テスト、ドキュメントの作成、レビュー、要件や計画の作成にも使われている。

<div class="bars" markdown>

| 作業 | AI を使っている人の割合 |
| --- | --- |
| 慣れた分野でのコード生成 | <meter value="69.3" max="100"></meter> 69.3% |
| デバッグ・リファクタリング | <meter value="63.8" max="100"></meter> 63.8% |
| テストの作成・改善 | <meter value="58.1" max="100"></meter> 58.1% |
| ドキュメント・コメントの作成 | <meter value="51.1" max="100"></meter> 51.1% |
| ソースコード・設計のレビュー | <meter value="40.5" max="100"></meter> 40.5% |
| チケット・要件・計画の作成 | <meter value="27.8" max="100"></meter> 27.8% |

</div>

## 1.3 仕様書と設計書

エージェントの活用は、仕様書や設計書の作成にも広がっている。実装の前に仕様書や設計書を作成し、その内容に沿ってエージェントが実装する進め方を「仕様駆動開発」と呼ぶ[^5]。

AWS の開発ツール「Kiro」では、仕様書や設計書の下書きもエージェントが作成し、人がレビューする。実装に入る前に作成するのは、次の3つのファイルである[^6]。

| ファイル | 内容 |
| --- | --- |
| `requirements.md` | 何を作るか（要件、受け入れ基準） |
| `design.md` | どう作るか（アーキテクチャ、シーケンス図、エラー処理の方針） |
| `tasks.md` | どの順序で作るか（実装タスクの一覧、進捗） |

GitHub が公開している仕様駆動開発用のツール「Spec Kit」は、スター（利用者による評価）の数が15万を超えている[^7]。

## 1.4 Markdown の広がり

仕様駆動開発で使う仕様書や設計書は、Markdown で書くのが一般的である[^5]。Kiro や Spec Kit が作成するファイルも Markdown である。

- GitHub の公開リポジトリを対象にした研究では、73,030 件のリポジトリから、Markdown で書かれた仕様書ファイルが 470,795 件見つかった。その92%は、2026年1月から7月までに追加されたもの[^5]
- 既存の文書を Markdown に変換して AI に渡す動きもある。Microsoft は、Word、Excel、PowerPoint、PDF を Markdown に変換するツール「MarkItDown」を公開している[^8]

Markdown が AI を使った開発に向いている理由は、3章で説明する。

[^1]: [AI data 2026（Stack Overflow Developer Survey）](https://survey.stackoverflow.co/2026/ai/data)
[^2]: [Methodology 2026](https://survey.stackoverflow.co/2026/methodology) ／ [Work data 2026（Stack Overflow Developer Survey）](https://survey.stackoverflow.co/2026/work/data)
[^3]: [Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents（The GitHub Blog）](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
[^4]: [GitHub Copilot エージェントについて（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents) ／ [概要（Claude Code Docs）](https://code.claude.com/docs/ja/overview)
[^5]: [Spec-Driven Development as Prescribed and as Practiced（arXiv）](https://arxiv.org/abs/2608.25202)
[^6]: [進化し続ける Kiro の仕様駆動開発を一度立ち止まって整理する（AWS builders.flash）](https://aws.amazon.com/jp/builders-flash/202606/organize-kiro-sdd-evolution/)
[^7]: [Spec Kit（GitHub）](https://github.com/github/spec-kit)
[^8]: [MarkItDown（Microsoft）](https://github.com/microsoft/markitdown)
