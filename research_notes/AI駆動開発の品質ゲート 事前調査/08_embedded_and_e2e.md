# 組み込み C のテスト環境と AI エージェント、Web の E2E、レビューとの分担（補足調査）

調査日: 2026-12-12。03_testing.md の Gaps のうち未確認だった項目を調べた。ツール呼び出しは約20回。WebFetch の要約は小型モデル経由のため、引用は「ページ本文から取り出された原文」だが、公表日はページに記載のないものが多い。確認できなかった項目は各 Gaps に記載した。

## 1. 組み込み C の単体テストをホスト PC で実行する手段（Unity / CMock / Ceedling、CppUTest、GoogleTest）

### Takeaway
各公式サイトは「C 向けのテストフレームワーク」「モック生成」「組み込みでよく使われる」とは述べているが、「ホスト PC 上で実行できる」「ハードウェアをモックに置き換える」とは書いていない（トップページ・概要ページの範囲）。この2点は公式サイトの原文では裏付けられなかったため、資料に書くなら別の一次情報（公式ガイドや書籍）で確認が必要。

### Cited Findings
- Unity: "Unity (or sometimes "Unity Test") Is a unit-testing framework for C." / "From tiny embedded microcontrollers to 64-bit behemoths, this framework has got your C development needs covered." — [Throw The Switch](https://www.throwtheswitch.org/)（発行元 ThrowTheSwitch.org、著作権表記は Mark VanderVoord & Mike Karlesky、© 2026、公表日の記載なし）
- CMock: "CMock is a mock and stub framework for C development." / "...automatically turn your header files into mockable interfaces for proper interaction testing!" — 同上
- Ceedling: "Ceedling (now officially in version 1.0) brings our other tools together into an intuitive but powerful testing experience." / "automates test and release builds, collects results, and connects to your favorite quality tools." — 同上
- CppUTest: "CppUTest unit testing and mocking framework for C/C++" / "CppUTest is a C /C++ based unit xUnit test framework for unit testing and for test-driving your code." / "frequently used in embedded systems but it works for any C/C++ project." — [CppUTest](https://cpputest.github.io/)（プロジェクトのサイト、日付の記載なし）
- GoogleTest: "GoogleTest is Google's C++ testing and mocking framework." 組み込みやホスト実行への言及はない — [GoogleTest User's Guide](https://google.github.io/googletest/)（Google）

### Inferences
- 「ホスト PC で実行」は、3つのサイトのトップページでは述べられていない。ThrowTheSwitch の個別ドキュメント（Ceedling ガイド、CMock のドキュメント）には書かれている可能性があるが、今回は未取得。
- GoogleTest は C++ のフレームワークであり、C のコードを C++ のテストから呼ぶ使い方になる。この点は公式の記述では確認していない（推測）。

### Gaps
- 「ホスト PC 上で実行する」「ハードウェアをモックに置き換える」を述べた公式の原文は未取得（Ceedling の GitHub ドキュメント、CMock のドキュメント、CppUTest のマニュアル、James Grenning『Test-Driven Development for Embedded C』が候補）。

## 2. 実機なしの結合・E2E テスト（QEMU、Renode）、HIL / SIL の定義

### Takeaway
Renode は公式ドキュメントで Robot Framework 連携、CI での実行、UART の出力待ちのキーワードを説明している。QEMU の「About」ページは、ボード全体の仮想モデルを述べるが、テストや CI には触れていない。HIL / SIL の原典・規格の定義は取得できず、ベンダー資料（MathWorks、NI など）の検索結果の要約までしか確認できていない。

### Cited Findings
- Renode の概要: "Renode is Antmicro's open source development framework for emulating complex computer systems" / "Integrate simulation into CI/CD pipelines to perform repeatable testing, catch regressions early" / "without the need for physical hardware" / "800+ peripheral models" "Available out-of-the-box" — [Renode | Antmicro](https://antmicro.com/platforms/renode/)（Antmicro、© 2026、公表日なし。renode.io は301でこの URL に転送される）
- Renode のテスト: Renode は "very well suited to be a part of an automated tests scenario"、"integrated with the Robot Framework testing suite"。CI サーバー上でバックグラウンド実行できること、UART について "waiting for a specific line to appear on UART" と "waiting for the lack of output on UART" のキーワードを提供することが述べられている — [Testing with Renode](https://renode.readthedocs.io/en/latest/introduction/testing.html)（Renode プロジェクトのドキュメント、発行元の明記なし、日付なし）
- Renode のテスト API の参照ページが存在し、"Wait For Bytes On Uart" などのキーワードがある（検索結果の要約のみ。ページ本文は未取得） — [Renode testing API](https://renode.readthedocs.io/en/latest/basic/renode-testing-api.html)
- Renode と GitHub Actions の事例（2020年）: "Renode emulates many peripherals of the board, including the UART, SPI, I2C, RAM, ROM, and GPIO's." / "every pull-request and commit to master passes all our tests" / "We can interact with it exactly as if it was connected to our computer over USB serial!" — [Firmware Testing with Renode and GitHub Actions](https://interrupt.memfault.com/blog/test-automation-renode)（Tyler Hoffman、Interrupt（Memfault のブログ）、2020-07-07。個人著者、古い情報）
- Antmicro の GitHub Action（renode-test-action）が存在する（検索結果の要約のみ、本文は未取得） — [Renode GitHub Action for automated testing on simulated hardware](https://antmicro.com/blog/2024/10/renode-github-action-for-automated-testing-in-simulation)（2024年10月）
- QEMU: "QEMU is a generic and open source machine emulator and virtualizer." / "The most common is for System Emulation, where it provides a virtual model of an entire machine (CPU, memory and emulated devices) to run a guest OS." テストや CI への言及はこのページにない — [About QEMU](https://www.qemu.org/docs/master/about/index.html)（QEMU プロジェクト、日付なし）
- HIL（ベンダー資料の検索結果の要約）: 実際のコントローラーを、リアルタイムのシミュレーションに接続して検証する手法。"A key advantage of HIL testing is that it checks the software on the real-world electronics hardware it will run on when deployed." — [MathWorks, Hardware-in-the-Loop (HIL)](https://www.mathworks.com/discovery/hardware-in-the-loop-hil.html)（ベンダー、検索結果の要約のみ。本文は未取得）
- SIL（同上）: コンパイル済みの制御コードを、対象ハードウェアなしのシミュレーション環境で実行する手法。HIL より開発の早い段階で使う — 同上（要約のみ）

### Inferences
- 組み込み C の結合テスト・E2E テストの「実機なし」の手段として、Renode（UART の出力を待つ Robot Framework のテストを CI で実行）は公式ドキュメントで裏付けられる。QEMU は公式ページの範囲ではエミュレーターの説明までで、テスト用途の記述は未確認。
- 仕様の観点では、SIL はシミュレーション上での実行、HIL は実機を使う実行と整理できるが、定義の出典はベンダー資料であり、規格や公的資料ではない。

### Gaps
- HIL / SIL の定義の原典・規格（IEEE、ISO 26262 など）・公的資料は取得できなかった。上記はベンダー資料の検索結果の要約。IEEE の推奨プラクティスの検索結果は、番号・年が不明瞭で採用していない。
- QEMU の公式ドキュメントで、CI やテスト自動化（UART の標準入出力、`-nographic` など）を述べた箇所は未取得。
- Renode のドキュメントに日付はなく、現行バージョンの確認はしていない。

## 3. 組み込み開発で AI エージェントにテストを実行させ自己修正させた一次事例、MCP サーバー

### Takeaway
2026年に公表された、AI エージェントが実機をデバッグするための MCP サーバーは複数ある（IAR C-SPY、J-Link 向け）。ただし、エージェントがテストを実行して失敗から自己修正した事例を、一次情報で具体的に示したものは確認できなかった。Memfault、Golioth、Zephyr、Wind River、ルネサス、NXP、ST、Arm、国内企業の公式情報は、今回は取得できていない。

### Cited Findings
- IAR の C-SPY デバッガーを MCP サーバーとして公開: "exposes the C-SPY Debugger to your agent as tools." / "start a session, run and halt the target, set breakpoints and watchpoints" / "the stack and locals" / "registers and memory"。応答は "structured and carry machine-readable error codes, so when something fails, the agent can recover instead of looping." 同じスクリプトの論理が "a repeatable firmware test, including hardware-in-the-loop setups" になる（cspy-py の pytest プラグイン）。記事は、エンジニアがエージェントの見つけたものと書いたテストをレビューすべきだと述べている — [How to Use AI Agents for Embedded Development with IAR Tools](https://www.qt.io/software-insights/how-to-use-ai-agents-for-embedded-development-with-iar-tools)（Niklas Källman、The Qt Company の Software Insights、2026-10-30。個人著者、掲載媒体は Qt Group。IAR 製品の解説記事で、エージェントが失敗から自己修正した具体例の記述はない）
- J-Link のデバッグプローブ用 MCP サーバー（dbgprobe-mcp-server）: "From the agent's perspective, it's a single tool call: flash and continue." エージェントは CPU の停止、メモリ・レジスタの読み取り、ブレークポイント、RTT ログの読み取りができる。記事の説明は "Set a breakpoint, wait for it to trigger, inspect the stack, read the peripheral registers, form a hypothesis, test it." という想定の手順であり、失敗して再試行する実例は載っていない。作者が自作ツールを紹介する記事 — [Let the AI Out: Giving the AI Agent a Hardware Debug Probe](https://es617.dev/2026/03/01/debug-probe-mcp-server.html)（Enrico Santagati、個人ブログ、2026-03-01。es617.github.io から転送）
- 検索結果の要約のみ（本文は未取得、一次情報として未確認）: シリアル用 MCP サーバー（[es617 のブログ](https://es617.github.io/2026/02/15/serial-mcp-server.html)）、Renode と QEMU をエージェントのシミュレーション先とする Chiprun（[GitHub](https://github.com/GetMystAdmin/chiprun)）、jlink-mcp、agentic-hil（[PyPI](https://pypi.org/project/agentic-hil)）、McuBuddy（[PyPI](https://pypi.org/project/mcubuddy/)）

### Inferences
- 実機やデバッガーを AI エージェントに操作させる手段は、2026年に商用（IAR）と個人の OSS の両方で出ている。資料で「組み込みでも AI エージェントがテストを実行できる」と書く根拠は、IAR の記事（ツール提供と、テストにできるという記述）までが確認できる範囲。
- 「自己修正した事例」として引用できる一次情報は、今回は見つからなかった。

### Gaps
- Memfault の Interrupt ブログ、Golioth、Zephyr Project、Wind River、ルネサス、NXP、ST、Arm の AI エージェント関連の公式記事は未調査（検索1回で出なかった）。国内企業の公式テックブログも未確認。
- Renode 自体のエージェント連携の公式機能、Renode の MCP サーバーは見つからなかった（Chiprun は第三者のプロジェクト）。
- 上記の MCP サーバーは、メンテナンス状況と利用実績を確認していない。

## 4. Web の E2E テストをエージェントが実行する手段（Playwright MCP、Claude Code、GitHub Copilot）

### Takeaway
Playwright MCP は、アクセシビリティスナップショットで LLM がブラウザを操作する公式の MCP サーバー。Claude Code は Chrome 拡張機能との連携で Web アプリをテストでき、GitHub Copilot のクラウドエージェントは Playwright MCP が既定で構成されている。

### Cited Findings
- Playwright MCP: "A Model Context Protocol (MCP) server that provides browser automation capabilities using Playwright." / "This server enables LLMs to interact with web pages through structured accessibility snapshots," "bypassing the need for screenshots or visually-tuned models." 要件は "Node.js 20 or newer"。Claude Code への追加は `claude mcp add playwright npx @playwright/mcp@latest`、Copilot CLI にも追加手順がある — [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)（Microsoft、README、日付なし）
- Claude Code: "Connect Claude Code to your Chrome browser to test web apps, debug with console logs, automate form filling, and extract data from web pages." 能力の一覧に "Web app testing: test form validation, check for visual regressions, or verify user flows"。例: ログインフォームの検証を localhost:3000 で試し、エラーメッセージの表示を確認する依頼。"Claude navigates to your local server, interacts with the form, and reports what it observes." 前提は Claude in Chrome 拡張機能 1.0.36 以降と、Anthropic の直接のプラン（Bedrock など第三者プロバイダー経由では利用不可）。ログイン画面や CAPTCHA では停止して人に任せる — [Use Claude Code with Chrome](https://code.claude.com/docs/en/chrome)（Anthropic、現行ドキュメント、日付なし）
- Claude Code の `/verify`（アプリをビルドして実行し、変更が動くことを確認するバンドルスキル）、Desktop の autoVerify の記述が検索結果にある（要約のみ、本文は未取得） — [Commands](https://code.claude.com/docs/en/commands)、[Desktop application](https://code.claude.com/docs/en/desktop)
- GitHub Copilot: "The GitHub MCP server and Playwright MCP server are configured by default." / "These defaults are specific to the cloud environment." Playwright は Copilot に "read, interact with, and take screenshots of web pages" のツールを与え、既定では "can only access web resources in the agent's own environment through localhost or 127.0.0.1." — [Model Context Protocol (MCP)](https://docs.github.com/en/copilot/concepts/agents/coding-agent/mcp-and-coding-agent)（GitHub Docs、日付の記載なし）
- 検索結果の要約のみ: Copilot がビルド・テスト・検証をできる環境があると、より良いプルリクエストを作る（ベストプラクティスのページ）。 — [Best practices for using GitHub Copilot to work on tasks](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/agents/copilot-coding-agent/best-practices-for-using-copilot-to-work-on-tasks)

### Inferences
- Web の E2E は、両ツールとも公式ドキュメントで裏付けられる。ただし Claude Code は Chrome 拡張機能と Anthropic の直接のプランが前提で、組織の環境によっては使えない。Copilot はクラウドエージェントの既定の構成で、ローカルの Copilot の挙動とは別。
- 組み込み機器の開発部門では、Web 向けの E2E は機器の設定画面など限られた範囲になる。組み込み C の E2E の相当物は第2節（シミュレーターと UART）になる。

### Gaps
- Playwright MCP の README の更新日は確認していない。
- Claude Code と Copilot ともに、ページの更新日は取得できなかった（半年以内かの確認はできていない）。

## 5. テストでは検出できないものと、レビューとの役割分担

### Takeaway
Google の公式資料は、レビューの観点として設計、機能、複雑さ、テストなどを挙げ、テスト自体の妥当性は人が確認するとしている。『Software Engineering at Google』は、レビューが正しさだけでなく理解しやすさも確認するとしている。「テストでは検出できないもの」を、保守性・設計・セキュリティ・仕様の誤解の4つについてまとめて述べた一次情報は、見つからなかった。

### Cited Findings
- レビューの観点の見出し（ページの順）: "Design"、"Functionality"、"Complexity"、"Tests"、"Naming"、"Comments"、"Style"、"Consistency"、"Documentation"、"Every Line"、"Context"、"Good Things" — [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)（Google、組織、日付なし）
- 同ページ、テストについて: "Tests do not test themselves, and we rarely write tests for our tests—a human must ensure that tests are valid."
- 同ページ、並行処理: "These sorts of issues are very hard to detect by just running the code."（並行処理の問題は、開発者とレビュアーが一緒に考えて確認する必要がある）
- 同ページ、利用者に見える変更: コードを読むだけでは UI の変更が利用者に与える影響を判断しにくく、レビュアーがデモを求めることがある
- 『Software Engineering at Google』第9章 Code Review。承認が必要な3つの側面: ピアレビュアーの "A correctness and comprehension check from another engineer"、コードオーナーの承認、言語のリーダビリティの承認。"A code review is often the first test of whether a given change is understandable to a broader audience." / "tooling might never completely obviate the value for human-based inspection of code" / "A code review is neither a panacea nor the only check for such correctness" — [Code Review（Software Engineering at Google, ch.9）](https://abseil.io/resources/swe-book/html/ch09.html)（Tom Manshreck、Caitlin Sadowski。Lisa Carey 編。公表年は2020年の書籍だが、ページには記載なし）
- 国内の記事（検索結果の要約のみ、本文は未取得）: ITmedia @IT「AIにコードを書かせたら、“動くのに本番で壊れるバグ”が増えた?」（2026年4月、470の OSS リポジトリの調査を紹介） — [ITmedia @IT](https://atmarkit.itmedia.co.jp/ait/articles/2604/03/news008.html)
- 保守性を「将来も変更しやすく、リスクが低いこと」と定義（検索結果の要約のみ） — [Maintainability sensors for coding agents](https://martinfowler.com/articles/sensors-for-coding-agents.html)（Martin Fowler のサイト）

### Inferences
- Google の eng-practices から言えるのは、レビューが設計・複雑さ・命名などを見ること、テストの妥当性は人が確認することまで。「セキュリティ」「仕様の誤解」をテストの限界として明示した記述は取得していない。
- SmartBear / Cisco のコードレビュー研究は未調査。

### Gaps
- 保守性、設計、セキュリティ、仕様の誤解を、テストとレビューの役割分担として述べた一次情報は見つからなかった。
- Google の「The Standard of Code Review」（eng-practices のレビュアー向けトップのリンク先）は取得できなかった（要約が引用を返さなかった）。
- SmartBear / Cisco の研究、国内の JSTQB / IPA の資料は未調査。ITmedia と Fowler の記事は本文を未確認。
