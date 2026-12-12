# AI レビュー（別のエージェント・別のコンテキストウィンドウでのレビュー）事前調査

調査日: 2026-12-12。各 URL は WebFetch で原文を確認したもの（転送後 URL を併記）。「二次」と書いたものは、一次情報で確認できていない。

## 1. 実装したエージェントとは別のエージェント（別コンテキスト）でレビューすることを勧める一次情報と、その理由

### Takeaway
Anthropic は Claude Code Docs と エンジニアリングブログで「コードを書いていないレビュアー」「作業するエージェントと判定するエージェントの分離」を明確に勧めている。理由は「書いた過程を見ていないこと」と「自己評価が甘くなること」。OpenAI と GitHub は、レビュー専用の機能（Codex review、Copilot code review）を提供し、GitHub は Copilot コーディングエージェントが PR 作成前に自分の変更を Copilot code review に通すと公表している。ただし「別コンテキストなら足りるか、別モデルが必要か」の研究結果は割れている（2章）。

### Cited Findings
- Claude Code Docs（発行元: Anthropic、組織。題名 "Best practices for Claude Code"。公表日の記載なし、常時更新。URL: https://code.claude.com/docs/en/best-practices）。「完了確認の方法」の一つとして次の記述がある。原文: "By someone who didn't write the code: in the terminal, `/code-review` reviews the diff in a fresh subagent that hasn't seen your conversation." — [Best practices](https://code.claude.com/docs/en/best-practices)
- 同ページ、サブエージェントが役立つ場面の一つとして、原文: "Getting a reviewer that hasn't seen how the code was written" と "Giving a task fewer tools than the main session has, like a reviewer that can read but not edit" — [Best practices](https://code.claude.com/docs/en/best-practices)
- 同ページ、レビュー専用サブエージェントの例（`.claude/agents/reviewer.md`、`tools: Read, Grep, Glob`）。本文の冒頭は "You're reviewing code you didn't write. Compare the changed files against the spec you're given, ... and report only the gaps that affect correctness. Skip style." 続けて、tools の制限は "enforced by Claude Code rather than requested in a prompt" — [Best practices](https://code.claude.com/docs/en/best-practices)
- 同ページ、第二のセッションをレビュアーにする方法。原文: "A second session is also the easiest independent reviewer you can get. One session writes the rate limiter, another reviews `@src/middleware/rateLimiter.ts` without having watched it being written, and you paste the findings back into the first." — [Best practices](https://code.claude.com/docs/en/best-practices)
- 同ページ、理由の説明（「新しいレビュアーが役に立つ」のは「推論を見ていないから」であり、単なる委譲とは違う）。原文: "Handing the same task to a subagent doesn't make the answer any better. A fresh reviewer does help, because it hasn't seen your reasoning, which is a different thing from delegating." — [Best practices](https://code.claude.com/docs/en/best-practices)
- 同ページ、限界の明記。原文: "by default it's the same model (or a smaller one) on the same task. You get parallelism or a fresh pair of eyes out of it, but not a smarter answer." コスト面では "What they cost you is mostly tokens" と、新しいサブエージェントは文脈を集め直すため "can end up slower"。 — [Best practices](https://code.claude.com/docs/en/best-practices)
- 同ページ、仕様に照らすレビューの書き方と、レビュアーが必ず何かを見つける問題。原文: "use a subagent to review the rate limiter diff against SPEC.md, check every requirement is implemented and the listed edge cases have tests, report gaps that affect correctness and skip style" / "A reviewer that's asked to find problems will always find *something*. If you fix every finding, you end up with extra abstraction layers and tests for cases that can't happen." — [Best practices](https://code.claude.com/docs/en/best-practices)
- 同ページに、"Writer / Reviewer" という名称は見つからなかった（取得テキストを grep して確認）。上記の「別セッション」「fresh subagent」の記述が該当する。
- 完了条件を別モデルが判定する機能: `/goal` は "sets a condition that a separate model checks against the conversation after every turn" — [Best practices](https://code.claude.com/docs/en/best-practices)
- サブエージェントは独立したコンテキストウィンドウを持つ。発行元 Anthropic、題名 "Create custom subagents"、URL https://code.claude.com/docs/en/sub-agents。原文: "Each subagent runs in its own context window with a custom system prompt, specific tool access, and your permission rules." 目的の一つ: "Preserve context by keeping exploration and implementation out of your main conversation"。なお、同ページはレビューの独立性ではなく、コンテキスト節約と制約を目的として説明している。 — [Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- `/code-review`（ローカル）の仕様。題名 "Review locally with /code-review"、URL https://code.claude.com/docs/en/code-review-local。原文: "In a terminal session, the review runs as a background subagent with its own context window, so it doesn't fill your conversation." `/review` は別名。"`/code-review` is a bundled skill"。Claude 自身が起動することも、スケジュールタスクから起動することもできる。 — [Review locally](https://code.claude.com/docs/en/code-review-local)
- Anthropic エンジニアリングブログ "Harness design for long-running application development"（著者: Prithvi Rajasekaran、Labs チーム。公表日 2026-03-24。URL: https://www.anthropic.com/engineering/harness-design-long-running-apps）。原文: "agents tend to respond by confidently praising the work"（自分の成果物を評価させたとき）、"Separating the agent doing the work from the agent judging it proves to be a strong lever to address this issue."、"tuning a standalone evaluator to be skeptical turns out to be far more tractable"。同時に、"the evaluator is still an LLM that is inclined to be generous towards LLM-generated outputs" と、分離だけでは甘さが消えないことも述べている。対象はコードレビューではなく、長時間動くアプリ開発のハーネス（generator と evaluator）。 — [Anthropic Engineering](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- GitHub: Copilot コーディングエージェントが PR 作成前に自分の変更をレビュー。GitHub Blog "What's new with GitHub Copilot coding agent"（著者 Andrea Griffiths、公表日 2026-02-26、最終 URL https://blog.github.com/ai-and-ml/github-copilot/whats-new-with-github-copilot-coding-agent/）。原文: "Copilot coding agent now reviews its own changes using Copilot code review before it opens the pull request." / "It gets feedback, iterates, and improves the patch." — [GitHub Blog](https://blog.github.com/ai-and-ml/github-copilot/whats-new-with-github-copilot-coding-agent/)。日本語の報道（@IT、2026-04-06、記者名の記載なし）は二次情報: [@IT](https://atmarkit.itmedia.co.jp/ait/articles/2604/06/news044.html)
- Cloudflare: 観点別レビュアーを別セッションで実行。Cloudflare Blog "Orchestrating AI Code Review at scale"（著者 Ryan Skidmore、2026-04-20、日本語版 https://blog.cloudflare.com/ja-jp/ai-code-review あり）。原文: "we launch up to seven specialised reviewers covering security, performance, code quality." / "Each sub-reviewer runs in its own OpenCode session with its own agent prompt." / "managed by a coordinator agent that deduplicates their findings." — [Cloudflare Blog](https://blog.cloudflare.com/ai-code-review)
- OpenAI Codex の `/review`。題名 "Codex CLI"（ChatGPT Learn、旧 developers.openai.com/codex/cli/features から 308 転送。最終 URL https://learn.chatgpt.com/docs/codex/cli）。原文: "Run a dedicated review against uncommitted changes, a commit, or a base branch." / "reports prioritized findings without modifying your working tree." プリセット: "Review against a base branch(PR Style)"、"Review uncommitted changes"、"Review a commit"、"Custom review instructions"。別エージェント・別コンテキストで動くかは、このページに記述がない。 — [Codex CLI](https://learn.chatgpt.com/docs/codex/cli)
- Cursor Bugbot と Google Jules: Bugbot は 5 章に記載。Jules は今回確認できていない（Gaps）。

### Inferences
- Anthropic の説明は 2 系統ある。(a) 書く過程を見ていないレビュアーを置く（コンテキストの分離）、(b) 作業者と判定者を分け、判定者を懐疑的に調整する（役割の分離）。資料では、(a) と (b) を分けて書くと正確である。
- Claude Code Docs 自身が「同じモデルなら賢い答えにはならない」と書いており、分離の効果を「視点の独立」に限定している。「別エージェントなら必ず見つかる」とは書けない。

### Gaps
- Google Jules のレビュー機能（critic など）は未確認。
- Codex /review が別コンテキストで動く旨の公式記述は見つからなかった。
- Claude Code の `/code-review` 内部（観点別の複数エージェント数、検証の方法）は公式ドキュメントに記述がなく、確認できていない。クラウド版 Code Review は "Several agents"（数は非公表）。

## 2. 自己レビューの限界の研究と、別コンテキスト／別モデルの違い

### Takeaway
自己選好バイアスと、外部フィードバックなしの自己修正の限界は、査読済みの研究で示されている。一方、2026 年の arXiv 論文では、「同じモデルの別セッション」と「別モデル」の差は小さいか、組み合わせに依存する。別モデルの利点は「見つける誤りの種類が違う」点で、総合スコアの向上は一貫していない。

### Cited Findings
- Panickssery, Bowman, Feng "LLM Evaluators Recognize and Favor Their Own Generations"（arXiv:2404.13076、2024-04-15、NeurIPS 2024 採択。https://arxiv.org/abs/2404.13076）。要旨（原文の趣旨）: GPT-3.5 Turbo、GPT-4、Llama 2 は要約タスクで自分の要約を他の LLM や人間の要約より高く評価した。自己認識の精度は、微調整なしで 50% 超、GPT-4 で約 73.5%（三択）、500 例の微調整で 90% 超。自己認識の強さと自己選好バイアスの強さに線形の相関がある。対象は要約タスクで、コードレビューではない。数値は検索結果の要約（二次の要約）で、原文の表は未確認。 — [arXiv](https://arxiv.org/abs/2404.13076)
- 反論・留保: "Do LLM Evaluators Prefer Themselves for a Reason?"（arXiv:2504.03846）は、自己選好の一部は実際の品質差を反映しうると論じる。今回は検索結果の要約のみで、原文未確認。 — [arXiv](https://arxiv.org/html/2504.03846v3)
- Huang et al. "Large Language Models Cannot Self-Correct Reasoning Yet"（Google DeepMind、UIUC。arXiv:2310.01798、2023-10、ICLR 2024）。外部フィードバックなしの自己修正（intrinsic self-correction）は推論性能を上げず、下がる場合がある。推論タスクの研究で、コードレビューではない。後続の CorrectBench（2025）は改善する場合もあると報告し、結論は割れる（検索結果の要約のみ）。 — [arXiv](https://arxiv.org/pdf/2310.01798)
- Reddy, Lolla, Sanku "Articulate but Wrong: Self-Review Failures in LLM-Based Code Modernization"（arXiv:2605.21537、2026-05-20、プレプリント）。Python 2 から 3 への移行 1,980 回、11 モデル（7 系統）、60 スニペット。意味的ずれ 262 件のうち 31.7%（83 件）を、生成したモデル自身が「挙動は保たれている」と認めた。モデルごとの見逃し率は 0%（5 モデル）から 100%（1 モデル）。複数のモデルが、壊れた原因の Python 2/3 の意味の違いを自分で説明したうえで、挙動は保たれていると判断した。 — [arXiv](https://arxiv.org/abs/2605.21537)
- Xiang, Zhang, Zhang, Xu "Cross-Model LLM Code Review: Should you use Claude to review Codex or vice versa?"（arXiv:2607.21656、2026-07-22、KDD'26 Agentic SE ワークショップ採択）。LiveCodeBench の 116 問、6 条件。レビュアーは問題と草稿を見るが、テストは実行できない。Codex 草稿を Claude がレビュー: 71.6% から 89.7%。Codex の自己レビュー: 84.5%。Claude 草稿を Codex がレビュー: 91.4% から 82.8%（低下）。Claude の自己レビュー: 91.4% のまま変化なし。著者の結論: "the useful pairing is asymmetric: use Claude to review Codex, not the other way around." 対象は 2 モデルのみ。 — [arXiv](https://arxiv.org/abs/2607.21656)
- Song "When Does a Second Model Help? Cross-Model Review in LLM Verification"（arXiv:2610.01471、2026-10-01、v2 は 10-06、単著、プレプリント）。30 成果物、150 件の仕込み誤り、10 条件、900 レビューセッション、3 レビュアーモデル（2 社）。最上位の別モデルと同一モデルの別レビューで F1 に有意差なし（同等とは言えないと著者が明記）。両者の指摘の重なりは Jaccard 41.2%。2 回のレビューで見つけた仕込み誤りは、同一モデル 2 回が 42.7%、同一モデル 1 回＋別モデル 1 回が 56.7%（Holm 補正後 p=.006）。軽量な別モデルは同一モデルを上回らなかった。モデルの違いとレビュアーの能力が交絡しており、別モデルの効果か能力の効果かは区別できない。 — [arXiv](https://arxiv.org/abs/2610.01471)
- 位置づけ論文 "The Specification as Quality Gate: Three Hypotheses on AI-Assisted Code Review"（arXiv:2603.25773）は、生成側と同じ学習上の穴を持つレビュアーは同じものを見逃し、外部の仕様が補うと主張する。仮説の提示で、証拠は小規模（検索結果の要約のみ、原文未確認）。 — [arXiv](https://arxiv.org/html/2603.25773)
- 実務家の見解（Anthropic）: 上記 1 章のとおり、Claude Code Docs は同一モデルでは "a fresh pair of eyes" であって "a smarter answer" ではないとする。Anthropic のハーネス記事は、分離しても評価側が LLM 出力に甘い傾向を残すと述べる。 — [Best practices](https://code.claude.com/docs/en/best-practices)、[Harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps)

### Inferences
- 「別コンテキスト」だけで自己選好バイアスが消える、という研究は見つからなかった。Panickssery らのバイアスは、モデルが自分の出力を認識できることに由来する。同じモデルを別コンテキストで使っても、出力様式の認識は残る可能性がある（推論。直接の検証は見つからない）。
- 別モデルの利点は「異なる誤りを見つける」ことで、単独で見ると同一モデルと同等という結果がある（2610.01471）。別モデルが有利になるかは、組み合わせに依存する（2607.21656 は一方向のみ有利、逆は悪化）。資料では「別コンテキスト＋観点の分離＋検証」を基本とし、別モデルは追加の選択肢として書くのが無理のない扱いである。
- いずれもプレプリントで、レビュー対象はコンテスト問題や合成の誤りが中心。組み込み C のレビューに直接当てはまるとは言えない。

### Gaps
- 「同じモデル、別コンテキスト」と「同じコンテキストでの自己レビュー」を直接比較した研究は見つからなかった（アンカリングを検証した研究は未確認）。
- 2404.13076、2504.03846、2310.01798、2603.25773 は原文の本文を読めておらず、検索結果の要約に基づく。

## 3. AI コードレビューの有効性データと限界

### Takeaway
公表数値はすべてベンダー自身の自己申告で、定義が異なる（実質コメント率、指摘の採用率、修正率）ので比較できない。共通して言えるのは、「人のレビューの代替ではない」「指摘なしは問題なしを意味しない」とベンダー自身が明記している点。

### Cited Findings
- Anthropic Code Review（公表 2026-03-09、Anthropic、組織。ブログ "Bringing Code Review to Claude Code"。https://claude.com/blog/code-review、日本語版 https://claude.com/ja-jp/blog/code-review あり）。原文: "Before, 16% of PRs got substantive review comments. Now 54% do."、"on large PRs (over 1,000 lines changed), 84% get findings, averaging 7.5 issues."、"On small PRs under 50 lines, that drops to 31%, averaging 0.5 issues."、"less than 1% of findings are marked incorrect."、"the average review takes around 20 minutes."、"generally average $15–25"。対象は Anthropic 社内の PR（社内数値）。「誤り」の定義（誰が印を付けるか）は未確認。 — [Anthropic Blog](https://claude.com/blog/code-review)
- Claude Code Docs "Code Review"（https://code.claude.com/docs/en/code-review）の限界の明記。原文: "Code Review uses AI to review code and may miss bugs, security vulnerabilities, or other issues. A review with no findings doesn't mean your code is error-free or secure." また、"a review works from reading the diff and the surrounding code, without building or running your code." 提供は Team／Enterprise プラン、GitHub のみ。 — [Code Review](https://code.claude.com/docs/en/code-review)
- GitHub Blog "60 million Copilot code reviews and counting"（著者 Ria Gopu と David Apirian、公表 2026-03-05。最終 URL https://blog.github.com/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/）。原文: 利用は昨年 4 月の開始から "10X"、"more than one in five code reviews on GitHub"、"more than 12,000 organizations" が全 PR で自動実行、"about 5.1 comments per review"、"In 71% of the reviews, Copilot code review surfaces actionable feedback."（残り 29% は何もコメントしない）、エージェント型への変更で "an initial 8.1% increase in positive feedback"、より高度な推論モデルは "improved positive feedback rates by 6%" で、レビュー遅延は "increased by 16%"。見出しの 60 million は本文に出てこない（見出しのみ）。 — [GitHub Blog](https://blog.github.com/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/)
- GitHub Docs "GitHub Copilot code review"（https://docs.github.com/en/copilot/concepts/agents/code-review）。原文: "Copilot is not guaranteed to spot all problems or issues in a pull request." / "Sometimes it will make mistakes." / "Always validate Copilot's feedback carefully." / "Supplement Copilot's feedback with a human review." 1 回の平均費用の目安は Lite $0.25、Balanced $1.50、Max $10（GitHub Actions 分は含まない）。 — [GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/code-review)
- OpenAI "Scaling code verification"（著者 Maja Trębacz ほか、公表 2025-12-01。https://openai.com/safety-alignment/scaling-code-verification/）。Codex クラウドが全面生成した PR の 36% にコメント。Codex 生成 PR へのコメントの 46% がコード変更につながり、人間生成 PR では 53%。全体では 52.7%。2025 年 10 月時点で外部 PR を 1 日 10 万件超処理。コメントへの反応の 80% 超が肯定的。リポジトリ全体とツールの利用で、差分のみのレビューより再現率と精度の両方が上がる。"modestly reduced recall in exchange for high signal quality and developer trust"。"the reviewer is a support tool, not a replacement for careful judgment."、過信（指摘なしを安全の保証とみなすこと）を重大なリスクとして挙げる。公表が 2025-12 で半年より古い。 — [OpenAI](https://openai.com/safety-alignment/scaling-code-verification/)
- Cursor Bugbot（Cursor Blog "Building Bugbot"、著者 Jon Kaplan、2026-01-15。https://cursor.com/blog/building-bugbot）。解決率（マージ時に AI が、指摘された bug のうち作成者が実際に直したと判定した割合）は、公開後 "from 52% to over 70%"。1 実行あたりの指摘数は 0.4 から 0.7、PR あたりの解決済み bug は約 0.2 から約 0.5。40 回の実験、月 200 万 PR 超。"Run eight parallel passes with randomized diff order" と "Majority voting to filter out bugs found during only one pass." という設計。ベンダーによる自己申告で、後続記事（bugbot-learning、autofix）の 76〜78% 台の数値は検索結果の要約のみで本文未確認。 — [Cursor Blog](https://cursor.com/blog/building-bugbot)
- Cloudflare（2026-04-20、最初の 30 日）。131,246 回のレビュー実行、48,095 件の MR、5,169 リポジトリ。中央値 3 分 39 秒、平均費用 $1.19（中央値 $0.98）、指摘総数 159,103 件（約 1.2 件／回）。誤検知率は記事に記載なし。原文: "This isn't a replacement for human code review, at least not yet with today's models." — [Cloudflare Blog](https://blog.cloudflare.com/ai-code-review)
- Claude Code Docs の注意: レビュアーに「問題を探せ」と頼むと必ず何かを見つけるため、全指摘を直すと不要な抽象化やテストが増える（1 章の引用）。REVIEW.md の例には "Report at most five Nits per review." などノイズ対策がある。 — [Customize Code Review](https://code.claude.com/docs/en/code-review-customize)
- CodeRabbit、学術ベンチマーク（検出率の比較）: 今回、一次情報の原文は確認できていない。

### Inferences
- 数値の定義が、「実質コメントのある PR の割合」（Anthropic）、「実行可能な指摘が出たレビューの割合」（GitHub）、「作成者が修正した割合」（OpenAI、Cursor）と異なる。資料で並べるなら、定義を併記し、「検出率」「誤検知率」として一般化しない。
- 「指摘なし」の多さ（GitHub は 29% でコメントなし）は、静かにする設計（精度優先）の結果であり、見逃しがないことを意味しない（OpenAI の過信への警告と整合）。

### Gaps
- 独立した第三者による検出率・誤検知率の評価（論文、ベンチマーク）は、一次情報の原文で確認できなかった。CRJudgeBench（arXiv:2609.37216）が検索に出たが未確認。
- C 言語・組み込み向けの有効性データは見つからなかった。
- Anthropic の "less than 1% incorrect" の判定方法は未確認。

## 4. AI レビューの実践パターンと機能名（2026-12 時点）

### Takeaway
現在の製品は、(1) 観点別・複数のレビュアーを並列で動かす、(2) 指摘を検証して誤検知を落とす、(3) リポジトリのルールファイルで観点とノイズを調整する、(4) PR で自動起動またはコメントで起動、(5) PR 前にローカルで実行、の組み合わせで構成されている。

### Cited Findings
- Claude Code（クラウド）Code Review: 4 段階。原文: "Find: several agents examine the diff and the surrounding code in parallel." / "Verify: a verification step checks the candidate findings against the code and filters out false positives." / "Rank" / "Post"。指摘は重大度順のインラインコメント、要約、"Claude Code Review" という名前のチェックランで PR に出る。"By itself, a review doesn't approve or block the pull request." レビュー深さは Quick／Standard／Deep。既定は正確性（"focuses on correctness: bugs that would break production"）。`@claude review` コメントで起動。REVIEW.md はベースブランチ／既定ブランチから読み、PR 自身の変更からは読まない。 — [Code Review](https://code.claude.com/docs/en/code-review)、[Customize](https://code.claude.com/docs/en/code-review-customize)
- Claude Code のローカル: `/code-review`（別名 `/review`、組み込みスキル）。PR 番号、ブランチ、パス、コミット範囲を指定可能。`--fix`（修正を反映）、`--comment`（PR に投稿）、努力レベル low〜max（"At `low`, the review reports the findings it's most confident in, so you see fewer false positives. From `medium` through `max`, the review broadens coverage."）。`ultra` はクラウドの Ultrareview。`/eval-builder` で過去のバグに対する検出を測定。自前のレビュアーは、サブエージェントまたはスキルで作る。CLAUDE.md と REVIEW.md に従う。 — [Review locally](https://code.claude.com/docs/en/code-review-local)
- Claude Approvals（公開ベータ、Team／Enterprise、GitHub）。`.claude/approvals.yml` で、パスごとに必要な人数（seats）と、Claude が承認してよい範囲を設定する。原文の例: "you can require two people for billing code, and one person for test fixtures once Code Review passes."（"claude: comments"＝Claude は承認しない、"claude: approves"＝Code Review が通れば Claude が承認可）。`seats: 0` では人のレビューなしでマージ可能と明記されている。 — [Claude Approvals](https://code.claude.com/docs/en/approvals)
- Claude Code の比較表（公式）: Code Review（PR 起動、Anthropic 基盤）／`/code-review`（手元）／Ultrareview（クラウドサンドボックス）／GitHub Actions・GitLab CI の自前 CI／自作のサブエージェントやスキル。 — [Code Review](https://code.claude.com/docs/en/code-review)
- GitHub Copilot code review: エージェント型（ツール呼び出し）で、リポジトリ全体の文脈を取得し、GitHub Actions で実行。2026-03-05 に変更。既定では、PR に Copilot を割り当てたときだけレビューする（自動レビューは設定で可能）。カスタム指示は、リポジトリに置く自然言語のファイル。2026-06-18 の changelog で AGENTS.md 対応（題名のみ確認、本文未取得）: https://github.blog/changelog/2026-06-18-copilot-code-review-agents-md-support-and-ui-improvements 。 — [GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/code-review)、[GitHub Blog](https://blog.github.com/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/)
- Copilot コーディングエージェント: PR 作成前に Copilot code review で自己レビューし、反復し、その後に人のレビューを依頼する（1 章の引用）。2025-10-28 の changelog の題名 "Copilot coding agent now automatically validates code security and quality"（検索結果のみ）。 — [GitHub Blog](https://blog.github.com/ai-and-ml/github-copilot/whats-new-with-github-copilot-coding-agent/)
- OpenAI Codex: `/review`（ローカル、4 プリセット）、GitHub では `@codex review` コメントまたは自動レビュー。P0／P1 のみ指摘するとの記述は検索結果の要約（公式 docs の原文は未確認）。 — [Codex CLI](https://learn.chatgpt.com/docs/codex/cli)
- Cursor Bugbot: 8 回の並列パス＋多数決（上記 3 章）。
- 観点別の分担の実例: Cloudflare は最大 7 つの専門レビュアー（セキュリティ、性能、コード品質ほか）と、結果を統合・重複排除する coordinator（上記 1 章）。
- レビュー観点をスキルとして与える: Claude Code の REVIEW.md から `@.claude/skills/<folder>/SKILL.md` を取り込める（"Include a skill file"。上限 30,000 バイト、8 件まで）。取り込まれるのは SKILL.md の本文のみで、frontmatter、`!` コマンド、$ARGUMENTS、リンク先ファイルは反映されない。 — [Customize Code Review](https://code.claude.com/docs/en/code-review-customize)
- 日本語の一次情報: Cloudflare 日本語版ブログ（上記）が確認できたものの、国内企業のテックブログの一次情報は、今回、原文確認まで至っていない（atama plus の Zenn 記事 https://zenn.dev/atamaplus/articles/resolve-review-bottleneck が検索に出たが未読）。

### Inferences
- 組み込み C 開発の資料としては、「ローカル（commit 前、`/code-review` など）」と「PR（Copilot code review、Claude Code Review の自動起動）」の 2 段で示すと、両者の公式機能で説明できる。
- 観点別レビュアー、検証、ルール／スキルでの観点指定は、製品の機能として確認できた事実。ただし「観点別に分けるほうが精度が上がる」ことを示す定量データは、今回見つかっていない。

### Gaps
- Copilot code review の最新の機能（2026-06〜11 の changelog 本文）は題名のみ。Copilot のカスタム指示ファイル名（copilot-instructions.md、*.instructions.md）の原文は未確認。
- Codex の GitHub 連携ページ（https://developers.openai.com/codex/integrations/github）は未取得。
- Jules は未確認。

## 5. AI レビューと人のレビューの分担、人のレビューを減らした事例と条件

### Takeaway
各社の公式見解は一致して「AI は人の代替ではなく補助。承認は人」である。ただし Anthropic は、リスクの低い変更では人数を減らす設定（Claude Approvals）を機能として提供し始めており、人のレビューを減らす条件はポリシーで明示的に決める設計になっている。人のレビューを減らして品質が保たれた、という実証データは見つからなかった。

### Cited Findings
- Anthropic: Code Review は "does not approve" と、承認は人の判断と明記（ブログ。https://claude.com/blog/code-review）。docs は "By itself, a review doesn't approve or block the pull request." — [Anthropic Blog](https://claude.com/blog/code-review)、[Code Review](https://code.claude.com/docs/en/code-review)
- Anthropic の Claude Approvals: リスクの高い変更は多く、定型の変更は少なく人を要求する。"Use Approvals to set how many people have to approve a change, with more on risky changes and fewer on routine ones." 条件はパス、変更行数、作成者、対象ブランチなどの事実と、変更のリスクを問う分類器の判定。"A condition can't read CI results, so keep CI as its own required check in GitHub." 観察モード（observe mode）で、本番適用前にポリシーの判定を確認できる。 — [Claude Approvals](https://code.claude.com/docs/en/approvals)
- GitHub: "Supplement Copilot's feedback with a human review." — [GitHub Docs](https://docs.github.com/en/copilot/concepts/agents/code-review)。GitHub 事例（General Motors、Suvarna Rane）: "Copilot code review handles pull request reviews and summaries, allowing teams to focus on more complex tasks."（ベンダーのブログに載った顧客の発言） — [GitHub Blog](https://blog.github.com/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/)
- OpenAI: "the reviewer is a support tool, not a replacement for careful judgment." 過信のリスク。 — [OpenAI](https://openai.com/safety-alignment/scaling-code-verification/)
- Cloudflare: AI が一次レビューを行い、人が上書きできる。"This isn't a replacement for human code review, at least not yet with today's models." 人が "break glass" とコメントすると承認を強制でき、30 日間で 288 回（MR の 0.6%）使われた。 — [Cloudflare Blog](https://blog.cloudflare.com/ai-code-review)
- Copilot コーディングエージェント: AI が自己レビューと反復をしたうえで、人のレビューを依頼する順序（1 章の引用）。 — [GitHub Blog](https://blog.github.com/ai-and-ml/github-copilot/whats-new-with-github-copilot-coding-agent/)
- 日本語の二次情報: CodeRabbit のガイド（人が確認するのは計画の承認とマージ前の PR レビューの 2 点）、atama plus の記事（セルフチェック不足の PR はレビュー負荷を上げる）は検索結果の要約のみ。原文未確認。 

### Inferences
- 「AI が一次レビュー、人は承認と設計判断」という分担は、各社の記述と整合する。ただし「設計判断は人」と明記した一次情報は見つかっておらず、資料の主張にするなら別途根拠が要る（各社の記述は「判断の代替ではない」止まり）。
- 人のレビューを減らす場合の条件として、公式機能から言えるのは、(1) 変更のリスクをパスなどで区分する、(2) CI を別の必須チェックにする、(3) 観察モードで先に検証する、の 3 点（Claude Approvals の設計）。実績としての効果は未確認。

### Gaps
- 人のレビューを減らした事例（減らした範囲、条件、品質への影響を測ったもの）は、一次情報で見つからなかった。Cloudflare の "break glass" は人が AI に上書きされる例ではなく、AI の指摘を人が上書きする例。
- AI レビューの導入によるレビュー時間や欠陥流出の変化を、第三者が測った研究は見つからなかった。
