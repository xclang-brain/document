# テストの種類（単体・結合・E2E）と「品質ゲート」の公式定義

調査日: 2026-12-12。引用は原語のまま。確認できなかった項目は Gaps に明記した。

## 1. JSTQB / ISTQB のテストレベルの定義と、「ユニットテスト」「統合テスト」の関係

### Takeaway
JSTQB Foundation Level シラバス V4.0（日本語版 2023V4.0.J02、2023年4月12日）は、5つのテストレベルを挙げる。「コンポーネントテスト」の別名は「ユニットテスト」で、「単体テスト」という語は含まれない。「統合テスト」は V4.0 で「コンポーネント統合テスト」と「システム統合テスト」に分割された。「結合テスト」の語は同シラバスに出現しない。

### Cited Findings
- 版と発行日。日本語版は「Version 2023V4.0.J02」、2023年4月12日、JSTQB（日本語翻訳版）。原版は ISTQB CTFL v4.0。 — [JSTQB Syllabus Foundation Version V4.0.J02（PDF、表紙とフッター）](https://jstqb.jp/dl/JSTQB-SyllabusFoundation_VersionV40.J02.pdf)
- 2.2.1 テストレベル（p.29）冒頭: 「本シラバスでは以下の 5 つのテストレベルを説明する：」 — 同上
- コンポーネントテスト: 「コンポーネントテスト（ユニットテストとも呼ばれる）は、コンポーネントを単独でテストすることに焦点を当てる。コンポーネントテストは、テストハーネス、またはユニットテストフレームワークのような特定のサポートを必要とすることが多い。コンポーネントテストは、通常、開発担当者が開発環境で行う。」 — 同上（p.29）
- コンポーネント統合テスト: 「コンポーネント統合テスト（ユニット統合テストとも呼ばれる）は、コンポーネント間のインターフェース、および相互処理に焦点を当てる。コンポーネント統合テストは、ボトムアップ、トップダウン、ビッグバンといった統合戦略のアプローチに大きく依存する。」 — 同上（p.29）
- システムテスト: 「システムテストは、多くの場合、エンドツーエンドのタスクに対する機能テストや品質特性に対する非機能テストといったシステムやプロダクト全体の振る舞いや能力の全般に焦点を当てる。（中略）システムテストは、システムの仕様に関連するものであり、独立したテストチームによって実施されることがある。」 — 同上（p.29）
- システム統合テスト: 「システム統合テストは、テスト対象システムと他のシステム、外部サービスとのインターフェースのテストに焦点を当てる。システム統合テストには、できれば運用環境に近い適切なテスト環境が必要となる。」 — 同上（p.29）
- 受け入れテスト: 「受け入れテストは、妥当性確認と、デプロイの準備ができていることの実証に焦点を当てる。これは、システムがユーザーのビジネスニーズを満たしていることを意味する。受け入れテストは、想定ユーザーによって実施をすることが理想的である。」 — 同上（pp.29-30）
- 「統合テスト」の扱い。V4.0 の変更点として「統合テストレベルをコンポーネント統合テストとシステム統合テストという 2 つのテストレベルに分割した。」 — 同上（付録の変更履歴）
- シラバス全文を検索した結果、「単体テスト」「結合テスト」の語はなく、「ユニットテスト」と「統合テスト」は用語として出現する。したがって公式には「単体テスト」は直接の語ではなく、「ユニットテスト」が「コンポーネントテスト」の別名として挙がる。「結合テスト」と「統合テスト」の関係は、シラバスに書かれていない。 — 同上（全文の grep による確認）
- テストピラミッドの節（5.1.6）でも、Cohn 2009 を引き、レイヤー名を「ユニットテスト」「サービステスト」「UI テスト」とし、別の一般的なモデルとして「ユニット（コンポーネント）テスト、統合（コンポーネント統合）テスト、エンドツーエンドテストを定義する一般的なモデルもある」と書く。 — 同上（p.51）
- 開始基準・終了基準は「テストレベルごとに定義するべき」とされる（5.1.3）。シーケンシャルな SDLC では「あるレベルの終了基準が次のレベルの開始基準の一部であるように定義されることが多い」（2.2）。 — 同上

### Inferences
- 読者が使う「単体テスト」は JSTQB の「コンポーネントテスト（ユニットテスト）」に、「結合テスト」は「コンポーネント統合テスト」に、「総合テスト」は「システムテスト」におおむね対応する。ただし、この対応づけはシラバスの記述ではなく、定義の内容に基づく推論である。IPA の資料（4章）も、用語の定義は組織ごとにぶれると述べている。
- 「結合」と「統合」の違いは、公式資料では確認できない。資料では「統合テスト」と書くか、「結合テスト」と書く場合に出典の語を明示するのが安全である。

### Gaps
- ISTQB / JSTQB 用語集（glossary.istqb.org）は JavaScript で描画されるサイトで、取得ツールでは本文を読めなかった。用語集の「component testing」「integration testing」の定義と同義語の原文は未確認。
- JSTQB 用語集の日本語版（4.x 系）の PDF は見つからなかった。確認できたのは、用語集のイントロダクション V3.2.J01 とユーザーマニュアル V2.0 のみ（本文の定義は未確認）。
- 用語集の最新版の版数と発行日は未確認。

## 2. 用語集の「エンドツーエンドテスト」

### Takeaway
ISTQB 公式用語集のサイトからは原文を取得できなかった。二次情報（imbus）が、ISTQB 用語集 v3.4（2020年9月14日）に基づく定義を載せている。JSTQB シラバス V4.0 には、用語としてのエンドツーエンドテストの定義はなく、システムテストとテストピラミッドの説明で語が出る。

### Cited Findings
- 【二次情報】imbus の用語集（ISTQB Standard Glossary Version 3.4、2020年9月14日に基づく）: 「A type of testing in which business processes are tested from start to finish under production-like circumstances.」 — [imbus: end-to-end testing](https://imbus.de/en/glossar/term/end-to-end-testing)
- JSTQB シラバス V4.0 のシステムテストの説明に「エンドツーエンドのタスクに対する機能テスト」とある（上記 1 章）。テストピラミッドの最上位は「複雑でハイレベルのエンドツーエンドテストを表す。このハイレベルのテストは、一般に下位のレイヤーのテストよりも遅く、通常、大きな機能の一部をチェックするため、妥当なカバレッジを達成するためには、通常、ほんの数個のテストのみが必要である。」 — [JSTQB シラバス V4.0](https://jstqb.jp/dl/JSTQB-SyllabusFoundation_VersionV40.J02.pdf)（5.1.6、pp.50-51）
- Martin Fowler "BroadStackTest"（2013年4月22日）: 「A broad-stack test is a test that exercises most of the parts of a large application.」「It's often referred to as an end-to-end test or full-stack test.」 — [martinfowler.com/bliki/BroadStackTest.html](https://martinfowler.com/bliki/BroadStackTest.html)

### Inferences
- E2E テストはテストレベルではなく、システム全体を通すテストの呼び名である。JSTQB V4.0 でテストレベルに当たるのは「システムテスト」で、E2E はその主な内容の一部、またはピラミッドの最上位の呼称として使われている。

### Gaps
- ISTQB 公式用語集（現行版）に「end-to-end testing」の項目があるか、現行版の定義の原文は未確認。上記の imbus は二次情報で、v3.4 時点の定義である。

## 3. 「品質ゲート（quality gate）」の定義

### Takeaway
JSTQB シラバス V4.0 と、確認できた IPA の資料（ESPR Ver.2.0、SEC BOOKS テスト編）に、「品質ゲート」の語も定義もない。公的な定義は見つからなかった。近い概念として、シラバスの「終了基準」「開始基準」がある。

### Cited Findings
- シラバス V4.0（日本語版）に「ゲート」「品質ゲート」の語はない（全文を grep して確認）。近い概念の定義は 5.1.3 開始基準と終了基準: 「開始基準では、ある活動を行うための事前条件を定義する。（中略）終了基準では、活動の完了を宣言するために何を達成しなければならないかを定義する。開始基準と終了基準は、テストレベルごとに定義するべきであり、テスト対象によって異なる。」 — [JSTQB シラバス V4.0](https://jstqb.jp/dl/JSTQB-SyllabusFoundation_VersionV40.J02.pdf)（p.50）
- 典型的な終了基準: 「徹底度の測定（達成されたカバレッジレベル、未解決欠陥の数、欠陥密度、不合格になったテストケースの数など）、および完了基準（計画したテストが実行された、静的テストを実行した、（中略）など）」 — 同上
- 「アジャイルソフトウェア開発では、終了基準を完了（done）の定義と呼ぶことが多く」 — 同上
- ESPR Ver.2.0 の全文（256ページ）に「ゲート」の語はない。工程の完了確認は「合否判定基準」で扱う。例: 「ソフトウェア総合テスト結果については、テストの合否判定基準に従って確認を行い」 — [IPA ESPR 改訂版 Ver.2.0（PDF）](https://www.ipa.go.jp/archive/publish/qv6pgp0000000y6r-att/000005126.pdf)（SWP6.3）
- SEC BOOKS テスト編にも「ゲート」の語はない（全文を grep して確認）。 — [IPA SEC BOOKS 組込みソフトウェア開発における品質向上の勧め〔テスト編〜事例集〜〕](https://www.ipa.go.jp/archive/publish/qv6pgp000000103w-att/000005149.pdf)

### Inferences
- 「品質ゲート」は ISTQB / JSTQB / IPA の定義済み用語ではない。資料では、公式の定義があるように書かず、「終了基準（JSTQB）を、工程やマージの通過条件として自動で判定するしくみ」といった、資料での定義を明示して使う必要がある。この言い換えは推論である。

### Gaps
- ISTQB 用語集（現行版）に「quality gate」の項目があるかは未確認（サイトを取得できなかった）。検索でも見つからなかった。
- 日本語の公的な資料や規格（IPA 共通フレーム、JIS、ISO/IEC 25010 など）で「品質ゲート」を定義するものは見つからなかった。JUSE ソフトウェア品質シンポジウム 2017 の資料に工程移行判断（Exit/Entrance Criteria）の図があるとの検索結果があったが、本文は未確認で、「品質ゲート」の語を使っているかも未確認。
- 共通フレーム（SLCP-JCF）の本文は調べていない。

## 4. IPA の ESPR・SEC BOOKS での単体・結合・総合テスト

### Takeaway
ESPR Ver.2.0（2007年11月発行）は、単体テスト、結合テスト、総合テストを工程として定義する。SEC BOOKS テスト編（2012年11月12日）は、同じ3段階で機能テストの対象を示し、単体と結合の定義は組織や部門でぶれると明記している。

### Cited Findings
- ESPR の版と発行日。「ESPR Ver.2.0」、IPA SEC、PDF の作成日は 2007年11月30日（PDF メタデータ）。IPA のページは Ver.2.0 のみを掲載する。 — [IPA ESxR 組込みソフトウェア向けガイド一覧](https://www.ipa.go.jp/sec/softwareengineering/std/emb.html)、[ESPR Ver.2.0 PDF](https://www.ipa.go.jp/archive/publish/qv6pgp0000000y6r-att/000005126.pdf)
- ESPR Part 2 技術編（p.62 付近）のソフトウェア開発プロセス（SWP）の定義:
  - 「SWP4 実装および単体テスト　ソフトウェアを構成する個々のユニットの実装と単体レベルでの動作確認を行う。」
  - 「SWP5 ソフトウェア結合テスト　ソフトウェアを構成する個々のプログラムユニットを順次組み立て、それぞれ組み合わせた際の機能が動作するかどうかを確認する。」
  - 「SWP6 ソフトウェア総合テスト　ソフトウェアを構成する個々の要素（機能ユニット）をすべて結合した状態で、ソフトウェアとしての総合的なテストを実施する。」
  — [ESPR Ver.2.0 PDF](https://www.ipa.go.jp/archive/publish/qv6pgp0000000y6r-att/000005126.pdf)
- SEC BOOKS「組込みソフトウェア開発における品質向上の勧め〔テスト編〜事例集〜〕」、2012年11月12日 1版1刷、発行 IPA SEC（監修: 組込み系ソフトウェアプロジェクト）。Part1（p.10）の図: 「単体テスト　モジュールごとの動作確認」「結合テスト　モジュール間I/F、連携動作の確認」「総合テスト　成果物全体の動作確認」 — [SEC BOOKS テスト編 PDF](https://www.ipa.go.jp/archive/publish/qv6pgp000000103w-att/000005149.pdf)（旧 URL https://www.ipa.go.jp/files/000005149.pdf は 301 で転送される）
- 同書 p.10: 「単体テストと結合テストは往々にしてその定義があいまいになりがちであり、同じ社内であっても部門により、また、対象とする職域・階層によっても異なることもある。」 — 同上
- 同書 p.11: 「近年では、モジュール単位のテストを指して単体テストと呼ぶ傾向があり、モジュールの粒度にも様々な定義が存在する。」「統一した定義が必ずしも全組織・全部門にとって最適ではないかもしれないが、組織部門として統一された定義が共有されていることが大切である。」 — 同上
- 同書 p.11 の定義例: 「モジュールのテストを単体テストと称する場合　関数単位の動作はデバッグであって、単体テストではモジュールの動作確認を行い、結合テストではモジュール間インターフェースの動作確認を行う。」「関数のテストを単体テストと称する場合　単体テストでは関数への引数パターンをテストケースとして、関数単位の動作確認を行う。結合テストでは関数を組み合わせたモジュールの動作確認を行う。」 — 同上

### Inferences
- 組み込み分野の読者が使う3段階は、ESPR と SEC BOOKS が出典になる。ESPR では、テストは「工程」（V 字の各段）として定義され、JSTQB は「テストレベル」として定義する。

### Gaps
- ESPR のページ番号は、PDF 内に印字された「62 Part 2 技術編」で確認した。1行ずつの原文照合は、テキスト抽出（pdfminer）の結果によるため、図表の体裁は崩れている。
- ESPR Ver.2.0 より新しい版（Ver.3 など）は、IPA のページには見つからなかった。

## 5. テストピラミッドの原典（Mike Cohn）

### Takeaway
原典は Mike Cohn『Succeeding with Agile』（Addison-Wesley、2009年）。3層は、下から「unit」「service」「UI」。Cohn の原文を直接読めたのは、ブログ記事の一部だけである。

### Cited Findings
- JSTQB シラバス V4.0 も、「オリジナルのテストピラミッドモデル（Cohn 2009）では、3 つのレイヤーを定義している：『ユニットテスト』、『サービステスト』、『UI テスト』である。」と書く。 — [JSTQB シラバス V4.0](https://jstqb.jp/dl/JSTQB-SyllabusFoundation_VersionV40.J02.pdf)（5.1.6、p.51）
- Fowler: 「Most people know about the the Test Pyramid due to Mike Cohn, when he described it in his 2009 book Succeeding with Agile.」 — [Martin Fowler "TestPyramid"](https://martinfowler.com/bliki/TestPyramid.html)
- Cohn のブログ "The Forgotten Layer of the Test Automation Pyramid"（ページに表示される日付は「Last updated February 7th, 2023」のみで、初出日は未確認）:
  - 「Unit testing should be the foundation of a solid test automation strategy」
  - 「Service-level testing is about testing the services of an application separately from its user interface.」
  - 「Automated user interface testing is placed at the top of the test automation pyramid」
  — [Mountain Goat Software](https://www.mountaingoatsoftware.com/blog/the-forgotten-layer-of-the-test-automation-pyramid)
- 書籍の該当章は O'Reilly の目次「Automate at Different Levels」（Succeeding with Agile 第16章）。本文は 403 で取得できなかった。 — [O'Reilly](https://www.oreilly.com/library/view/succeeding-with-agile/9780321660534/ch16sec1lev2.html)

### Inferences
- Cohn の2層目は「サービス」で、「結合テスト」や「統合テスト」という名前ではない。資料で3層を紹介する場合は、「単体 / サービス / UI」とするのが原典に忠実である。

### Gaps
- 書籍『Succeeding with Agile』の原文（3層の説明の原文）は取得できなかった。ブログの該当段落の再取得（HTTP 522 で失敗）もできなかった。上記のブログの3文は、1回目の取得結果の引用である。

## 6. Martin Fowler の unit test / integration test / broad-stack test

### Takeaway
Fowler のサイトでは、unit test は「小さな部分に焦点を当てる、プログラマが書く、速い」、integration test は narrow と broad の2種類、broad-stack test は E2E の別名と書かれている。

### Cited Findings
- "UnitTest"（2014年5月5日）: 「Firstly there is a notion that unit tests are low-level, focusing on a small part of the software system.」「unit tests are usually written these days by the programmers themselves using their regular tools」「Thirdly unit tests are expected to be significantly faster than other kinds of tests.」「the team decides what makes sense to be a unit」。solitary（協調相手をテストダブルに置き換える）と sociable（実物を使う）の2流派にも言及する。 — [martinfowler.com/bliki/UnitTest.html](https://martinfowler.com/bliki/UnitTest.html)
- "IntegrationTest"（2018年1月16日）: narrow integration tests は「exercise only that portion of the code in my service that talks to a separate service」「uses test doubles of those services, either in process or remote」。broad integration tests は「require live versions of all services, requiring substantial test environment and network access」「exercise code paths through all services, not just code responsible for interactions」。 — [martinfowler.com/bliki/IntegrationTest.html](https://martinfowler.com/bliki/IntegrationTest.html)
- "BroadStackTest"（2013年4月22日）: 上記 2 章を参照。 — [martinfowler.com/bliki/BroadStackTest.html](https://martinfowler.com/bliki/BroadStackTest.html)
- "TestPyramid": 「you should have many more low-level UnitTests than high level BroadStackTests running through a GUI.」「tests that run end-to-end through the UI are: brittle, expensive to write, and time consuming to run.」 — [martinfowler.com/bliki/TestPyramid.html](https://martinfowler.com/bliki/TestPyramid.html)

### Inferences
- Fowler の integration test は、マイクロサービス（サービス間の通信）の文脈の定義で、組み込みのモジュール間結合とは対象が違う。組み込み向けの資料では、ESPR / SEC BOOKS の定義を主にするのが適切である。

### Gaps
- 取得ツールは原文の要約を返すため、引用は断片である。UnitTest の「unit tests are low-level」に続く文の全文は未確認。TestPyramid の公開日は未確認。
