# 3. 品質ゲート

品質ゲートは、人が確認する前に、テストと AI レビューで生成物を自動で判定し、合格したものだけを人に渡す仕組みである[^1]。

## 3.1 仕組み

<picture>
  <source media="(max-width: 600px)" srcset="img/gate-flow-narrow.png 2x">
  <img src="img/gate-flow.png" alt="実装者の AI エージェントが作成した生成物を、品質ゲートがテストと AI レビューで判定する。合格した生成物は、承認者の人に渡る。不合格の生成物は、AI エージェントに戻る">
</picture>

不合格のときは、AI エージェントが判定の結果を読んで修正し、合格するまで繰り返す[^2]。

判定には、実装した AI エージェントの報告を使わない。AI エージェントは、作業が完了したように見えた時点で作業を終えるので、合否を返す判定がなければ、本当に完了したかどうかはわからない[^2]。

GitHub では、判定に合格していないプルリクエストを、マージできないように設定できる[^3]。

## 3.2 テストと AI レビュー

テストは速く、結果が毎回同じなので、テストで判定できることはテストで判定し、判定できない点を AI レビューで補う[^4]。

| | テスト | AI レビュー |
| --- | --- | --- |
| 判定の方法 | プログラムを実行し、結果を期待値と比べる | AI エージェントが生成物を読んで判断する |
| 結果 | 毎回同じ | 実行のたびに変わることがある |
| 速さ | 速い | 遅い |
| 費用 | 低い | 高い |
| 判定できること | 動作が期待どおりであること | 設計や可読性など、実行しても合否が出ないこと |

ビルドの成否と静的解析の結果も、テストと同じく、実行すれば合否が出る判定として品質ゲートに使う[^5]。

## 3.3 人の役割

品質ゲートは、人の承認の代わりにはならない。人の確認を、人の判断が最も必要なところに絞るための仕組みである[^4]。

| 人の作業 | 内容 |
| --- | --- |
| 基準の決定 | 判定の基準になるテストケースとレビューの観点を、確認して決める |
| 承認 | 品質ゲートに合格した生成物を確認し、承認する |

<div class="key-message" markdown>

品質ゲートでは、**生成物を作成する AI エージェントと、合否の判定を分ける。**

</div>

[^1]: 「品質ゲート」は、決めておいた条件を満たすかどうかで、コードの合否を判定する仕組みを指す語である：[Understanding quality gates（SonarQube Server Docs）](https://docs.sonarsource.com/sonarqube-server/quality-standards-administration/managing-quality-gates/introduction-to-quality-gates)
[^2]: [Best practices for Claude Code（Claude Code Docs）](https://code.claude.com/docs/en/best-practices)
[^3]: [保護されたブランチについて（GitHub Docs）](https://docs.github.com/ja/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)の「マージ前にステータスチェック必須」
[^4]: Birgitta Böckeler「[Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)」（martinfowler.com、2026年4月2日）。テストや静的解析などの CPU で実行する判定と、AI レビューなどの LLM による判定を比べ、人の関与は最も重要なところに向けるべきだと述べている
[^5]: 脚注2の Claude Code Docs は、合否を返す判定の例に、テスト、ビルドの終了コード、リンターを挙げている
