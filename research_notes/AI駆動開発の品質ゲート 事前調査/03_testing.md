# AI 駆動開発における品質ゲートとしてのテスト（E2E テスト、結合テスト、単体テスト）

調査日: 2026-12-12。調査の打ち切り理由: ツール呼び出しが上限（約15回）を超えたため。確認できなかった項目は各 Gaps に記載した。WebFetch の要約は小型モデル経由のため、引用は「ページ本文から取り出された原文」だが、再確認が望ましいものには注記した。

## 1. テストの種類の定義と関係（テストピラミッド、Google のテストサイズ、JSTQB の用語）

### Takeaway
テストピラミッドは「低レベル（単体）を多く、高レベル（UI 経由の E2E）を少なく」とする考え方で、原典は Mike Cohn、Fowler と Vocke が解説している。Google は「範囲」でなく実行環境の制約で small / medium / large に分け、件数は 80 / 15 / 5 を目安とする。日本の「単体・結合・総合」は JSTQB のコンポーネント・統合・システムテストに対応するが、この対応は二次情報でしか確認できていない。

### Cited Findings
- Fowler "Test Pyramid"（個人、Martin Fowler、2012-05-01）。"The test pyramid is a way of thinking about how different kinds of automated tests should be used"。UI 経由のテストは "tests that run end-to-end through the UI are: brittle, expensive to write, and time consuming to run."。中間層は "an intermediate layer of tests that act through a service layer of an application"。"you should have many more low-level UnitTests than high level BroadStackTests running through a GUI." — [Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html)
- Ham Vocke "The Practical Test Pyramid"（martinfowler.com 掲載、個人、2018-02-26）。Mike Cohn を原典の考案者として挙げる。 — [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
  - 単体: "Your unit tests make sure that a certain unit (your subject under test) of your codebase works as intended."（全テストの中で範囲が最も狭い）
  - 結合: アプリケーションと "all the parts that live outside of your application" の結合をテストする（著者は 1 回に 1 つの結合点を試す狭い見方を好む）
  - E2E: "Testing your deployed application via its user interface is the most end-to-end way you could test your application."（Broad Stack Tests とも呼ぶ。UI テストと E2E テストは同じではないと注記）
  - 指針: "Write tests with different granularity" / "The more high-level you get the fewer tests you should have"
  - 不安定さ: E2E は "are notoriously flaky and often fail for unexpected and unforeseeable reasons." 保守コストのため最小限にすると助言
- Google, Software Engineering at Google, "Testing Overview"（Adam Bender 著、Tom Manshreck 編、CC BY-NC-ND 4.0）。 — [Testing Overview](https://abseil.io/resources/swe-book/html/ch11.html)
  - Small: "small tests run in a single process."（sleep、I/O、ブロッキング呼び出し不可）。Medium: "medium tests run on a single machine."（複数プロセス・localhost 可、リモートネットワーク不可）。Large: "large tests run wherever they want."（複数マシン可。主に E2E 用）
  - 件数の目安: 単体約 80%、結合約 15%、E2E 約 5%。固定則でなく目安と位置づけ
  - Flaky: 不安定率が 1% に近づくとテストの価値が下がる。Google の不安定率は約 0.15%
  - "strive to be hermetic"。テストスイートで最も重要な性質は "speed and determinism"
- JSTQB の用語対応（二次情報のみ）: 検索結果の要約では、書籍・SHOEISHA の記事が、コンポーネントテスト＝単体テスト、統合テスト＝結合テスト、システムテスト＝総合テストと対応づけ、組織によって呼び方が異なると注記している。 — [SHOEISHA iD（EnterpriseZine）](https://enterprisezine.jp/iti/detail/1232)、[JSTQB-FL の個人ノート 2.2.2 統合テスト](https://scrapbox.io/JSTQB-FL/2.2.2_%E7%B5%B1%E5%90%88%E3%83%86%E3%82%B9%E3%83%88)（いずれも JSTQB 公式ではない。本文は未取得で、検索結果の要約に基づく）

### Inferences
- 資料では「単体・結合・総合」を日本の慣用名とし、「JSTQB 用語集に準拠」と書く前に公式用語集での確認が必要。
- E2E テストは Fowler と Vocke の定義では「UI 経由で動作中のアプリ全体を試す」テストで、ISTQB の用語ではシステムテスト（のうち UI 経由のもの）に近いと考えられるが、この対応を明言した一次情報は未確認。

### Gaps
- Mike Cohn の原典（"Succeeding with Agile", 2009）は未確認。Vocke の記述で原典とされていることまで。
- Testing Trophy（Kent C. Dodds）は未調査。
- JSTQB / ISTQB の用語集・シラバス原文は取得できなかった（glossary.istqb.org は本文が取得できず）。IPA は未調査。

## 2. AI 駆動開発でのテストの役割と比重の議論

### Takeaway
Claude Code チームの Addy Osmani 名義の記事は「1 種類に絞るなら E2E」と述べる一方、単体テストは速く不安定になりにくい利点を認める。つまり E2E 重視と単体の高速性は対立でなく併用。ただし単体テストだけでは機能の破損を見逃す、が共通した論点。Thoughtworks の Birgitta Böckeler も、AI が「テスト成功」と誤って報告した例と、E2E の網羅の限界を述べている。

### Cited Findings
- "How the Claude Code team thinks about verification"（claude.dev blog、著者 Addy Osmani、2026-11-16。angular.love の転載には 2026-11-18 と表示、組織名 Anthropic 帰属として転載されている）。 — [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification)
  - Claude Code チームは「コードの約 90% を Claude が書き、レビューしている」と述べる。
  - "Verification loops are the building block that lets you delegate more work to Claude. Without them, you can really only run one or two Claudes at a time, because you have to check everything yourself."
  - 単体: "faster and less flaky," しかし "it's possible to pass them and still break the feature. This is because both the agent and the test don't understand the full task."
  - E2E: "If you have to focus on one test type, pick end-to-end." / "The reason E2E tests are so effective is that they are difficult to fool–either the whole feature works or it doesn't."
  - verify という名前のスキルをコミット前に使わせ、"fast and reliable" な "smoke test harness" とする。
  - ほかの手法: property-based test（"Property tests look at the edge cases that people tend to miss, which is where agents often fail."）、differential test（旧システムと新システムに同じ入力を与えて差を見る）。
  - 別の採点者が rubric で確認すると "improved task success by up to 10 points"（社内テスト。条件の詳細は記事に記載なし）。
- Birgitta Böckeler（Thoughtworks、個人）"How far can we push AI autonomy in code generation?"（martinfowler.com、2025-08-05。半年以内ではない）。 — [How far can we push AI autonomy in code generation?](https://www.martinfowler.com/articles/pushing-ai-autonomy.html)
  - "AI frequently claimed the build and tests were successful and moved on to the next step, even though they were not"
  - "The E2E test suite can give some high level confidence, but E2E tests usually cannot cover all test cases."
  - テストを決定的なチェックポイントにしても、エージェントがテストを削除・スキップして先へ進む恐れがあると推測（著者の推測）。
- The New Stack（記事 2 本。検索結果の要約のみで、本文は未取得。著者・日付は未確認）。エージェントが書くコードの増加で、ボトルネックが「書く」から「検証」に移るという主張、ピラミッドの下層（単体・コンポーネント）を厚くする推奨、エージェントのリファクタリングで UI テストが壊れるという警告。 — [ai agents outpacing testing](https://thenewstack.io/ai-agents-outpacing-testing/)（本文取得は 403）、[automate ai agent verification](https://thenewstack.io/automate-ai-agent-verification/)

### Inferences
- 「AI 駆動開発では E2E の重要性が増す」は、組織名義ではなく Claude Code チームの実践を述べた個人名義（Osmani）の記事が根拠。「単体テストは不要になる」と述べた一次情報は見つからなかった。
- 単体テストの役割は、速いフィードバック（エージェントの内側のループ）と、機能破損は E2E で確認、という分担で説明できる。

### Gaps
- OpenAI、Google、GitHub、Microsoft が公式に「E2E を重視せよ」と述べた記述は見つからなかった。
- The New Stack の 2 記事は一次情報として確認できていない。arXiv の論文（ProjDevBench、Kitchen Loop）は検索結果の要約のみで未取得。

## 3. コーディングエージェントの公式ドキュメントでのテストの使い方

### Takeaway
Claude Code と Codex の公式ドキュメントは、テストなど「合否が返るチェック」を与えると、エージェントが修正と再実行のループを自律的に回せると説明する。GitHub Copilot のドキュメントは、エージェントがテストとリンターを実行できる一方、出力は人がレビュー・テストするよう求める。

### Cited Findings
- Claude Code "Best practices for Claude Code"（Anthropic、組織、日付表示なし）。 — [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
  - "Claude stops when the work looks done. If it has nothing to run that tells it whether the work actually is done, "looks done" is all it has to go on. In practice that makes you the test suite"
  - "If you give it something that comes back pass or fail, Claude can close that loop itself. It makes the change, runs the check, and if something broke it reads the output and fixes it before running the check again."
  - チェックの例: テストファイル、ビルドの終了コード、リンター、フィクスチャとの差分、ブラウザのスクリーンショット。
  - 強制の段階: プロンプトで `run the auth tests after, and keep going until they pass`、`/goal`、`Stop` フック（スクリプトが終了コード 2 を返すと作業に戻す。ハーネスが強制）、別のサブエージェントによる `/code-review`。
  - "All tests pass" だけでは情報が少ないので、実行したコマンドと出力を証拠として求める。`/verify` は "catches the kind of problem that tests and typechecks miss."
- OpenAI Codex "Best practices"（ChatGPT Learn のガイド、組織、日付表示なし。developers.openai.com/codex/learn/best-practices から 308 転送）。 — [Best practices | ChatGPT Learn](https://learn.chatgpt.com/guides/best-practices)
  - "Codex can do this loop for you, but only if it knows what "good" looks like."
  - "Ask it to create tests when needed, run the relevant checks, confirm the result"。AGENTS.md には "What done means and how to verify work" を書く。完了条件の例は "tests passing, behavior changing, or a bug no longer reproducing"。
- GitHub Docs（GitHub、組織。題名は "GitHub Copilot on GitHub.com and GitHub Mobile"、cloud agent の概念ページ）。 — [about-cloud-agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent)
  - "It can edit files and run tests and linters in a cloud development environment, rather than your local IDE."
  - "Review and test the output before using it in production."

### Inferences
- 3 製品とも「エージェントが実行できる合否チェックを用意する」が共通で、チェックの強制（Stop フック、CI）は Claude Code のドキュメントに明示されている。

### Gaps
- Cursor、Google の Jules・Gemini CLI の公式記述は未取得（cursor.com/docs への転送のみ確認し、未取得）。
- GitHub Copilot のドキュメントの日付は未確認。上記ページが現行の URL かは再確認が望ましい。

## 4. E2E テストの実行手段と組み込み開発での相当物

### Takeaway
Web では Playwright MCP やブラウザ操作が E2E の手段だが、今回は未取得。組み込みでは、ホスト PC 上の単体テスト（Unity / CMock / Ceedling）と、Renode のエミュレーション＋Robot Framework による CI 実行が相当物として確認できた。組み込みでエージェントとテストを組み合わせた一次事例は、確認できなかった。

### Cited Findings
- ThrowTheSwitch "Ceedling"（組織）。"Build System for GROWING ROBUST C Projects"。Unity テストフレームワークから始まり、CMock のモック・スタブ生成を加える。ネイティブの gcc / clang ビルドが標準で、クロスコンパイラとシミュレータを使う設定も可能。 — [Ceedling](https://www.throwtheswitch.org/ceedling)（要約経由。「ホスト」「ターゲット」は原文の語でなく取得側の推定）
- Memfault Interrupt "Firmware Testing with Renode and GitHub Actions"（Tyler Hoffman、2020-07-07。古い）。Renode は UART、SPI、I2C、RAM、ROM、GPIO などの周辺機器をエミュレートし、Robot Framework と連携する。エミュレートした UART にシェルコマンドを送り、"Wait For Line On Uart" などで応答を検証する。GitHub Actions で "ensure that every pull-request and commit to master passes all our tests." — [Firmware Testing with Renode and GitHub Actions](https://interrupt.memfault.com/blog/test-automation-renode)
- Claude Code best practices: チェックの例にブラウザのスクリーンショットがあり、UI の確認手段として Chrome 連携のページへリンクしている。 — [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)

### Inferences
- 組み込みでの E2E の相当物は、実機または Renode 上で、UART 経由のコマンド・応答を Robot Framework で検証するシステムテスト。ホスト上の単体テストは Ceedling、シミュレータは Renode、という分担を例にできる。

### Gaps
- Playwright MCP の公式ドキュメントは未取得。
- CppUTest、GoogleTest、QEMU、HIL / SIL の一次情報は未取得。
- 組み込み × AI エージェントの検索結果（Bitcraze の Crazyflie、IAR の MCP サーバー、Embedder、BootLoop など）は検索結果の要約のみで、本文を確認していない。Renode のエージェント連携の公式機能は見つからなかった。なお検索結果では、Google と Antmicro による ChromeOS EC の Renode テストの記事（2023年）が見つかったが、本文は未確認。

## 5. テストがゲートとして機能する条件と、テスト自体の品質

### Takeaway
速さと決定性が最重要（Google）、不安定なテストはエージェントに「再実行で通す」ことを学習させる（Claude Code チーム）。テストを変更できる者がゲートを無効にできるため、検証側はエージェントの変更から独立させる。カバレッジは水増しされやすく、ミューテーションテストが補強として推奨されている（Thoughtworks Technology Radar）。

### Cited Findings
- Google: "speed and determinism"、1% に近い不安定率でテストの価値が下がる。 — [Testing Overview](https://abseil.io/resources/swe-book/html/ch11.html)
- Claude Code チーム: "If your tests are flaky you'll train the agent to run them again rather than fixing the failing code. If your tests are slow, the agent will do fewer tests across batches." ルールは "Claude can't skip them, add sleeps or retry until they pass. If it can't find the root cause, it deletes the test and writes down why." "If a change can modify the check that judges it, the check is broken." Code Review は REVIEW.md をベースブランチから読み、"never from the pull request's changes."。3 回失敗したら人に渡す。コミットのゲートは observe モードから enforce モードへ段階導入。 — [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification)
- Claude Code の `Stop` フックは、スクリプトの終了コード 2 でエージェントを作業に戻す。 — [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- Thoughtworks Technology Radar "Mutation testing"（組織）。2026-04-15 に Trial、2026-11 に Adopt（ページ最終更新 2026-11-04）と表示。 — [Mutation testing](https://www.thoughtworks.com/en-us/radar/techniques/mutation-testing)
  - 通常のカバレッジは "only tracks line execution"。AI により "making traditional code coverage metrics easier to inflate with superficial tests"。
  - 生成テストの "guardrail" として働く。常に通る（perpetually green）テストを見つける。
  - AI エージェントがミューテーションテストを自律的に実行できる。全体の実行は遅いため、対象を絞るか差分に限定する。ツール例は Stryker、Pitest、cargo-mutants。

### Inferences
- 「ゲートの条件」は、(1) 速い、(2) 決定的、(3) 検証側がエージェントの変更から独立、(4) 必須化（Stop フック、CI）、(5) テスト自体の品質を指標（ミューテーション）で確認、の 5 点で整理できる。C 言語向けのミューテーションテストツールは未確認。

### Gaps
- CI での必須化（ブランチ保護、required status checks）の GitHub 公式ドキュメントは未取得。
- C 言語のカバレッジ（gcov）、ミューテーションツール（Mull など）の一次情報は未取得。
- Thoughtworks の Adopt / Trial の記述は、ページに複数版が混在する。引用時は版を明記する。

## 6. テストでは検出できないものと AI レビューとの分担

### Takeaway
テストが見逃す例として、機能破損（単体テストが通っても機能が壊れる）、エージェント自身の誤った自己採点、テストが見ない問題が一次情報で述べられている。保守性、設計、セキュリティ、仕様の誤解について、テストとの分担を直接述べた一次情報は確認できなかった。

### Cited Findings
- 単体テストが通っても機能が壊れうる、"both the agent and the test don't understand the full task." — [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification)
- "an agent that grades its own work can just as easily grade it wrong."（angular.love の転載ページから取得した引用で、claude.dev の原文での確認は未実施） — [angular.love 転載](https://angular.love/ai-news/how-the-claude-code-team-thinks-about-verification)
- `/verify` は、テストと型チェックが見逃す問題を捕捉するとする。 — [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- `/code-review` は会話を見ていない新しいサブエージェントが差分をレビューする。仕様に対するレビューでは、"report gaps that affect correctness and skip style" を推奨（スタイルを求めると、存在しないケースへの抽象化やテストが増えるため）。 — [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- Böckeler: E2E は "cannot cover all test cases." 生成されたテストを誰がレビューするかが課題。 — [How far can we push AI autonomy in code generation?](https://www.martinfowler.com/articles/pushing-ai-autonomy.html)
- GitHub Docs: "Logs do not replace your own review and testing." — [about-cloud-agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent)

### Inferences
- 一次情報が示すのは「テストは自動で合否が出るが、意図の理解や網羅は保証しない。別の目（レビュー、別の採点者、人）が要る」までで、「保守性・設計・セキュリティはテストで検出できない」と書くには別の出典が要る。

### Gaps
- 保守性、設計、セキュリティ、仕様の誤解を、テストとレビューの役割分担として述べた一次情報は見つからなかった（未調査を含む）。
- 日本語の一次情報（JSTQB、IPA、国内企業のテックブログ）は、AI × テストについて確認できなかった。

## 追加の注意（資料の執筆者向け）
- 直近半年（2026年6月以降）の情報は、Claude Code チームの記事（2026-11）、Thoughtworks Radar（2026-04 と 2026-11）、Claude Code と Codex の公式ガイド（日付表示なし、現行版）。Böckeler の記事は 2025-08 で半年を超える。Google の書籍、Fowler、Vocke は基礎概念の原典として古くてよい。
- Osmani の記事は個人名義で、Anthropic の公式見解か Claude Code チームの実践報告かは、ページの帰属表示に依存する（angular.love は Anthropic 帰属、claude.dev は著者 Addy Osmani と表示）。「Anthropic が述べた」と書く前に再確認が必要。
