# 1. AI 駆動開発の概要

AI 駆動開発では、AI エージェントが実装を自律的に進めるので、生成物の量が急増する。

## 1.1 AI 駆動開発

AI 駆動開発は、AI エージェントが開発作業の主体になり、人が監督する進め方である[^1]。

| | これまで | AI 駆動開発 |
| --- | --- | --- |
| 作業の主体 | **人** | **AI エージェント** |
| AI の役割 | コード補完や質問への回答で補助する | 計画から実装、検証までを自律的に進める |
| 人の役割 | 設計、実装、テストを行う | 方針を決め、工程の節目で AI の生成物を確認して承認する |

## 1.2 生成物の量

AI エージェントが作成するプルリクエストは、半年で大きく増えた。

<div class="bars bars-focus" markdown>

| 時期 | AI エージェントが最初の版を作成したプルリクエストの割合[^2] |
| --- | --- |
| 2026年3月 | <meter value="17" max="100"></meter> 17% |
| **2026年9月** | <meter value="40" max="100"></meter> **40% 超** |

</div>

<div class="supplement" markdown>

GitHub のプルリクエスト全体に占める割合。2026年9月は 1億1,000万件で、3月の約6倍である[^2]。

</div>

<div class="key-message" markdown>

人の作業は、実装から、**大量の生成物の確認と承認**に変わる。

</div>

[^1]: [AI-DLC Workflows（awslabs）](https://github.com/awslabs/aidlc-workflows) ／ [AI 駆動開発ライフサイクル：ソフトウェアエンジニアリングの再構築（AWS ブログ、2025年8月）](https://aws.amazon.com/jp/blogs/news/ai-driven-development-life-cycle/)
[^2]: [Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents（The GitHub Blog、2026年10月28日）](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
