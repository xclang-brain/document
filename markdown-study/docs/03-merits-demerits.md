# 3. Markdown のメリット・デメリット

## 3.1 メリット

<div class="key-message" markdown>

Markdown のメリットは、**AI との親和性が高い**ことである。

</div>

| メリット | 説明 |
| --- | --- |
| AI が読める | テキスト形式なので、AI エージェントが変換なしで読み取れる |
| AI が書ける | AI エージェントが人に渡す文書は、Markdown が主流である。Claude Code の開発チームは2026年5月に、「Markdown は、エージェントが人とやり取りするファイル形式の主流になった」と述べている[^1]。GitHub Copilot の実装計画や、Kiro や GitHub Spec Kit の仕様書・設計書も、Markdown のファイルである[^2] |
| AI の処理量が少ない | 書式の記述が少ないため、トークン数を抑えられる |
| AI の変更を確認できる | テキストなので、差分表示で、AI が書き換えた箇所を行単位で確認できる |

トークンは、AI が文章を処理する単位である。ある Web ページを、HTML のままの場合と Markdown に変換した場合とで比べた例では、Markdown のほうがトークン数が約80%少なくなった[^3]。

<div class="bars" markdown>

| 形式 | トークン数 |
| --- | --- |
| HTML | <meter value="16180" max="16180"></meter> 16,180 |
| Markdown | <meter value="3150" max="16180"></meter> 3,150 |

</div>

## 3.2 デメリット

| デメリット | 説明 |
| --- | --- |
| 複雑な表が書きにくい | Markdown の表ではセルを結合できない。セルの結合や、セル内での改行・箇条書きには HTML を書く必要がある |
| 細かいレイアウトを指定できない | 文字色、改ページ、段組みなどを指定する記法がない |
| 計算機能がない | Excel のような数式は使えない。グラフは Mermaid（6章）で書くか、Excel などで作成して画像（7章）として入れる |
| 記法を覚える必要がある | ただし、基本の記法（2.1）は数が少なく、プレビュー（4章）で表示を確認しながら書ける |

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

[^1]: [Using Claude Code: The unreasonable effectiveness of HTML（claude.dev Blog）](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/)
[^2]: [Plan work with agents in VS Code（VS Code Docs）](https://code.visualstudio.com/docs/copilot/agents/planning) ／ [Specs（Kiro Docs）](https://kiro.dev/docs/specs/) ／ [Quick Start Guide（GitHub Spec Kit）](https://github.github.com/spec-kit/quickstart.html)
[^3]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
