# AI によるコード生成の増加と、人によるレビューのボトルネック（2026年12月12日時点）

注意（全体）
- 取得は WebFetch（ページを小型モデルで要約する方式）経由。「引用」と書いたものも、取得ツールの出力で、ページの原文と一字一句同じとは限らない。資料に引用として載せる前に、原文で再確認すること。
- ベンダー（Faros AI、LinearB、DX、CodeRabbit、Sonar）の調査は、自社製品の訴求と利害が重なる。LeadDev の調査は CodeRabbit がスポンサー。
- 今回の調査では、確認できなかったものを各節の Gaps に書いた（Octoverse 2026、GitClear、Google・Microsoft の研究、Anthropic・OpenAI・GitHub の公式の記述、Addy Osmani の一次情報、DORA 2025 本体 PDF、Stack Overflow 2026 の信頼度の数値の一次情報）。

## 1. AI 導入で PR の数・コード量・レビュー時間・レビュー待ち時間はどう変わったか

### Takeaway
複数のベンダー調査が、AI の利用が多いほど PR の数と大きさが増え、レビューの待ち時間が伸びることを示している。ただし、いずれも相関で、AI 利用度の異なる組織や期間を比べたもの。Faros AI の2つのレポートは、レビュー時間の増加率が大きく食い違う（+91% と「5X」）ので、数値を使うときは出典を明示する必要がある。

### Cited Findings

