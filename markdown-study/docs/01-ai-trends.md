# 1. 最新の AI 動向

なぜ今、仕様書や設計書を Markdown で書く動きが広がっているのか。背景には、「AI 駆動開発」への移行がある。

## 1.1 AI 駆動開発

AI 駆動開発は、AI エージェントが開発作業の主体になり、人が監督する進め方である[^1][^2]。

| | これまで | AI 駆動開発 |
| --- | --- | --- |
| 作業の主体 | **人** | **AI エージェント** |
| AI の役割 | コード補完や質問への回答で補助する | 計画から実装、検証までを自律的に進める |
| 人の役割 | 設計、実装、テストを行う | 方針を決め、工程の節目で AI の成果物を確認して承認する |
| AI を使う範囲 | コーディングが中心 | 要件定義からテストまでの全工程 |

## 1.2 全工程への広がり

AI を使う範囲は、コーディングだけでなく、ドキュメントや要件の作成にも広がっている。Stack Overflow の2026年の開発者調査では、仕事で AI を使っている回答者の半数が、ドキュメントやコメントの作成に AI を使っていると答えた[^3]。

<div class="bars bars-focus" markdown>

| 作業 | AI を使っている人の割合 |
| --- | --- |
| 慣れた分野でのコード生成 | <meter value="69.3" max="100"></meter> 69.3% |
| デバッグ・リファクタリング | <meter value="63.8" max="100"></meter> 63.8% |
| テストの作成・改善 | <meter value="58.1" max="100"></meter> 58.1% |
| **ドキュメント・コメントの作成** | <meter value="51.1" max="100"></meter> **51.1%** |
| ソースコード・設計のレビュー | <meter value="40.5" max="100"></meter> 40.5% |
| **チケット・要件・計画の作成** | <meter value="27.8" max="100"></meter> **27.8%** |

</div>

要件定義からテストまでの全工程を、AI エージェントで進める取り組みも始まっている。SCSK は2026年11月に、全工程を AI エージェントで支援する「AI 駆動開発ワークフロー」の導入を発表した[^2]。

## 1.3 コンテキストエンジニアリング

どの工程でも、AI エージェントの成果物の質は、AI に渡す情報に左右される。渡す情報を選び、整理する取り組みを「コンテキストエンジニアリング」と呼ぶ[^4]。

AI エージェントは、LLM と呼ばれる大規模言語モデルを使って動作する。LLM が出力を生成するときに参照できる情報の範囲を「コンテキストウィンドウ」と呼ぶ[^5]。

- LLM が使えるのは、学習した知識と、コンテキストウィンドウにある情報だけである。開発中の製品の仕様や設計は学習していないため、コンテキストウィンドウに入れて渡す
- コンテキストウィンドウには上限がある。このため、渡す情報を選ぶ必要がある

コンテキストウィンドウに入れる情報を、コンテキストと呼ぶ。コンテキストは、次の7つの要素に分けられる[^6]。色を付けた4つは、文章で書く要素である。

<div class="rows-focus" markdown>

| 要素 | 内容 |
| --- | --- |
| **プロンプト** | 人が入力する作業の指示 |
| **ルール** | コーディング規約など、プロジェクトで常に守る決まり |
| コードベース | リポジトリにあるソースコード |
| **ドキュメント** | 仕様書、設計書 |
| **スキル** | レビューや試験など、特定の作業の手順 |
| 外部情報 | Web 検索の結果や、チケット管理などの外部のシステムから取得する情報 |
| 対話履歴 | それまでの人とのやり取りと、AI エージェントが行った作業の結果 |

</div>

ルールとスキルは、Markdown のファイルとして書く[^7]。プロンプトも、Markdown で書くことが多い。ドキュメントにあたる仕様書や設計書にも、Markdown が広がっている。

仕様書や設計書は、人が読む文書であると同時に、AI に渡すコンテキストである。

