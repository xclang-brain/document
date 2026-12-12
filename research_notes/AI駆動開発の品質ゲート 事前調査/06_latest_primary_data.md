# 最新の一次データと公式見解（2026-12-12 時点。01 の未確認項目の補完）

注記：WebFetch は小型モデルによる要約を返すため、「引用」は取得ツールが原文として返した文字列である。重要な数値を資料に使う前に、ブラウザで原文を確認すること。

## 1. Stack Overflow Developer Survey 2026（AI のページ）

### Takeaway
2026年版のページには、AI の出力の正確さへの信頼の割合、検証・修正にかかる時間、2025年との比較、全体の回答者数、設問の文はない。確認できたのは、「簡単に検証できるときだけ信頼」48%、エージェントの利用率、テスト作成の利用率 58%。

### Cited Findings
- 「when they can easily validate the answers」に AI を信頼するのは 48%。重要でない作業の大半まで信頼を広げるのは 16%。AI への好意的な見方は否定的な見方の「almost 3 to 1」。原文（取得結果）："When asked when it's acceptable to trust AI, 48% indicate they trust AI when they can easily validate the answers" — [Stack Overflow Developer Survey 2026 — AI](https://survey.stackoverflow.co/2026/ai)（発行元：Stack Overflow、組織。公表日はページに記載なし）
- 「Coding assistants and agents have pulled ahead as the dominant use case for AI (66%)」。「The overwhelming majority of respondents now use coding assistants and agents daily (73%)」。「Of the over 70% of respondents who use AI daily, 31% use it over four hours per day.」「Claude Code (66%) and GitHub Copilot (59%) are the leaders for coding agents.」 — 同上
- AI を使う作業：テストの作成・改善（Writing or improving tests）58%（58.1% との記載も）、デバッグ・トラブルシューティング・リファクタリング 64%、親しんだコードに AI を使う 67%、デバッグ・リファクタリング 61%。コードレビューはパーセントの記載なし（PR のレビューに「meaningful」な AI 利用がある、という記述のみ）。 — 同上
- 設問ごとの回答者数（base）：10,926（毎日の利用）、13,144（ツールの乗り換え）、12,547（作業）、13,857（AI を避ける理由）。複数回答かどうかの記載は確認できず。 — 同上

### Inferences
- 2025年の「信頼 40%→29%」「66%が almost-right のコードの修正に時間」（01 に記載）は 2025年版で、2026年版に同じ設問の結果は見つからなかった。2026年版との比較として書けない。

### Gaps
- 正確さへの信頼・不信の割合、検証・修正の時間、2025年との比較、全体の回答者数、設問の文：AI のページにはなかった。survey.stackoverflow.co/2026/ai 以外のサブページ（data など）は今回取得していない。
- 公表日：ページに記載なし。二次情報（The Register、2026-10-10）は01で取得不可。

## 2. GitHub Octoverse 2026

### Takeaway
GitHub 公式ブログ（2026-10-28）に、エージェントが始めた PR は 2026年9月に PR 全体の 40% 超（3月は 17%）、マージされた PR は 13億件という数値がある。レビュー件数の記載はなく、AI を使ったコードレビューの利用が前年比 90% 超で伸びたという数値のみ。

### Cited Findings
- 公表 2026-10-28（2026-11-06 に OSS の順位の算出方法の説明を修正）。著者「GitHub Staff」（組織）。題名「Octoverse: Commits, pushes reach new highs in 2026 as developers build with agents」。 — [The GitHub Blog](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)（最終 URL が github.blog か blog.github.com かは未確認）
- 「By September 2026, more than 40% of pull requests on GitHub started with an agent's first draft, up from 17% in March.」9月だけで 1.1億件、3月の約6倍。 — 同上
- 「Merged pull requests more than tripled to 1.3 billion over the same period」（1日約350万件）。PR の総数の記載なし。 — 同上
- 「Usage of AI-assisted code review and GitHub Advanced Security both grew more than 90% year over year.」レビュー件数の絶対値の記載なし。 — 同上
- Octoverse の年は 2025-10-01〜2026-09-30。エージェント起点 PR の定義は「GitHub が検出できるコーディングエージェントの初稿」で、検出できない分は含まず、40% は下限という趣旨（検索ツールの要約。ページの該当文は未確認）。 — 同上
- 二次情報の数値（エージェント起点の PR のマージ率 83% か 90%、複数ファイル変更 87% 対 79%）は、出典によって食い違い、確認できなかった。

### Gaps
- PR 総数、エージェント作成 PR の2週間以内のマージ率、レビュー時間：一次情報で確認できず。
- 取得は別ドメイン（blog.github.com）経由。

## 3. DORA の2026年版レポート

### Takeaway
2026年版は見つからなかった。dora.dev の研究ページの最新は2025年版（AI の amplifier）。

### Cited Findings
- 研究ページの最新は「2025」。2026年のレポートの記載なし。「ROI of AI-assisted Software Development」の報告書は公表日不明。 — [dora.dev/research](https://dora.dev/research/)
- 検索でも2026年版は見つからず。2025年版（2025-09）が最新。 — [DORA 2025 Year in review](https://dora.dev/insights/dora-2025-year-in-review/)（検索結果で存在を確認のみ）

### Gaps
- 「ROI of AI-assisted Software Development」の内容と日付：未確認。2025年版本体 PDF の数値：未取得（01 と同じ）。

## 4. 「コードレビューがボトルネック」と明言する公式記述

### Takeaway
Anthropic が公式ブログで2回明言している。GitHub、OpenAI、Google の公式記事は、今回の検索では見つからなかった。

### Cited Findings
- Anthropic「Code Review for Claude Code」、公表 2026-03-09、著者の記載なし（組織）。原文："Code review has become a bottleneck, and we hear the same from customers every week." 「Code output per Anthropic engineer has grown 200% in the last year.」「Before, 16% of PRs got substantive review comments. Now 54% do.」 — [claude.com/resources/articles/code-review](https://claude.com/resources/articles/code-review)（発行元：Anthropic。自社製品の発表）
- Anthropic「Code Review is now generally available」、公表 2026-10-15、著者の記載なし。原文："Coding agents keep increasing the pace at which teams write code, and the review bottleneck hasn't eased." 多くのレビューは約 6〜10 分で、プレビュー時の約 20 分から約3倍速い。 — [claude.com/blog/code-review-is-now-generally-available](https://claude.com/blog/code-review-is-now-generally-available)
- TechCrunch（2026-03-09）は、Anthropic の Cat Wu が、コードの出力増でレビューが増え、出荷のボトルネックになったと述べたと報じる（二次情報）。 — [TechCrunch](https://techcrunch.com/2026/03/09/anthropic-launches-code-review-tool-to-check-flood-of-ai-generated-code/)（本文未取得）
- 2026-11-23 に Anthropic が「Claude Ship」（エージェントがレビュー・修正・承認）を発表。TechCrunch と ITPro の検索要約のみで、原文未確認。 — [TechCrunch](https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/)

### Gaps
- GitHub（Copilot コードレビュー）、OpenAI、Google の公式の明言：検索したが、今回は該当する原文を確認できず（GitHub の Octoverse 2026 は、AI コードレビューの利用増の数値のみで、「ボトルネック」の語は確認できず）。
- 16%→54% の算出条件（対象期間、PR 数）：ページに記載なし。

## 5. Faros AI「The Acceleration Whiplash」

### Takeaway
公表日と著者はページに書かれていない。分かるのは「Q2 2026」の表記だけ。数値は01と同じで、新たに確認できたものはほぼない。

### Cited Findings
- ページの表記は「AI ENGINEERING REPORT Q2 2026」。著者の記載なし（発行元 Faros AI、組織）。研究ページの一覧は四半期の表記のみ：The Speed Trap（Q3 2026）、The Acceleration Whiplash（Q2 2026）、The Productivity Paradox（Q2 2025。01 の「AI Productivity Paradox Report 2025」と同一とみられる）。 — [Faros 研究ページ](https://www.faros.ai/research)
- 「Two years of telemetry from 22K developers across 4K teams」。「Telemetry, not surveys」。「5X Median Review Time」。高 AI 利用で週あたりデプロイ -11.7%。 — [The Acceleration Whiplash](https://www.faros.ai/research/ai-acceleration-whiplash)
- 後続の「The Speed Trap」（Q3 2026）が存在する。内容は未取得。

### Gaps
- 正確な公表日、著者、レビュー時間の元の数値（5X の定義）、デプロイ頻度以外の詳細：確認できず。Speed Trap の数値：未取得。

## 6. 品質ゲートでボトルネックが解消した、またはデリバリーが改善した一次事例

### Takeaway
数値付きの一次事例は Atlassian の1件のみ。ただし自社製品（Rovo Dev）の自社測定で、測定方法の記載がない。自動テストを含む「品質ゲート全体」を整えた結果を示す事例は見つからなかった。

### Cited Findings
- Atlassian「How we cut PR cycle time with AI code reviews」、公表 2026-01-28、著者 Taroon Mandhana（CTO, AI & Teamwork。個人、Atlassian 社員）。「we cut our PR cycle time by 45%」（1日超）。最初のレビューコメントまでの平均待ち時間 18 時間が 0 に。待ち時間は PR サイクル全体の 26%。外部顧客のベータでは 32% 減（4.18 日→2.85 日）。PR 数、対象チーム、期間、測定方法の記載なし。 — [Atlassian Blog](https://www.atlassian.com/blog/rovo/how-we-cut-pr-cycle-time-with-ai-code-reviews)
- 検索結果に別の Atlassian の記事で「30.8%」の短縮（ICSE 2026 で採択）という記述があるが、原文は未取得。
- DEV Community などの「40% 速いマージ」等の数値は、一次情報へのリンクがなく、採用しない。

### Inferences
- 「AI レビューで最初のレビュー待ちがなくなった」ことの事例としては使えるが、「品質ゲートがボトルネックを解消した」ことの根拠としては弱い（自社製品、方法不明、人のレビューの深さは未測定）。

### Gaps
- 自動テスト・静的解析・AI レビューを組み合わせた品質ゲートの導入前後を、数値で示す第三者または一次の事例：見つからず。
- Atlassian の ICSE 2026 の論文：未取得。
