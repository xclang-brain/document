# 3. Markdown のメリット・デメリット

## 3.1 メリット

<div class="key-message" markdown>

Markdown のメリットは、**AI との親和性が高い**ことである。

</div>

AI に渡すコンテキストの形式として Word、Excel、テキストファイル、HTML と比べると、次の3点をすべて満たすのは Markdown である。

<div class="rows-focus marks" markdown>

| 形式 | 変換なしで<wbr>読み取れる | 構造を表す<wbr>記法がある | 記述量が<wbr>少ない |
| --- | :---: | :---: | :---: |
| Word、Excel | <span class="no">×</span> | <span class="no">—</span> | <span class="no">—</span> |
| テキストファイル | ○ | <span class="no">×</span> | ○ |
| HTML | ○ | ○ | <span class="no">×</span> |
| **Markdown** | ○ | ○ | ○ |

—：変換後の形式による

</div>

- **変換なしで読み取れる**：Word や Excel と違い、AI が読み取る前の変換が要らない。変換では、図やグラフが欠落することがある[^1]
- **構造を表す記法がある**：テキストファイルと違い、見出しや箇条書きの記号で、文書の区切りと階層を AI に伝えられる[^2]
- **記述量が少ない**：HTML と違い、タグが要らないので、同じ内容を少ないトークン数で渡せる

<div class="supplement" markdown>

Microsoft は、主要な LLM が大量の Markdown の文章で学習し、よく理解しているとみている[^3]。

</div>

<div class="supplement" markdown>

コンテキストウィンドウの上限（1.2）は、トークンという単位で数える。ある Web ページを、HTML のままの場合と Markdown に変換した場合とで比べた例では、Markdown のほうがトークン数が約80%少なくなった[^4]。

<div class="bars" markdown>

| 形式 | トークン数 |
| --- | --- |
| HTML | <meter value="16180" max="16180"></meter> 16,180 |
| Markdown | <meter value="3150" max="16180"></meter> 3,150 |

</div>

</div>

AI エージェントが人に渡す文書も、Markdown が主流である[^5]。Markdown はテキスト形式なので、差分表示で、AI が書き換えた箇所を行単位で確認できる。

## 3.2 デメリット

| デメリット | 説明 |
| --- | --- |
| 複雑な表が書きにくい | GitHub や VS Code で使える表の記法では、セルを結合できない。セルの結合や、セル内での改行・箇条書きには HTML を書く必要がある |
| 細かいレイアウトを指定できない | 文字色、改ページ、段組みなどを指定する記法がない |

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

[^1]: [File inputs（OpenAI API Docs）](https://developers.openai.com/api/docs/guides/file-inputs)
[^2]: [Prompt engineering（OpenAI API Docs）](https://developers.openai.com/api/docs/guides/prompt-engineering) ／ [Using custom instructions to unlock the power of Copilot code review（GitHub Docs）](https://docs.github.com/en/copilot/tutorials/customize-code-review)
[^3]: [MarkItDown（Microsoft）の README「Why Markdown?」](https://github.com/microsoft/markitdown)
[^4]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
[^5]: [Using Claude Code: The unreasonable effectiveness of HTML（claude.dev Blog）](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/)。Claude Code の開発チームのメンバーによる2026年5月の記事。Markdown で出力する例：[Plan work with agents in VS Code（VS Code Docs）](https://code.visualstudio.com/docs/agents/run/planning) ／ [Specs（Kiro Docs）](https://kiro.dev/docs/specs/) ／ [Spec-Driven Development Quickstart（GitHub Spec Kit）](https://github.github.com/spec-kit/quickstart.html)
