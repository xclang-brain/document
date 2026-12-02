# 3. Markdown のメリット・デメリット

## 3.1 メリット

<div class="key-message" markdown>

Markdown のメリットは、**AI との親和性が高い**ことである。

</div>

| メリット | 説明 |
| --- | --- |
| AI が読める | テキスト形式なので、AI エージェントが変換なしで読み取れる |
| AI が書ける | AI エージェントが作成する文書は、Markdown のファイルで出力される。GitHub Copilot が作成する実装計画や、Kiro や Spec Kit が作成する仕様書・設計書は、いずれも Markdown のファイルである[^1] |
| AI の処理量が少ない | 書式の記述が少ないため、トークン数（AI が文章を処理する単位）を抑えられる |
| AI の変更を確認できる | テキストなので、差分表示で、AI が書き換えた箇所を行単位で確認できる |

ある Web ページを、HTML のままの場合と Markdown に変換した場合とで比べた例では、Markdown のほうがトークン数が約80%少なくなった[^2]。

<div class="bars" markdown>

| 形式 | トークン数 |
| --- | --- |
| HTML | <meter value="16180" max="16180"></meter> 16,180 |
| Markdown | <meter value="3150" max="16180"></meter> 3,150 |

</div>

## 3.2 デメリット

Markdown のデメリットは、人が読むときの見た目にある。

| デメリット | 説明 |
| --- | --- |
| テキストのままでは読みにくい | 記号が入るため、表や図はレンダリングしないと読みにくい |
| 細かいレイアウトを指定できない | 文字色、改ページ、段組みなどを指定する記法がない |
| 複雑な表が書きにくい | Markdown の表ではセルを結合できない。セルの結合や、セル内での改行・箇条書きには HTML を書く必要がある |

!!! note ""

    これらのデメリットは、8章で説明する HTML 化で補える。

## 3.3 向き・不向き

<div class="grid" markdown>

!!! success "向いている文書"

    - 文章と図が中心の仕様書や設計書
    - 手順書、議事録、README
    - AI に読ませる資料

!!! failure "向いていない文書"

    - 様式の決まった帳票
    - セル結合の多い表
    - 計算を含む表

</div>

[^1]: [Plan work with agents in VS Code](https://code.visualstudio.com/docs/copilot/agents/planning) ／ [Specs（Kiro Docs）](https://kiro.dev/docs/specs/) ／ [Quick Start Guide（Spec Kit）](https://github.github.com/spec-kit/quickstart.html)
[^2]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
