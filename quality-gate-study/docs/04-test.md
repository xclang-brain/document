# 4. テスト

テストは、AI エージェントが実行でき、合否が毎回同じ結果で出る判定である。

## 4.1 AI エージェントとテスト

AI エージェントが合格するまで修正を繰り返せるのは、テストが次の条件を満たすときである。

| 条件 | 満たさないとき |
| --- | --- |
| AI エージェントが実行できる | 合否がわからないまま、完了したように見えた時点で作業を終える[^1] |
| 結果が毎回同じ | 不合格になっても、コードを修正せずにテストを再実行するようになる[^2] |
| 速い | テストを実行する回数が減り、誤りの箇所を特定しにくくなる[^2] |

組み込みソフトウェアのテストは、ハードウェアに依存する部分をモックに置き換えて PC で実行するか、シミュレータで実行すると、AI エージェントが実行できる[^3]。

## 4.2 テストの種類

テストは、確認する範囲の広い順に、E2E テスト、結合テスト、単体テストに分かれる[^4]。

<picture>
  <source media="(max-width: 600px)" srcset="img/test-scope-narrow.png 2x">
  <img src="img/test-scope.png" alt="温度センサの値をセンサドライバ、温度監視、ヒーター制御の順に処理し、ヒーターを操作するソフトウェアでの、テストの範囲。単体テストは温度監視だけ、結合テストは温度監視とヒーター制御、E2E テストは温度センサからヒーターまでの全体を確認する">
</picture>

| 種類 | 確認すること | 例 |
| --- | --- | --- |
| E2E テスト | ソフトウェア全体の、入力から出力までの動作 | 温度センサの値が 85 ℃以上になると、ヒーターが停止する |
| 結合テスト | モジュール間のインターフェースと連携動作 | 温度監視が異常と判定すると、ヒーター制御が停止の処理を行う |
| 単体テスト | モジュールごとの動作 | 温度監視の関数 `is_overheat()` が、85 ℃以上で真を返す |

## 4.3 E2E テストの役割

単体テストは速く、結果も安定しているが、合格しても機能全体が動くとは限らない。機能全体が動くかどうかは、E2E テストで判定する[^2]。

<div class="key-message" markdown>

E2E テスト、結合テスト、単体テストは、**AI エージェントが実行でき、結果が毎回同じ**になるように用意する。

</div>

[^1]: [Best practices for Claude Code（Claude Code Docs）](https://code.claude.com/docs/en/best-practices)
[^2]: [How the Claude Code team thinks about verification（claude.dev Blog、2026年11月16日）](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)
[^3]: PC で実行するツールの例：[Ceedling（ThrowTheSwitch）](https://www.throwtheswitch.org/ceedling)。C 言語のテストフレームワーク Unity と、ヘッダファイルからモックを生成する CMock を使う ／ シミュレータの例：[Renode（Antmicro）](https://antmicro.com/platforms/renode/)。CPU と周辺機器をエミュレートし、実機用のバイナリをそのまま実行する
[^4]: 単体テストと結合テスト：IPA『[組込みソフトウェア開発における品質向上の勧め［テスト編〜事例集〜］](https://www.ipa.go.jp/archive/publish/qv6pgp000000103w-att/000005149.pdf)』（SEC BOOKS、2012年） ／ E2E テスト：Martin Fowler「[Broad Stack Test](https://martinfowler.com/bliki/BroadStackTest.html)」（2013年4月22日）