## 1.4 仕様書と設計書

AI 駆動開発では、この仕様書や設計書も AI エージェントが作成し、人が確認する。実装の前に仕様書や設計書を作成し、それをもとに AI エージェントが実装する進め方を「仕様駆動開発」と呼ぶ[^8]。

AWS の開発ツール「Kiro」は、実装に入る前に、次の3つの Markdown ファイルを作成する[^9]。

| ファイル | 役割 | 記載内容 |
| --- | --- | --- |
| `requirements.md` | 何を作るか | 要件、受け入れ基準 |
| `design.md` | どう作るか | アーキテクチャ、シーケンス図、エラー処理の方針 |
| `tasks.md` | どの順序で作るか | 実装タスクの一覧、進捗 |

GitHub が公開している仕様駆動開発用のツール「GitHub Spec Kit」は、2026年12月時点で、スターの数が15万を超えている[^10]。

## 1.5 Markdown の広がり

仕様駆動開発の仕様書や設計書は、Markdown で書くのが一般的である。GitHub の公開リポジトリを対象にした研究では、Markdown で書かれた仕様書ファイル約47万件のうち、92%が2026年1月から7月までに追加されたものだった[^8]。

<div class="key-message" markdown>

仕様書や設計書を Markdown で書く動きが広がっているのは、仕様書や設計書が **AI に渡すコンテキスト**になったからである。

</div>

[^1]: [AI-DLC Workflows（awslabs）](https://github.com/awslabs/aidlc-workflows) ／ [AI 駆動開発ライフサイクル：ソフトウェアエンジニアリングの再構築（AWS ブログ、2025年8月）](https://aws.amazon.com/jp/blogs/news/ai-driven-development-life-cycle/)
[^2]: [システム開発・保守の全工程をカバーする「AI駆動開発ワークフロー」の導入開始（SCSK、2026年11月30日）](https://www.scsk.jp/news/2026/press/product/20261130.html) ／ [発表資料（PDF）](https://www.scsk.jp/news/2026/pdf/20261130.pdf)
[^3]: [AI data 2026（Stack Overflow Developer Survey）](https://survey.stackoverflow.co/2026/ai/data)。本文の表は、AI をどの作業に使っているかを聞いた設問の結果から、主な作業を抜粋したもの。この設問には、仕事で AI を使っている回答者のうち約12,500人が回答した。Stack Overflow はプログラミングの Q&A サイトで、利用者を対象に毎年調査している。2026年は169か国の 30,903人が回答し、75%はコードを書くことを主な仕事にしている。組み込みの開発者は3%である（[Methodology 2026](https://survey.stackoverflow.co/2026/methodology)、[Work data 2026](https://survey.stackoverflow.co/2026/work/data)）
[^4]: [Set up a context engineering flow in VS Code（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agents/guides/context-engineering-guide)
[^5]: [Context windows（Claude Platform Docs）](https://platform.claude.com/docs/en/build-with-claude/context-windows)
[^6]: 松本淳太郎、サカモト『[プロフェッショナルAI駆動開発](https://gihyo.jp/book/2026/978-4-297-15788-3)』技術評論社、2026年8月（3.2「コンテキストの7要素」）
[^7]: [AGENTS.md](https://agents.md/) ／ [Specification（Agent Skills）](https://agentskills.io/specification)
[^8]: [Spec-Driven Development as Prescribed and as Practiced（arXiv）](https://arxiv.org/abs/2608.25202)。73,030 件のリポジトリから、470,795 件の仕様書ファイルが見つかった
[^9]: [Specs（Kiro Docs）](https://kiro.dev/docs/specs/) ／ [進化し続ける Kiro の仕様駆動開発を一度立ち止まって整理する（AWS builders.flash）](https://aws.amazon.com/jp/builders-flash/202606/organize-kiro-sdd-evolution/)
[^10]: [GitHub Spec Kit](https://github.com/github/spec-kit)
