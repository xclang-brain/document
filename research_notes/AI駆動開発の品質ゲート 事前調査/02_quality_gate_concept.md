# 品質ゲート（quality gate）の概念と、AI 駆動開発でレビューのボトルネックを解く手段としての位置づけ（調査日 2026-12-12）

注意: 原文を WebFetch で確認したものは「原文確認」、検索結果の要約のみのものは「二次情報」と記す。WebFetch は小型モデルによる要約を介しており、引用は要約経由の可能性がある。資料に使う前に、重要な引用は原ページで再確認すること。

## 1. 「品質ゲート」の定義と由来。日本の開発者に通じる定義はどれか

### Takeaway
最も一次情報として確認できた定義は SonarQube の Quality Gate（解析時にコードを測る条件の集まりで、合格か不合格かが決まる）である。ISTQB/JSTQB と IPA の定義は確認できなかった。ステージゲート型の定義（次の段階へ進む前に満たす基準）は二次情報（TechTarget、米カリフォルニア州の用語集）で確認した。

### Cited Findings
- SonarQube Server 2026.3 の公式文書（発行元 Sonar、組織）。"A quality gate consists of a set of conditions against which the code is measured during analysis." / "Depending on the result, the code will pass or fail the quality gate" / "A condition is defined on either new code or overall code." — [introduction to quality gates（SonarQube Server 2026.3）](https://docs.sonarsource.com/sonarqube-server/2026.3/quality-standards-administration/managing-quality-gates/introduction-to-quality-gates)（原文確認。公表日の記載は未確認）
- 同ページ: "The Sonar way quality gate is Sonar’s recommended quality gate for your new code"。条件は4つで、うち1つが "New code test coverage is greater than or equal to 80.0%"。検索結果の要約では、残りは「新たな課題を作り込まない」「新規のセキュリティホットスポットをすべてレビューする」「新規コードの重複 3.0% 以下」（二次情報の要約。原文での個別確認はカバレッジのみ）— 同上
- 同ページ: "The built-in quality gate **Sonar way for AI Code** is recommended for projects that contain AI code."（AI が生成したコードを含むプロジェクト向けの組み込みゲートがある）— 同上
- SonarQube Cloud では、品質ゲートの結果を CI パイプラインに報告し、不合格時にパイプラインを失敗させる設定が可能（検索結果の要約。二次情報）— [quality gates（SonarQube Cloud）](https://docs.sonarsource.com/sonarqube-cloud/improving/quality-gates)
- TechTarget の記事（発行元は TechTarget、組織。二次情報）: "The concept of a quality gate combines aspects of project management, decision modeling and workflow management to increase measurability and promote superior conditions."。指標を満たせば Pass、未達は Fail として、本番に進む前に解消する — [What is a quality gate](https://www.techtarget.com/it-infrastructure/definition/What-is-a-quality-gate)（検索要約のみ。原文未確認）
- 米カリフォルニア州の用語集（CWDS）: "A milestone in an IT project that requires that predefined criteria be met before the project can proceed to the next phase."（ステージゲート型の定義。二次情報の要約）— [Quality Gate (QG)](https://cwds.ca.gov/glossary/179)

### Inferences
- 資料では「品質ゲート＝あらかじめ決めた基準を満たさないと次へ進めない関門」と定義し、SonarQube の定義（条件の集まり、合格か不合格か）を一次情報の根拠にするのが、確認できた範囲では最も堅い。
- CI で合否を出しマージを止める使い方は、AI 駆動開発の品質ゲートの実装と同じ形である。

### Gaps
- ISTQB 用語集と JSTQB 用語集に「quality gate」の定義は見つからなかった（検索のみ。glossary.istqb.org と JSTQB の用語集 PDF は直接確認していない。softwaretestpilot.com は "Official ISTQB Definition" と称するが定義文を確認できず、採用しない）。
- IPA の資料での定義は調べられなかった。
- 語の由来（ステージゲート法など）の一次情報は未確認。

## 2. AI エージェント開発で、自動検証を「ゲート」「フィードバックループ」「ハーネス」と位置づけた一次情報

### Takeaway
「品質ゲート」という語そのものを使う一次情報は少ない。多くは「検証手段を与える」「ハーネス」「フィードバックループ」「センサー」と呼ぶ。OpenAI、Anthropic、Böckeler（Thoughtworks）は、決定論的な検証をエージェントの作業ループに組み込む点で一致する。

### Cited Findings
- OpenAI、Ryan Lopopolo（個人、同社 Member of the Technical Staff）、2026-02-11、"Harness engineering"。"Our most difficult challenges now center on designing environments, feedback loops, and control systems." / "Because the lints are custom, we write the error messages to inject remediation instructions into agent context." / "Humans steer. Agents execute." / "Human taste is captured once, then enforced continuously on every line of code." / 本文に "harness" の語は使われず、題名のみ — [Harness engineering](https://openai.com/index/harness-engineering/)（原文確認）
- Anthropic、Claude Code Docs「Best practices for Claude Code」（発行元 Anthropic、組織。公表日の記載なし、現行版）。"Give Claude something it can run that comes back pass or fail. Once it has that, it can keep going on its own and you don't have to watch." / 検証手段の例は "A test file / A build's exit code / A linter / A script that diffs output against a fixture / A browser screenshot next to the mockup" — [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（原文確認）
- 同ページ。強制力の段階を示す: 「プロンプトで頼む」「/goal」「Stop hook」「別の目で見る /code-review」。"a `Stop` hook runs your script whenever Claude tries to end its turn, and sends Claude back to work if the script exits with code 2. This one is enforced by Claude Code (the harness)" — 同上
- 同ページ。無人で動かす前の5つの問い: "Does it know what done looks like?" / "Can it check its own work?" / "What's it allowed to touch?" / "What stops it?" / "Where does the result go, and who signs off? A PR, a comment, or a summary, and then a person approving the merge, the deploy, or anything else you can't take back." — 同上
- Martin Fowler サイト、Birgitta Böckeler（個人、Thoughtworks の Distinguished Engineer）、2026-04-02、harness engineering の記事。"The term harness has emerged as a shorthand to mean everything in an AI agent except the model itself"。ハーネスの制御を、行動前に誘導する Guides（feedforward）と、行動後に自己修正を助ける Sensors（feedback）に分け、さらに Computational（決定論的で速い。テスト、linter、型チェッカー、構造解析）と Inferential（AI コードレビュー、LLM as judge。"Slower and more expensive; results are more non-deterministic."）に分ける — [Harness engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)（原文確認。URL は記事の path を推測せず指定して取得でき、題名の細部は未確認）
- Thoughtworks、Cecilia Geraldo（個人、Lead Consultant）、2026-11-04、"harness is a product"。"quality gates" を、ハーネスを製品として扱うために必要なものとして挙げ、"without an eval, there's no change"（評価を通らない変更は入れない）と述べる。"The harness is today the layer where agentic engineering succeeds or fails." — [harness is a product](https://www.thoughtworks.com/insights/blog/generative-ai/harness-is-a-product)（原文確認。ここでの "quality gates" はエージェント本体ではなく、ハーネス自体の変更に対するゲート）
- Thoughtworks Technology Radar Volume 34（2026-04）。harness engineering を単独のブリップにせずテーマとして扱った。"given it's a theme that connects many techniques and technologies, we decided to highlight it as such in this volume." / 定義は "the infrastructure, constraints and feedback loops that wrap around AI agents to improve their reliability"（二次情報。検索要約。原文未確認。検索結果は一部のページが Volume 35 とする記載もあり、版の確認が必要）
- 書籍『プロフェッショナルAI駆動開発 〜確率論から決定論へ AIの揺らぎを制御する開発フレームワーク〜』（技術評論社、著者 松本淳太郎 サカモト、発売 2026-08-27、ISBN 978-4-297-15788-3）。揺らぎを制御する4つの手法として、コンテキストエンジニアリング、テスト駆動開発、LLM オーケストレーション、AI 相互レビューを挙げる。目次: 第4章「アウトプット制御のためのテスト駆動開発」（4.4「品質の解決 テストが最後の検証点になる」）、第6章「最適化を壊さないAIによる相互レビュー」（6.2「なぜテストだけでは足りないか」、6.5 の場面1「プルリクエストのレビュー」）— [gihyo.jp 書籍ページ](https://gihyo.jp/book/2026/978-4-297-15788-3)（原文確認。「品質ゲート」の語は目次に見当たらない。本文は未確認）
- DORA（Google Cloud）、Kevin M. Storer、Derek DeBellis、2025-09-23。AI Capabilities Model の7つ: 明確で共有された AI の方針、健全なデータ基盤、AI がアクセスできる社内データ、強いバージョン管理、小さなバッチでの作業、ユーザー中心、質の高い内部プラットフォーム。"Working in small batches, a long-standing DORA principle, is especially powerful in an AI-assisted environment." / "With the increased volume and velocity of code generation from AI, strong version control practices are more crucial than ever." — [Introducing the DORA AI Capabilities Model](https://cloud.google.com/blog/products/ai-machine-learning/introducing-doras-inaugural-ai-capabilities-model)（原文確認。テストやレビューのボトルネックに関する記述はこのページにはない。公表は半年以上前）

### Inferences
- 「品質ゲート」を直接の用語として使う一次情報は、確認した範囲では Thoughtworks（ハーネス自体への適用）と Sonar だけである。資料では「検証手段（ゲート）」を、Anthropic の「pass か fail が返る検証」、Böckeler の「センサー」と対応づけて説明するのが安全。
- 「バックプレッシャー」という語を使う一次情報は、今回の調査では見つからなかった。

### Gaps
- Google の公式ブログ、GitHub agentic workflows、Radar Volume 34 本体の「品質ゲート」に近い記述は未確認。
- 「バックプレッシャー」の一次情報は未確認。
- DORA の公表日は 2025-09 で、半年以内の条件を満たさない。DORA の最新（2026 年版）の有無は未確認。

## 3. 品質ゲートの構成要素。「テスト＋AI レビュー」の仮説は合うか

### Takeaway
仮説は一次情報の整理と大筋で合う。Böckeler は決定論的なもの（テスト、linter、型チェッカー）と推論によるもの（AI レビュー）に分け、書籍は第4章でテスト、第6章で AI 相互レビューを扱い、テストだけでは足りないと述べる。ただし、決定論的な側の中身はテストに限らず、lint、型、ビルド、セキュリティ検査を含む。

### Cited Findings
- Böckeler の分類は、Computational がテスト、linter、型チェッカー、構造解析、Inferential が意味的な解析、AI コードレビュー、LLM as judge — [Harness engineering（Fowler）](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)（原文確認）
- Anthropic の検証手段の例は、テスト、ビルドの終了コード、linter、出力の差分スクリプト、スクリーンショット — [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（原文確認）
- 書籍は「なぜテストだけでは足りないか」（6.2）を節に立て、その理由を「単一の目的への最適化、テストは点の検査である、自己レビューの限界」の3つとする。AI が書く「悪いテスト」からゴール判定を守る節（4.7）、「テストで守れる範囲、守れない範囲」（4.8）もある（紹介文と目次の要約）— [gihyo.jp](https://gihyo.jp/book/2026/978-4-297-15788-3)（原文確認。3つの理由は小型モデルの要約で、本文は未確認）
- Anthropic: レビューは書いた人とは別のコンテキストで行う。"/code-review reviews the diff in a fresh subagent that hasn't seen your conversation." / "A fresh reviewer does help, because it hasn't seen your reasoning" / "A reviewer that's asked to find problems will always find *something*."（レビューが過剰な指摘を出す注意）— [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（原文確認）
- GitHub Copilot cloud agent は、コード生成後に CodeQL（"CodeQL is used to identify code security issues."）、secret scanning、依存関係のチェック（"Newly introduced dependencies are checked against the GitHub Advisory Database"）を実行する — [Risks and mitigations for GitHub Copilot cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)（原文確認）
- SonarQube の品質ゲートの条件は、カバレッジ、重複、セキュリティホットスポットのレビュー、新たな課題 — [SonarQube Server 2026.3](https://docs.sonarsource.com/sonarqube-server/2026.3/quality-standards-administration/managing-quality-gates/introduction-to-quality-gates)（原文確認はカバレッジのみ）

### Inferences
- 抜けている主要な要素は、静的解析・セキュリティ検査（CodeQL、secret scanning）、ビルド、型である。「テストと AI レビュー」と書く場合も、「テスト」を決定論的な自動検査の総称として定義すると、一次情報とずれない。
- 組み込み C の場合、型チェックに相当するものは静的解析やコンパイラ警告になる（私の推測。一次情報はない）。

### Gaps
- 「決定論的チェック＋推論によるチェック」の2分類を、Böckeler 以外が使っている確認はできなかった。

## 4. ゲートを置く場所。品質ゲートを強制する公式機能

### Takeaway
置き場所は、エージェントの作業ループの中（hooks）、プルリクエストと CI（必須ステータスチェック）、マージ前（承認の必須）の3層で整理できる。Claude Code と GitHub の公式文書に、それぞれ強制の仕組みがある。

### Cited Findings
- Claude Code の hooks は、"Hooks run something of yours at fixed points in Claude's loop: before or after a tool call, when Claude tries to stop, when a session starts, and so on."。決定論的に強制するには "command"、"http"、"mcp_tool" の hook を使う。"A `prompt` or `agent` hook asks *another model* to decide, so it isn't deterministic either." — [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（原文確認）
- 同ページ。"Deterministic: you configure the instruction, and Claude Code (the harness) *has* to execute this. This can be a hook, a deny rule, or a managed setting." / "If something has to happen every time, make it a hook, a deny rule, or a managed setting. `CLAUDE.md` is for guidelines, and Claude is allowed to decide a guideline doesn't apply." — 同上
- 同ページ。Stop hook はテストの失敗などで終了コード 2 を返すと作業に戻す。ただし "If the hook blocks eight stops in a row with no tool call between them, Claude Code overrides the next block and ends the turn."（上限がある）。"Whatever the scope, keep the enforced set small."（強制するものは少数に）— 同上
- 同ページ。`claude -p` は "which is how Claude Code ends up in CI jobs, git hooks, and shell loops." — 同上
- GitHub、保護ブランチ（About protected branches）。"all required status checks must pass before collaborators can merge changes." / "collaborators can only push changes to a protected branch via a pull request." / 必要な承認が足りない、保留、変更要求の場合もマージできない。ルールセットは複数を同じブランチに適用できる（"This restriction does not apply to rulesets"）— [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)（原文確認）
- GitHub Copilot cloud agent（旧 coding agent の現行名称）。"It can edit files and run tests and linters in a cloud development environment, rather than your local IDE." — [About GitHub Copilot cloud agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)（原文確認。同ページは "Copilot cloud agent" の名称を使う）
- 同エージェントのリスク対策。"By default, workflows are not triggered until Copilot cloud agent's code is reviewed" / "Prevents the user who asked Copilot cloud agent to create a pull request from approving it." / 書き込めるのは1つの `copilot/` ブランチ — [Risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)（原文確認）
- Copilot code review は2026-03-05 に agentic architecture に移行（リポジトリの文脈を必要に応じて収集し、GitHub Actions 上で動く）。2026-08-27 から Copilot cloud agent のプルリクエストも agentic review の対象。ルールセットで自動レビューを有効にできる — [Copilot code review now runs on an agentic architecture](https://github.blog/changelog/2026-03-05-copilot-code-review-now-runs-on-an-agentic-architecture/)、[2026-08-07](https://github.blog/changelog/2026-08-07-github-code-quality-no-longer-adds-copilot-as-a-reviewer)、[2026-08-27](https://github.blog/changelog/2026-08-27-copilot-code-review-resolution-reasons-and-expanded-capabilities)（検索結果の要約のみ。二次情報）
- OpenAI のリポジトリは "The repository operates with minimal blocking merge gates." と述べ、"In a system where agent throughput far exceeds human attention, corrections are cheap, and waiting is expensive." と理由を書く。"Test flakes are often addressed with follow-up runs rather than blocking progress indefinitely." — [Harness engineering](https://openai.com/index/harness-engineering/)（原文確認。ゲートを減らす方針で、一般論として全員に勧めるものではない）

### Inferences
- 3層の整理（ループ内の hooks、PR と CI の必須チェック、マージ前の人の承認）は、上記の公式文書から導いた私の整理であり、一次情報がこの3層を明示しているわけではない。
- OpenAI の事例は「ゲートを厳しくするほどよい」とは言っていない。資料で引くなら、ゲートの厳しさはコストとの兼ね合いで決める、という文脈にする。

### Gaps
- Claude Code の hooks 専用ページ（code.claude.com/docs/en/hooks）と GitHub Copilot 側の hooks の公式ページは確認できなかった（Copilot の hooks ページは URL が 404）。
- GitHub のルールセット専用ページ、必須ステータスチェックの設定手順は未確認。
- Claude Code の GitHub Actions 連携の公式機能の最新名称は未確認。

## 5. 人の役割の変化

### Takeaway
複数の一次情報が、人は全件をレビューせず、ハーネス（ゲート）を設計・改善し、承認すべき点に集中する、と述べる。

### Cited Findings
- OpenAI（Lopopolo、2026-02-11）。"Humans may review pull requests, but aren't required to." / "Over time, we've pushed almost all review effort towards being handled agent-to-agent." / "Humans always remain in the loop, but work at a different layer of abstraction than we used to." — [Harness engineering](https://openai.com/index/harness-engineering/)（原文確認）
- Böckeler（2026-04-02）。"The human's job in this is to steer the agent by iterating on the harness." 良いハーネスは人の入力を完全には無くさず、重要な箇所に向ける — [Harness engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)（原文確認）
- Thoughtworks（Geraldo、2026-11-04）。"sampled human review for the qualities an eval cannot score"（評価で採点できない性質は、人が抜き取りでレビューする）/ 自己改善するハーネスは提案を自動化し承認は残す。ハーネスには "a named person accountable for it" が必要 — [harness is a product](https://www.thoughtworks.com/insights/blog/generative-ai/harness-is-a-product)（原文確認）
- Anthropic。"a person approving the merge, the deploy, or anything else you can't take back." — [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（原文確認）
- GitHub。Copilot cloud agent に依頼した本人は、そのプルリクエストを承認できない — [Risks and mitigations](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)（原文確認）
- Stack Overflow 2026-04 Pulse Survey（発行元 Stack Overflow、著者 Erin Yepis、2026-05-27、対象 1,100 人の開発者と就業者）。"63% of technologists rarely or never let agents run entirely on autopilot"、60% が承認のないシステム変更をブロック — [Agents on a leash](https://stackoverflow.blog/2026/05/27/agents-on-a-leash-agentic-ai-remains-mostly-monitored-at-work)（原文確認。複数回答かどうかは記載なし）
- 書籍。「テストがAIを自走させる」（4.3）、人は要件定義と受け入れを担う（章の要約）— [gihyo.jp](https://gihyo.jp/book/2026/978-4-297-15788-3)（目次は原文確認。「人が要件と受け入れを担う」は要約で本文未確認）

### Inferences
- 「全件レビューから、ゲートの設計と、ゲートで判断できない点（リスクの高い箇所、評価で採点できない性質）のレビューへ」という整理は、OpenAI、Böckeler、Thoughtworks の記述と整合する。OpenAI は人のレビューを任意にしている点が最も強く、他は人の承認を残している。立場に幅がある。

### Gaps
- 「レビューがボトルネックになる」ことを直接示す一次情報（DORA 2025 の全文レポートなど）は確認できなかった（DORA のブログにこの記述はなし。Splunk の解説は二次情報）。

## 6. 「AI 駆動開発」の最新の定義と動向

### Takeaway
エージェント利用は拡大しているが、多くは人が監督している。この資料の定義（ほぼ自律、人は監督者）は、動向として「ほぼ自律」が主流とまでは言えない。

### Cited Findings
- Stack Overflow 2026-04 Pulse Survey（2026-05-27 公表）。職場でエージェントを何らかの頻度で使う人は 59%（2025 年調査では 31%）、毎日使う人は 37%。単一エージェント 69%、複数の専門エージェント 17%、複数の重複または連携 16%。対象 1,100 人、2026 年 4 月下旬 — [Agents on a leash](https://stackoverflow.blog/2026/05/27/agents-on-a-leash-agentic-ai-remains-mostly-monitored-at-work)（原文確認）
- 同調査。"63% of technologists rarely or never let agents run entirely on autopilot." 60% はエージェントによる承認のないシステム変更をブロックしている — 同上
- Stack Overflow Developer Survey 2026（本調査）。コーディングアシスタントまたはエージェント 66%、自動化されたエージェントのワークフロー 26.2%、AI ツールを使わない 17.2%（二次情報: The Register 2026-10-10 などの報道と検索要約。公式の調査ページは未確認）— [The Register](https://theregister.com/software/2026/10/10/stack-overflow-survey-finds-devs-hooked-on-ai-but-not-totally-sold-on-its-judgment/5301662)
- Anthropic。"To let commands run without you approving each one, new terminal and VS Code sessions start in auto mode." / "Claude delegates to subagents and checks in only when it has to." — [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)（原文確認）

### Inferences
- 普及の数値は、Stack Overflow Pulse の 59%（2025 年調査 31%）と、「63% が完全な自動運転にはしない」の2つを使うと、普及と監督の両方を示せる。後者は、人が監督者として残る前提を支える。
- 自律度の定義を示す公式な段階表（レベル分け）は今回確認できていない。

### Gaps
- 「AI 駆動開発」に対する公式な定義（Google、GitHub など）は未確認。2026 年版の DORA レポート（State of AI-assisted Software Development の最新版）も未確認。
- Stack Overflow 本調査の公式ページでの数値確認は未実施。
