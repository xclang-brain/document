# 1. 最新の AI 動向

AI を活用した開発が広がるなかで、仕様書や設計書を Markdown で書く動きが出てきています。Markdown は、記号で書式を表すテキスト形式です（2章）。

## 1.1 コーディングエージェントの普及

Stack Overflow が2026年に実施した開発者調査（回答者 約17,000人）では、66%が業務でコーディング用の AI を使っており、そのうち73%は毎日使っています[^1]。

<div class="stats" markdown>

| 66% | 73% |
| --- | --- |
| 業務でコーディング用の AI を使っている人 | そのうち毎日使っている人 |

</div>

コーディング用の AI の使い方は、大きく2つに分かれます。

| 使い方 | 説明 |
| --- | --- |
| 支援として使う | 人がソースコードを書き、AI が補助する。コード補完、チャットでの質問への回答など |
| エージェントとして使う | 作業そのものを AI に任せる。ソースコードの修正から動作確認までを AI が自律的に行う |

エージェントとして使う AI を、コーディングエージェントと呼びます（以下、エージェント）。

- 同じ調査で、この1年に使った製品を聞いた質問（回答者 約12,300人、複数回答）では、多い順に Claude Code（65.5%）、GitHub Copilot（58.7%）、OpenAI Codex（29.5%）[^1]
- GitHub Copilot では、月間利用者の55%がエージェント機能を使っている（1年前は35%）[^2]

## 1.2 コーディング以外の工程

エージェントには、コーディングの前後の作業も任せられます。たとえば、調査、テストの作成、レビューの依頼です。

| エージェント | コーディング以外の作業の例（公式ドキュメントから） |
| --- | --- |
| GitHub Copilot | ソースコードの調査、計画の作成、レビューの依頼[^3] |
| Claude Code | テストの作成、リリースノートの作成、レビューの依頼[^4] |

GitHub は、ソースコードを共有するための Web サービスです。GitHub 上でレビューに出された変更のうち、エージェントが下書きを作成したものは、2026年3月には17%でしたが、9月には40%を超えました[^2]。

次の表は、1.1 の Stack Overflow の調査で、AI をどの作業に使っているかを聞いた結果です（回答者 約12,500人。主な作業を抜粋）[^1]。コーディングだけでなく、テスト、ドキュメントの作成、レビュー、要件や計画の作成にも使われています。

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

エージェントの活用は、仕様書や設計書の作成にも広がっています。実装の前に仕様書や設計書を作成し、その内容に沿ってエージェントが実装する進め方を「仕様駆動開発」と呼びます[^5]。

AWS の開発ツール「Kiro」では、仕様書や設計書の下書きもエージェントが作成し、人がレビューします。実装に入る前に作成するのは、次の3つのファイルです[^6]。

| ファイル | 内容 |
| --- | --- |
| `requirements.md` | 何を作るか（要件、受け入れ基準） |
| `design.md` | どう作るか（アーキテクチャ、シーケンス図、エラー処理の方針） |
| `tasks.md` | どの順序で作るか（実装タスクの一覧、進捗） |

- GitHub の公開リポジトリを対象にした研究では、73,030 件のリポジトリから 470,795 件の仕様書ファイルが見つかった。その92%は、2026年1月から7月までに追加されたもの[^5]
- GitHub が公開している仕様駆動開発用のツール「Spec Kit」は、スター（利用者による評価）の数が15万を超えている[^7]

## 1.4 Markdown を使う理由

こうした仕様書や設計書は、Markdown で書くのが一般的です[^5]。Kiro や Spec Kit が作成するファイルも Markdown です。主な理由は、次の3つです。

| 理由 | 説明 |
| --- | --- |
| そのまま読み書きできる | テキスト形式なので、エージェントが直接読み取り、書き換えられる |
| AI の出力形式でもある | 主要な AI は、指示がなくても、回答を Markdown で出力することが多い[^8] |
| データ量が少ない | HTML などに比べて書式の記述が少なく、AI が処理するデータ量（トークン数）を抑えられる |

トークンは、AI が文章を処理するときの単位です。ある Web ページを、HTML のままの場合と Markdown に変換した場合とで比べた例では、Markdown のほうがトークン数が約80%少なくなりました[^9]。

<div class="bars" markdown>

| 形式 | トークン数 |
| --- | --- |
| HTML | <meter value="16180" max="16180"></meter> 16,180 |
| Markdown | <meter value="3150" max="16180"></meter> 3,150 |

</div>

既存の Word や Excel の文書をエージェントに読ませるときは、Markdown に変換して渡す方法があります。Microsoft は、この変換を行うツール「MarkItDown」を公開しています[^8]。これから作る仕様書や設計書は、最初から Markdown で書いておけば変換の手間がかかりません。

[^1]: [AI data 2026（Stack Overflow Developer Survey）](https://survey.stackoverflow.co/2026/ai/data)
[^2]: [Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents（The GitHub Blog）](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
[^3]: [GitHub Copilot エージェントについて（GitHub Docs）](https://docs.github.com/ja/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents)
[^4]: [概要（Claude Code Docs）](https://code.claude.com/docs/ja/overview)
[^5]: [Spec-Driven Development as Prescribed and as Practiced（arXiv）](https://arxiv.org/abs/2608.25202)
[^6]: [進化し続ける Kiro の仕様駆動開発を一度立ち止まって整理する（AWS builders.flash）](https://aws.amazon.com/jp/builders-flash/202606/organize-kiro-sdd-evolution/)
[^7]: [Spec Kit（GitHub）](https://github.com/github/spec-kit)
[^8]: [MarkItDown（Microsoft）](https://github.com/microsoft/markitdown)
[^9]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
