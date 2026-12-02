# 1. 最新の AI 動向

ソフトウェア開発は、AI が人を補助する段階から、AI が主体になって進める「AI 駆動開発」に移りつつある。AI 駆動開発では、仕様書や設計書も AI が作成する。その形式として広がっているのが Markdown である。

## 1.1 AI 駆動開発

AI 駆動開発は、AI エージェント（指示を受けて、自律的に作業を進める AI）が開発作業の主体になり、人が方針の決定と成果物の確認を担う進め方である[^1][^2]。

| | これまで | AI 駆動開発 |
| --- | --- | --- |
| 作業の主体 | 人。AI は、コード補完や質問への回答で補助する | AI エージェント。計画から実装、検証までを自律的に進める |
| 人の役割 | 自分で作業する | 方針を決め、AI の成果物を確認して判断する |
| AI を使う範囲 | コーディングが中心 | 要件定義からテストまでの全工程 |

- GitHub（ソースコードを共有する Web サービス）は2026年10月に、開発者の役割を「方針を決め、判断し、出荷するものに責任を持つ」こと、AI エージェントの役割を「変更を実装し、検証する」ことと説明した[^3]
- GitHub 上でレビューに出された変更のうち、AI エージェントが下書きを作成したものは、2026年3月には17%だったが、9月には40%を超えた[^4]
- 人による確認は続いている。2026年11月に公表された調査（米国と欧州のエンジニアと管理者 377人）では、82%が、AI が生成したコードの大半またはすべてを、取り込む前に人が確認していると答えた[^5]

## 1.2 全工程への広がり

AI 駆動開発では、コーディングだけでなく、要件定義、設計、テストも AI エージェントが進める。

- AWS は、AI 駆動開発の進め方を「AI-DLC（AI 駆動開発ライフサイクル）」として公開している。開発の開始から運用までを5つのフェーズに分け、AI が各フェーズの作業を進め、人が承認してから次に進む[^1]
- SCSK は2026年11月に、要件定義から設計、実装、テストまでの全工程を AI エージェントで支援する「AI 駆動開発ワークフロー」の導入を発表した。2026年度末までに、エンジニア4,000名に教育を行う[^2]

開発者への調査でも、AI はコーディング以外の作業に使われている。次の表は、Stack Overflow の2026年の開発者調査で、AI をどの作業に使っているかを聞いた結果である（回答者 約12,500人。主な作業を抜粋）[^6]。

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

この調査は、Stack Overflow（プログラミングの Q&A サイト）が、利用者を対象に毎年行っている。2026年は、6月から8月に169か国の 30,903人が回答した。回答者の76%は、コードを書くことを主な仕事にしている。職種はフルスタックとバックエンドが多く、組み込みは3%である[^7]。

## 1.3 仕様書と設計書

AI 駆動開発では、仕様書や設計書も AI エージェントが作成し、人が確認する。確認した仕様書や設計書をもとに、AI エージェントが実装する。この進め方を「仕様駆動開発」と呼ぶ[^8]。

AWS の開発ツール「Kiro」は、実装に入る前に、次の3つのファイルを作成する[^9]。

| ファイル | 内容 |
| --- | --- |
| `requirements.md` | 何を作るか（要件、受け入れ基準） |
| `design.md` | どう作るか（アーキテクチャ、シーケンス図、エラー処理の方針） |
| `tasks.md` | どの順序で作るか（実装タスクの一覧、進捗） |

- SCSK の AI 駆動開発ワークフローでは、AI エージェントが、前の工程の成果物を次の工程に引き継ぎながら、工程をまたいで作業を進める[^2]
- GitHub が公開している仕様駆動開発用のツール「Spec Kit」は、スター（利用者による評価）の数が15万を超えている[^10]

## 1.4 Markdown の広がり

AI エージェントが作成する仕様書や設計書は、Markdown で書くのが一般的である[^8]。Kiro や Spec Kit が作成するファイルも Markdown である。

- GitHub の公開リポジトリを対象にした研究では、73,030 件のリポジトリから、Markdown で書かれた仕様書ファイルが 470,795 件見つかった。その92%は、2026年1月から7月までに追加されたもの[^8]
- 既存の文書を Markdown に変換して AI に渡す動きもある。Microsoft は、Word、Excel、PowerPoint、PDF を Markdown に変換するツール「MarkItDown」を公開している[^11]

Markdown が AI 駆動開発に向いている理由は、3章で説明する。

[^1]: [AI 駆動開発ライフサイクル：ソフトウェアエンジニアリングの再構築（AWS ブログ）](https://aws.amazon.com/jp/blogs/news/ai-driven-development-life-cycle/) ／ [AI-DLC Workflows（awslabs）](https://github.com/awslabs/aidlc-workflows)
[^2]: [システム開発・保守の全工程をカバーする「AI駆動開発ワークフロー」の導入開始（SCSK、2026年11月30日）](https://www.scsk.jp/news/2026/press/product/20261130.html)
[^3]: [GitHub Universe 2026: Evolving every layer of the stack（The GitHub Blog）](https://github.blog/news-insights/company-news/github-universe-2026-evolving-every-layer-of-the-stack/)
[^4]: [Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents（The GitHub Blog）](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
[^5]: [Nearly half of surveyed engineers and leaders say the AI agents that write their code also review it（VentureBeat、2026年11月24日）](https://venturebeat.com/technology/nearly-half-of-surveyed-engineers-and-leaders-say-the-ai-agents-that-write-their-code-also-review-it)
[^6]: [AI data 2026（Stack Overflow Developer Survey）](https://survey.stackoverflow.co/2026/ai/data)
[^7]: [Methodology 2026](https://survey.stackoverflow.co/2026/methodology) ／ [Work data 2026（Stack Overflow Developer Survey）](https://survey.stackoverflow.co/2026/work/data)
[^8]: [Spec-Driven Development as Prescribed and as Practiced（arXiv）](https://arxiv.org/abs/2608.25202)
[^9]: [Specs（Kiro Docs）](https://kiro.dev/docs/specs/) ／ [進化し続ける Kiro の仕様駆動開発を一度立ち止まって整理する（AWS builders.flash）](https://aws.amazon.com/jp/builders-flash/202606/organize-kiro-sdd-evolution/)
[^10]: [Spec Kit（GitHub）](https://github.com/github/spec-kit)
[^11]: [MarkItDown（Microsoft）](https://github.com/microsoft/markitdown)
