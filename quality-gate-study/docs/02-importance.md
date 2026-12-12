# 2. 品質ゲートの重要性

人のレビューが生成物の量に追いつかず、レビュー待ちが開発のボトルネックになっている。

## 2.1 レビュー待ち

AI エージェントがプルリクエストを作成する速さは、人がレビューする速さを大きく上回る[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/review-bottleneck-narrow.png 2x">
  <img src="img/review-bottleneck.png" alt="これまでは、人が実装したプルリクエストを、人がレビューしていた。AI 駆動開発では、AI エージェントが実装したプルリクエストが、人のレビューを待ってたまる">
</picture>

生成が速くなっても、レビューで待たされれば、開発全体は速くならない。AI が書いたコードの割合が高い組織ほど、レビューが始まるまでの待ち時間が長い。

<div class="bars bars-focus" markdown>

| AI が書いたコードの割合 | 最初のレビューまでの待ち時間[^1] |
| --- | --- |
| 20〜40% | <meter value="40" max="82"></meter> 40分 |
| 40〜60% | <meter value="56" max="82"></meter> 56分 |
| 60〜80% | <meter value="71" max="82"></meter> 71分 |
| **80% 以上** | <meter value="82" max="82"></meter> **82分** |

</div>

<div class="supplement" markdown>

500 以上の開発組織のデータを DX が集計し、2026年12月に公表した結果。待ち時間は、プルリクエストが最初にレビューされるまでの時間の中央値。同じ四半期の組織どうしを比べたもので、1つの組織での変化を追ったものではない[^1]。

</div>

## 2.2 人のレビューの限界

増えた生成物を人のレビューだけで確認しようとすると、速さと品質のどちらかを失う。

| レビューの進め方 | 結果 |
| --- | --- |
| すべてのプルリクエストを丁寧に読む | レビュー待ちが延びる |
| 短い時間で済ませる | 誤りを見逃す |

<div class="supplement" markdown>

Anthropic は2026年3月に、エンジニア1人あたりのコードの量が1年で 200% 増え、多くのプルリクエストが深く読まれなくなったと述べた。10月にも、レビューのボトルネックは解消していないと述べている[^2]。

</div>

<div class="key-message" markdown>

AI 駆動開発では、**人がレビューする前に、生成物を自動で判定する仕組み**が必要になる[^3]。

</div>

[^1]: [Code review is the new bottleneck in AI-assisted engineering（DX、2026年12月9日）](https://getdx.com/blog/code-review-bottleneck/)。DX は、開発組織の生産性を計測するサービスを提供している
[^2]: [Bringing Code Review to Claude Code（Anthropic、2026年3月9日）](https://claude.com/ja/resources/articles/code-review) ／ [Code Review の一般提供を開始（Anthropic、2026年10月15日）](https://claude.com/ja/resources/articles/code-review-is-now-generally-available)
[^3]: DX は、レビューの前に実行する自動の検証と、AI によるレビューを、次に投資すべき対象に挙げている（脚注1の記事）。Google の研究プログラム DORA は、従来のコードレビューを品質ゲートと位置付け、その役割の一部をほかの手段で担えるかどうかを考える価値があると述べている：[Balancing AI tensions: Moving from AI adoption to effective SDLC use（DORA、2026年3月10日）](https://dora.dev/insights/balancing-ai-tensions/)