#### Faros AI（ベンダー。テレメトリ、相関）
- 「AI Productivity Paradox Report 2025」。著者は「Faros Research」（組織）。公表日は 2025-07-23（ページのメタデータ。最終更新 2026-09-23）。10,000人超の開発者、1,255チーム、複数企業、最長2年分の四半期集計。データは 2025年6月時点。AI 利用度の高いチームは「complete 21% more tasks」「merge 98% more pull requests」。「PR review time increases 91%」「a 154% increase in average PR size」「a 9% increase in bugs per developer」。チームごとに、AI 利用度が最も低い2四半期と最も高い2四半期を比較。Spearman 順位相関、6社以上のデータがあり p<0.05 の指標のみ報告。 — [The AI Productivity Paradox Report 2025（Faros Research、2025-07-23）](https://www.faros.ai/blog/ai-productivity-paradox-report-2025)
- 同レポート。会社レベルについて「we observed no significant correlation between AI adoption and improvements at the company level」。「the gains observed in team behavior do not scale when aggregated」（スループット、DORA 指標、品質 KPI を通じて）。 — 同上
- 「The Acceleration Whiplash」（AI ENGINEERING REPORT Q2 2026）。発行は Faros（組織）。ページに公表日と著者の記載なし（Q2 2026 の表記のみ）。「Two years of telemetry from 22K developers across 4K teams」。高 AI 利用と低 AI 利用を同じ組織内で比較。PR マージ率 +16.2%、タスクのスループット +33.7%、エピック完了 +66.2%、週あたりデプロイ -11.7%。「5X Median Review Time」、PR サイズ +51%、バグ/PR +28%（図では +28.7%）、バグ/開発者 +54%、インシデント/PR 3X（図では +242.7%）、月間インシデント +57.9%。「Our data directly contradicts DORA's 2025 findings.」と書いている。完全なデータはダウンロードフォームの先。 — [The Acceleration Whiplash（Faros、2026 Q2）](https://www.faros.ai/research/ai-acceleration-whiplash)
- 注意：検索エンジンの要約は、同レポートについて「median time in PR review +441.5%」「median time to first PR review +156.6%」と書いたが、取得したページ本文では「5X Median Review Time」のみで、初回レビューまでの時間の数値は確認できなかった。+441.5% は二次情報のみ。

#### LinearB（ベンダー。テレメトリ）
- ブログ「8 million pull requests reveal where engineering productivity breaks down」。著者 Ben Lloyd Pearson（LinearB の DevEx Strategy 責任者、個人。社員）。2026-05-04。LinearB「2026 Engineering Benchmarks Report」（810万 PR、4,800チーム、42か国）。AI アシスト PR は非アシストの約2.5倍の大きさ（図の注記は2.6倍）。75パーセンタイルで 400行超 vs 157行。「AI-generated pull requests wait more than 16 hours on average before a reviewer picks them up」（非アシストは約200分）。レビュー開始後のレビュー時間は AI 生成 約194分、手動 約252分。30日以内のマージ率は 非アシスト 約84.5%、AI 生成 32.7%。 — [LinearB Blog（2026-05-04）](https://linearb.io/blog/8-million-prs-engineering-productivity)
- 同ブログの著者の解釈：レビューが速いのは「superficial validation」だと示唆している（レビューの深さは測っていない）。マージ率の指標は、著者自身が「this metric is fundamentally misleading because it measures a proposal, not production impact」と書いている。
- 検索結果が示したレポート PDF の表（Pickup Time P75）：agentic AI PR 17.6時間、AI-assisted 8.3時間、unassisted 3.4時間。サンプル 8,109,244 PR、4,813チーム、163,820人。ただし PDF 本体は未取得で、検索要約経由。ブログ（平均で16時間超 vs 約200分）とは指標（P75 か平均か）が異なる。 — [LinearB 2026 Software Engineering Benchmarks Report（PDF）](https://assets.linearb.io/image/upload/v1764965485/resources/LinearB_2026_Software_Engineering_Benchmarks_Report.pdf)（本文は未確認）

#### DX（ベンダー。テレメトリ）
- ブログ「Code review is the new bottleneck in AI-assisted engineering」。著者 Scott Carey（Managing Editor、個人。DX 社員）。ページの表示は「Last Updated December 9, 2026」（初出日の記載なし）。500超の組織。初回レビューまでの中央値：AI 生成コード 20–40% の組織 40分、40–60% 56分、60–80% 71分、80%以上 82分（「twice as long」）。PR サイズの中央値は 2025年Q4 の46行から 2026年Q3 の102行。TrueThroughput（開発者1人1週あたりのマージ PR）の中央値は 1.43 から 2.51（+75.5%）。 — [DX Blog（2026-12-09 更新）](https://getdx.com/blog/code-review-bottleneck/)
- 同ブログ自身の限定条件：AI 割合の区分は、同じ四半期の異なる組織の比較で、1組織内の変化ではない。実際のレビュー作業時間は測っていない。レビュワーの過負荷と、レビューの難しさのどちらが原因かは分離できていない。変更失敗率の上昇は約0.5%で、通常の変動と区別できないと書いている。DX は自社製品を推奨している。 — 同上

#### LeadDev / CodeRabbit（アンケート）
- 「LeadDev AI Code Review Report 2026」。LeadDev がスポンサー CodeRabbit のもとで実施。米国と欧州の技術者・リーダー377人（完了325人）。45%が「コードレビューの処理能力」をソフトウェア提供の最大のボトルネックに挙げた。開発者あたりの PR が25%以上増えたと答えた人は半数。67%が PR が大きくなったと回答。38%が AI 導入後にレビューが遅くなった、25%が速くなったと回答。AI 生成コードのレビュー基準が明確で一貫している組織は14%（42%は一貫せず、42%はチームに任せている）。 — [VentureBeat（Sean Michael Kerner、2026-11-24）](https://venturebeat.com/technology/nearly-half-of-surveyed-engineers-and-leaders-say-the-ai-agents-that-write-their-code-also-review-it)。元レポートの URL（VentureBeat 記載）: https://leaddev.com/the-ai-code-review-report-2026（未取得）
- CodeRabbit CEO Harjot Gill（個人、ベンダーの CEO）の発言：「Anyone can go from idea to code now, so review is the only gate left, and everything piles up there.」 — 同上（VentureBeat 経由の二次引用）
- 「AI で生成したコードの意図は理解しているが細部までは把握していない」が58%、「人が書いたものと同程度に理解していると強く確信」は26%という数値は、検索要約のみ（原文未確認）。

#### 日本の調査
- キッカケクリエイション（企業）による、AI 生成コードのレビューに関する調査。IT エンジニア322人（うちレビュワー277人）、インターネット調査、2026年2月24日〜27日。プレスリリース公表日 2026年4月21日（@IT の記事は2026年6月16日）。レビュワーの負担増は「大いにある」30.0%、「ややある」56.3%（合計86.3%。記事の見出しは「9割」）。最も多い問題は「作成者本人がコードの内容を説明できなかった」49.5%、次いで「動作するが、なぜそうなっているか分からないコードだった」33.6%、「エッジケースで正しく動作しないコードがあった」31.8%。 — [@IT（2026-06-16）](https://atmarkit.itmedia.co.jp/ait/spv/2606/16/news041.html)。プレスリリース: https://prtimes.jp/main/html/rd/p/000000046.000068613.html（@IT 経由で URL のみ確認。本文未取得）。記事ページは文字化けがあり、数値は取得ツールの要約。

### Inferences
- 方向（PR の数・大きさの増加、レビュー待ちの増加）は、Faros、LinearB、DX、LeadDev で一致している。大きさ（倍率）は、指標と母集団が異なるので揃えて比べられない。
- 本文に使うなら、「レビューの待ち時間が伸びる」（LinearB、DX）と「レビュー担当者の過半が負担増を感じている」（キッカケクリエイション）を、それぞれ出典付きで書く形が安全。Faros の数値は、2つのレポートが食い違うので、使うなら 2025版の +91% と、版を明記する。

### Gaps
- GitHub Octoverse 2026：この調査では一次情報を取得できなかった（未検索）。
- Faros の「Whiplash」の公表日、著者、初回レビューまでの時間の数値：ページに記載がなく確認できず。
- LinearB の PDF 本体：未取得。pickup time の倍率（4.6x、5.3x）は二次情報のみで、確認できなかった。
- Google・Microsoft の社内研究：未調査。

## 2. 個人の生産性向上が、組織のデリバリー指標に結び付いていないか

### Takeaway
DORA 2025 は、AI の利用でスループットは上向いたが、不安定性（instability）も増えたとしている。Faros は、チームの増加が組織全体に集約されないと述べ、DORA と食い違う。METR の RCT は、1年で結果が大きく変わり、最新の推定は信頼区間が広く、選択バイアスのため、METR 自身が「悪い代理指標」と述べている。

### Cited Findings
- DORA「2025 State of AI-assisted Software Development」は2025-09-23公表。約5,000人の技術者と100時間超の定性インタビュー（InfoQ による要約）。約90%が仕事で AI を使う。DORA は、AI 導入が「スループットの向上」と「不安定性の増加」の両方と関連すると述べる（DORA の記事）。AI は「amplifier」（高成果の組織の強みと、苦戦する組織の機能不全の両方を増幅）。 — [DORA「Balancing AI tensions」（Jessica Baolin、Nathen Harvey、2026-03-10）](https://dora.dev/insights/balancing-ai-tensions/)
- 同記事のレビューに関する記述：「traditional code review is a quality gate」、「Velocity gains for an individual author frequently translate into a significantly increased cognitive load for the reviewer.」。システムのボトルネックを、コードレビューの所要時間などの下流指標で見つけるよう勧めている。 — 同上
- 2024年版（前年）の DORA は、AI 導入が25%増えるごとにスループット -1.5%、安定性 -7.2%だったと、検索結果の要約が書いている（二次情報。2025年版は、スループットは正、安定性は負へ）。 — [TechTarget（二次）](https://www.techtarget.com/searchsoftwarequality/news/366631712/Google-DORA-Software-delivery-caught-up-to-AI-coding-tools)
- DORA 2025 の本体 PDF：https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf（検索結果で存在を確認したのみ、本文は未取得）。
- 2026年版の DORA AI レポート：検索では見つからず。dora.dev の記事（2026-03-10）も2025年版のみを参照。InfoQ（Craig Risi、英語版 2026-03-17、日本語版 2026-07-28）も2025年版の解説で、スループットや不安定性の数値は載せず、「AI can increase code review complexity and lead to larger pull requests」と書く。 — [InfoQ 日本語版](https://www.infoq.com/jp/news/2026/07/ai-dora-report/)
- Faros 2025 は、会社レベルで AI 利用と改善に有意な相関なしと述べる（上記）。Faros 2026 は「Our data directly contradicts DORA's 2025 findings.」と書く。 — [Faros Whiplash](https://www.faros.ai/research/ai-acceleration-whiplash)
- METR（非営利の研究組織）の RCT。2025年初めの研究（経験豊富な OSS 開発者16人、246タスク）は、AI を使うとタスクが約19%長くかかった（信頼区間 +2% 〜 +39%）。 — [METR（2026-02-24）が再掲](https://metr.org/blog/2026-02-24-uplift-update/)、元論文 [arXiv 2507.09089](https://arxiv.org/pdf/2507.09089)
- METR「We are Changing our Developer Productivity Experiment Design」（Joel Becker ほか5人、2026-02-24）。2025年8月開始の新研究：57人（元の10人＋新規47人）、143リポジトリ、800超タスク。元の開発者は約18%の高速化（信頼区間 -38% 〜 +9%）、新規の開発者は約4%の高速化（-15% 〜 +9%）。いずれも信頼区間が0をまたぐ。選択バイアスとして、AI なしで働きたくない開発者の参加辞退、30〜50%が一部のタスクを提出しなかったことを挙げる。「only very weak evidence」、中心推定は「likely a bad proxy for the real productivity impact」。エージェントの待ち時間中に別作業をするため、時間計測が不確か。 — [METR](https://metr.org/blog/2026-02-24-uplift-update/)

### Inferences
- 「個人の速度向上が組織の成果に結び付かない」ことを直接示す査読済みの証拠は、今回は見つからなかった。示せるのは、(a) DORA の「不安定性が増える」、(b) Faros の「会社レベルで有意な相関なし」（2025版）、(c) DORA が書く「レビュワーの認知負荷」である。DORA 2025（スループット向上）と Faros 2025（会社レベルで相関なし）と Faros 2026（デプロイ週あたり -11.7%）は食い違うので、「結び付かない」と断定する書き方は避けるのが安全。
- METR の2025年の結果（19%の遅延）は、2026年の更新で「古い」と METR 自身が位置付け、最新の推定は有意でない。資料で使うなら、時期と限定条件を併記する。

### Gaps
- DORA 2025 本体（PDF）の数値（スループット・不安定性の係数）：未取得。
- DORA の2026年版：存在しないか、検索で見つからず。
- Google、Microsoft の社内研究：未調査。

## 3. AI 生成コードの品質・欠陥率

### Takeaway
CodeRabbit は、AI 共著の PR は人のものより指摘が約1.7倍と報告した。ただしサンプルは470件の OSS で、AI かどうかは推定で、ベンダー調査である。Faros も、バグ/開発者の増加（+9%、+54%）を報告する。

### Cited Findings
- CodeRabbit「State of AI vs Human Code Generation Report」。著者 David Loker（個人、CodeRabbit 社員）。2025-12-17。OSS の GitHub PR 470件（AI 共著 320、人のみ 150）。「AI-authored changes produced 10.83 issues per PR, compared to 6.45 for human-only PRs」（約1.7倍）。「AI PRs show ~1.4–1.7× more critical and major findings」。AI かどうかは、AI 共著の兆候で推定。「we cannot guarantee all the PRs we labelled as human authored were actually authored only by humans」。 — [CodeRabbit（2025-12-17）](https://www.coderabbit.ai/blog/state-of-AI-vs-human-code-generation-report)。公表は直近半年（2026年6月以降）より前。
- Faros 2025：バグ/開発者 +9%（上記）。Faros 2026：バグ/PR +28%、インシデント/PR 3X（上記）。
- LinearB：AI 生成 PR の30日以内マージ率は32.7%（人は約84.5%）。著者自身が、この指標は「提案」を測るもので、誤解を招くと書く（上記）。
- Sonar（ベンダー）：「96% of developers report they do not fully trust that AI-generated code is functionally correct」、「only 48% state they always check their AI-assisted code before committing it」、「reviewing AI-generated code requires more effort than reviewing code written by their human colleagues」と答えたのは38%、トイル（toil）は週の約24%で AI の利用頻度によらず変わらない。1,100人超の開発者、プレスリリース日 2026-01-08。標本の抽出方法と実施期間の記載なし。 — [Sonar プレスリリース（2026-01-08）](https://www.sonarsource.com/company/press-releases/sonar-data-reveals-critical-verification-gap-in-ai-coding/)
- Sonar の次の調査（「常に確認する」39%、前年は48%、「作成より確認に時間を使う」53%、94%が不信）は、The New Stack の記事（2026年11月）の検索要約のみ。年の表記が資料間で食い違い（"2027" 表記の混在）、原文未確認。 — [The New Stack](https://thenewstack.io/the-ai-verification-bottleneck-developer-toil-isnt-shrinking/)（本文未取得）

### Inferences
- 「AI 生成 PR は欠陥が多い」を主張するときは、CodeRabbit の1.7倍だけに頼らない。サンプルが小さく（470件）、AI 判定が推定で、ベンダー調査だから。
- キッカケクリエイションの「コードの内容を説明できない」49.5%は、品質ではなくレビューの困難さの根拠で、日本の読者に近い。

### Gaps
- GitClear の最新レポート：未調査。
- Google・Microsoft の研究：未調査。

## 4. 開発者の信頼・検証の時間（Stack Overflow 2026 と 2025）

### Takeaway
Stack Overflow 2025 は、AI の出力の正確さを信頼する割合が40%から29%に下がり、66%が「ほぼ正しいが完全ではない」コードの修正に時間を使うと報告。2026年版は、ページ上で「簡単に検証できるときだけ信頼」48%を確認できたが、2025年との比較の数値は一次情報で取れなかった。

### Cited Findings
- Stack Overflow Developer Survey 2025 の結果ブログ。著者 Erin Yepis。2025-12-29。「49,000+ developers」。「trust in the accuracy of AI has fallen from 40% in previous years to just 29% this year」。45%が「AI solutions that are almost right, but not quite」を最大の不満に挙げた。「66% of developers say they are spending more time fixing "almost-right" AI-generated code」。 — [Stack Overflow Blog（2025-12-29）](https://stackoverflow.blog/2025/12/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/)
  - 注意：URL の日付が 2025-12-29 だが、2025年版の調査結果（公表は2025年7月）の解説かどうかは、ページ内容から確認していない。発行日は取得結果のとおり。
- Stack Overflow Developer Survey 2026（AI のページ）。48%が「when they can easily validate the answers」に AI を信頼。重要でない作業の大半まで信頼を広げるのは16%。「Coding assistants and agents have pulled ahead as the dominant use case for AI (66%)」。そのうち73%が毎日利用、日常利用者の31%が1日4時間以上。コーディングエージェントは Claude Code 66%、GitHub Copilot 59%。質問ごとのサンプル数は 10,926〜13,857。ページには、全体の回答者数、検証時間、2025年との比較はなかった。 — [Stack Overflow Developer Survey 2026 — AI](https://survey.stackoverflow.co/2026/ai)
- 検索結果が引いた二次情報（The Register、2026-10-10、IT Brief 等）に、「6割がワークプレイスの AI を好意的」「78.7%が出典の明示を重視」「6.6%が重要な判断を AI に任せる」があるが、The Register はリダイレクトで本文を取得できず、確認できなかった。

### Inferences
- 2025年版の「40%→29%」は、2026年版との比較ではなく、2025年内の比較。「2026年と2025年の比較」は、今回は一次情報で作れない。

### Gaps
- Stack Overflow 2026 の AI の信頼度（正確さを信頼する割合、不信の割合）、検証・デバッグ時間：survey.stackoverflow.co/2026/ai/data などの一次情報を未確認。
- 2025年版の「46%が不信、33%が信頼」は、検索要約のみで、取得したブログ本文には出ていなかった。

## 5. 「レビューがボトルネック」と明言している一次情報

### Takeaway
DORA（組織）、CodeRabbit CEO、DX・LinearB の社員が、レビューをボトルネックまたは新たなゲートだと述べている。ただし、ほぼすべてがレビュー関連製品や分析製品を売る立場にある。DORA は製品を売らない研究プログラムだが、Google Cloud の一部。

### Cited Findings
- DORA（組織。著者は個人2名の連名）：「Velocity gains for an individual author frequently translate into a significantly increased cognitive load for the reviewer.」「traditional code review is a quality gate」。 — [DORA（2026-03-10）](https://dora.dev/insights/balancing-ai-tensions/)
- DX（組織のブログ、著者 Scott Carey）：タイトル自体が「Code review is the new bottleneck in AI-assisted engineering」。 — [DX Blog](https://getdx.com/blog/code-review-bottleneck/)
- CodeRabbit CEO Harjot Gill（個人）：「review is the only gate left, and everything piles up there」。 — [VentureBeat 経由](https://venturebeat.com/technology/nearly-half-of-surveyed-engineers-and-leaders-say-the-ai-agents-that-write-their-code-also-review-it)
- Qodo「2026 State of AI Code Quality」：レビュー・検証が最大のボトルネックで、追加の労力を「trust tax」と呼ぶ、と DEV Community の要約が書いている（二次情報。原文未取得）。
- Addy Osmani（個人）の「ボトルネックは、コードを書くことから、正しく動くと証明することへ移った」旨の発言が、CodeRabbit の日本語ガイド（2026年6月）で紹介されているが、検索要約のみ。Osmani 本人の一次情報は未確認。 — [CodeRabbit 日本語ガイド](https://coderabbit.ai/ja/guides/agentic-engineering)（本文未取得）
- Synthesia の事例（PR が120%増加、作業が後工程へ移動）は、検索要約のみ。原文未確認。

### Inferences
- 資料で「誰が述べたか」を書くなら、DORA（研究プログラム）を主に、CodeRabbit CEO・DX を、レビュー関連製品を売る立場の発言として別に示すのがよい。

### Gaps
- Anthropic、OpenAI、GitHub、Google、Microsoft の公式ブログ・ドキュメントで、レビューがボトルネックと明言した記述：今回の調査では見つけられず（検索していない）。
- IPA や国内企業の公式テックブログ：キッカケクリエイションの調査以外は未調査。

## 6. 反証・限定条件

### Takeaway
(a) 相関のみで因果は示されていない。(b) DORA 2025 は、AI でスループットが改善したと報告し、Faros 2026 はそれと矛盾すると主張する。(c) DX 自身が、AI 割合別の比較は組織間の比較で、原因を分離できないと書く。(d) METR の最新結果は、AI の効果が有意でないことと、測定の限界を示す。

### Cited Findings
- DX：1組織内の変化ではなく、異なる組織の比較。実際のレビュー作業時間は未測定。変更失敗率の変化（約0.5%）は通常の変動と区別できない。 — [DX Blog](https://getdx.com/blog/code-review-bottleneck/)
- LinearB：AI 生成 PR はレビュー開始後の時間は短い（約194分 vs 約252分）。浅いレビューの可能性を著者が示唆するが、深さは未測定。 — [LinearB Blog](https://linearb.io/blog/8-million-prs-engineering-productivity)
- LeadDev：25%は AI 導入後にレビューが速くなったと回答（38%は遅くなった）。 — [VentureBeat](https://venturebeat.com/technology/nearly-half-of-surveyed-engineers-and-leaders-say-the-ai-agents-that-write-their-code-also-review-it)
- DX の中央値の増加：TrueThroughput は +75.5%（1.43 → 2.51 PR/人/週）で、スループット自体は増えている。 — [DX Blog](https://getdx.com/blog/code-review-bottleneck/)
- Faros 2025：チームレベルでは、タスク +21%、PR +98%。ただし会社レベルでは有意な相関なし。 — [Faros 2025](https://www.faros.ai/blog/ai-productivity-paradox-report-2025)
- Faros 2025 は「Spearman 相関、6社以上、p<0.05」、品質の改善（コードの臭いの減少、テストカバレッジの向上）は「limited time series data」。 — 同上
- METR：2026年の推定は、速度向上（約4%〜18%）だが信頼区間は0をまたぐ。選択バイアスが「速度向上を過小評価」する方向と、METR は述べる。 — [METR](https://metr.org/blog/2026-02-24-uplift-update/)
- ボトルネックが解消した事例：今回は、一次情報として確認できたものなし。AI レビュー導入で解消したという主張は、ベンダー（CodeRabbit、LinearB、DX）の製品訴求に限られ、未検証。

### Inferences
- 本章の主張「生成は速くなったが、レビューに時間がかかり、開発全体が速くならない」のうち、「レビュー待ちが伸びる」と「レビュー担当者の負担増」は、複数のデータで支えられる。「開発全体が速くならない」は、DORA 2025（スループットは向上）とは食い違うので、「組織の指標に結び付かない場合がある」程度の書き方が、出典に沿う。
- 組み込み（C 言語）の開発部門に絞ったデータは、見つかっていない。

### Gaps
- ボトルネックの解消事例（一次情報）。
- 組み込み・C 言語に限ったデータ。
- GitHub Octoverse 2026、GitClear、Google・Microsoft の研究は未調査（本調査のツール呼び出し数の上限による）。
