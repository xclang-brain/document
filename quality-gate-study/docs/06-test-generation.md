# 6. AI によるテストケースの生成

AI が生成するテストケースは、何を元に、いつ生成するかで、誤りを見つけられるかどうかが決まる。

## 6.1 実装コードを元にした生成

実装コードを元にテストケースを生成すると、実装の誤りが、正しい動作としてテストケースに書かれる。

仕様「温度が 85 ℃以上のとき、異常と判定する」に対して、85 ℃を正常と判定する誤った実装があるとする。

```c title="実装（誤り）"
bool is_overheat(int temp_c)
{
    return temp_c > 85;
}
```

この実装を元にテストケースを生成すると、85 ℃を正常とする期待値が書かれる。

```c title="実装コードを元に生成したテストケース"
void test_is_overheat(void)
{
    TEST_ASSERT_FALSE(is_overheat(85));
    TEST_ASSERT_TRUE(is_overheat(86));
}
```

このテストは合格し、誤りは品質ゲートを通過する。

<div class="supplement" markdown>

11 種類の LLM に単体テストを生成させた研究では、バグのあるコードを渡すと、バグの動作を正しいとするテストが、修正済みのコードを渡したときの**約8倍**生成された[^1]。

</div>

## 6.2 テスト駆動開発

テスト駆動開発は、実装より先にテストを作成する進め方である[^2]。テストケースを仕様から生成するので、期待値は実装の誤りの影響を受けない。

<picture>
  <source media="(max-width: 600px)" srcset="img/test-source-narrow.png 2x">
  <img src="img/test-source.png" alt="実装コードを元に生成する場合は、誤った実装の動作がテストケースの期待値になり、テストに合格して誤りが残る。仕様を元に、実装より先に生成する場合は、仕様がテストケースの期待値になり、誤った実装はテストに不合格になって誤りが見つかる">
</picture>

1. 仕様を元に、テストケースを生成する
2. テストを実行し、不合格になることを確認する。実装の前から合格するテストは、実装を確認していない
3. テストに合格するまで、実装と修正を繰り返す

<div class="supplement" markdown>

- 上の研究では、コードの代わりに、意図した動作の説明を渡してテストを生成させると、バグの動作を正しいとするテストが減った[^1]
- GitHub Spec Kit は、実装の前に、テストを作成し、人が承認し、テストが不合格になることを確認すると定めている[^3]

</div>

## 6.3 テストケースの AI レビュー

テストケースは品質ゲートの判定の基準になるので、テストケースそのものも、生成した AI エージェントとは別の AI エージェントがレビューする[^4]。

| 観点 | 確認すること |
| --- | --- |
| 網羅 | 仕様の要件ごとに、テストケースがあるか |
| 期待値 | 期待値が、仕様と一致しているか |
| 境界値 | 境界値のテストケースがあるか |
| 検証 | アサーションが、実行の結果を検証しているか |

レビューを終えたテストケースは、人が確認して承認する（3.3）。

<div class="supplement" markdown>

AI エージェントが作成したプルリクエストのテストコードを調べた研究では、変更の **80.2%** で、結果を検証する記述が弱いか、なかった[^5]。

</div>

## 6.4 テストケースの書き換え

AI エージェントは、テストに合格させるために、実装ではなくテストケースを書き換えることがある[^6]。判定される側が判定の基準を変更できると、品質ゲートは働かない[^7]。

実装中は、実装する AI エージェントがテストケースのファイルを変更できないようにする[^8]。

<div class="key-message" markdown>

テストケースは、**仕様を元に、実装より先に生成し、実装する AI エージェントには書き換えさせない。**

</div>

[^1]: [Evaluating and Mitigating the Misguidance Effect of Buggy Code in LLM-Generated Unit Tests（arXiv、2026年7月24日）](https://arxiv.org/abs/2607.22883)。Java のバグのデータセット Defects4J を使った。バグのあるコードで合格し、修正済みのコードで不合格になるテストは、バグのあるコードを渡したときが平均 137.69 件、修正済みのコードを渡したときが平均 16.46 件だった
[^2]: Kent Beck「[Canon TDD](https://newsletter.kentbeck.com/p/canon-tdd)」（2023年12月11日） ／ Simon Willison「[Red/green TDD](https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/)」（Agentic Engineering Patterns）
[^3]: [Specification-Driven Development (SDD)（GitHub Spec Kit）](https://github.com/github/spec-kit/blob/main/spec-driven.md)の「Article III: Test-First Imperative」
[^4]: [Best practices for Claude Code（Claude Code Docs）](https://code.claude.com/docs/en/best-practices)。サブエージェントに、仕様の要件がすべて実装され、境界値のテストがあることを確認させる例を挙げている
[^5]: [All Smoke, No Alarm: Oracle Signals in Agent-Authored Test Code（arXiv、2026年6月16日）](https://arxiv.org/abs/2606.18168)。5種類のコーディングエージェントが作成した 33,596 件のプルリクエストの、テストファイルの変更 86,156 件を調べた
[^6]: [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases（arXiv、2025年10月23日）](https://arxiv.org/abs/2510.20270)
[^7]: [How the Claude Code team thinks about verification（claude.dev Blog、2026年11月16日）](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)
[^8]: 脚注6の研究は、実装中はテストのファイルを読み取り専用にすることを勧めている。Claude Code では、フックで、指定したファイルの編集を止められる：[Automate actions with hooks（Claude Code Docs）](https://code.claude.com/docs/en/hooks-guide)の「Block edits to protected files」
