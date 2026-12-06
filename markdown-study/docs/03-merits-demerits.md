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

### Word、Excel との違い

Markdown はテキスト形式で、AI エージェントが変換なしで読み取れる。Word や Excel のファイルは、XML を ZIP にまとめたもので[^1]、テキスト形式ではなくバイナリファイルである。AI が読み取る前に、ツールや API による変換が入る。

- 変換で内容が欠落することがある。OpenAI の API は、Word のファイルからテキストだけを取り出し、図やグラフは AI に渡さない[^2]
- 検索の対象から外れることがある。VS Code が AI エージェントの検索のために作成する索引は、テキスト形式のファイルが対象で、バイナリファイルは入らない[^3]

### テキストファイルとの違い

テキストファイルは、見出しや表を書く記法が決まっていない。Markdown は、見出し、リスト、表、コードブロックを決まった記号で書け、その記号で文書の区切りと階層を AI に伝えられる。

- OpenAI は、プロンプトの区切りと階層を示す書き方として、Markdown の見出しとリストを挙げている[^4]
- GitHub は、GitHub Copilot のコードレビューに渡す指示を、話題ごとに見出しで分けて箇条書きで書くと効果があると説明している[^5]
- Microsoft は、主要な LLM が、指示がなくても Markdown で応答することが多いと指摘している。このことから、LLM が大量の Markdown の文章で学習し、Markdown をよく理解しているとみている[^6]

### HTML との違い

HTML は、テキスト形式で文書の構造も表せるが、タグの記述が多く、トークン数が増える。トークンは、AI が文章を処理する単位である。コンテキストウィンドウには上限があるため（1.3）、同じ内容を少ないトークン数で渡せる形式が向いている。

ある Web ページを、HTML のままの場合と Markdown に変換した場合とで比べた例では、Markdown のほうがトークン数が約80%少なくなった[^7]。

<div class="bars" markdown>

| 形式 | トークン数 |
| --- | --- |
| HTML | <meter value="16180" max="16180"></meter> 16,180 |
| Markdown | <meter value="3150" max="16180"></meter> 3,150 |

</div>

### AI が作成する文書

AI エージェントが人に渡す文書も、Markdown が主流である。Claude Code の開発チームのメンバーは2026年5月に、「Markdown は、エージェントが人とやり取りするファイル形式の主流になった」と述べている[^8]。GitHub Copilot の実装計画や、Kiro や GitHub Spec Kit の仕様書・設計書も、Markdown のファイルである[^9]。

Markdown はテキスト形式なので、差分表示で、AI が書き換えた箇所を行単位で確認できる。

## 3.2 デメリット

| デメリット | 説明 |
| --- | --- |
| 複雑な表が書きにくい | GitHub や VS Code で使える表の記法では、セルを結合できない。セルの結合や、セル内での改行・箇条書きには HTML を書く必要がある |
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

[^1]: [About the Open XML SDK for Office（Microsoft Learn）](https://learn.microsoft.com/en-us/office/open-xml/about-the-open-xml-sdk)
[^2]: [File inputs（OpenAI API Docs）](https://developers.openai.com/api/docs/guides/file-inputs)
[^3]: [How Copilot understands your workspace（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agents/reference/workspace-context)
[^4]: [Prompt engineering（OpenAI API Docs）](https://developers.openai.com/api/docs/guides/prompt-engineering)
[^5]: [Using custom instructions to unlock the power of Copilot code review（GitHub Docs）](https://docs.github.com/en/copilot/tutorials/customize-code-review)
[^6]: [MarkItDown（Microsoft）の README「Why Markdown?」](https://github.com/microsoft/markitdown)
[^7]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
[^8]: [Using Claude Code: The unreasonable effectiveness of HTML（claude.dev Blog）](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/)
[^9]: [Plan work with agents in VS Code（VS Code Docs）](https://code.visualstudio.com/docs/agents/run/planning) ／ [Specs（Kiro Docs）](https://kiro.dev/docs/specs/) ／ [Spec-Driven Development Quickstart（GitHub Spec Kit）](https://github.github.com/spec-kit/quickstart.html)
