# 3. Markdown のメリット・デメリット

## 3.1 メリット

<div class="key-message" markdown>

Markdown のメリットは、**AI との親和性が高い**ことである。

</div>

親和性が高いのは、Markdown が、テキスト形式で、文書の構造を書け、書式の記述が少ないからである。Microsoft は、文書を Markdown に変換するツール「MarkItDown」で Markdown を選んだ理由に、この3点を挙げている[^1]。ほかの形式は、3点のどれかを満たさない。

<div class="rows-focus" markdown>

| 形式 | テキスト形式 | 文書の構造 | 書式の少なさ |
| --- | :---: | :---: | :---: |
| Word、Excel | × | ○ | × |
| テキストファイル | ○ | × | ○ |
| HTML | ○ | ○ | × |
| **Markdown** | ○ | ○ | ○ |

</div>

### テキスト形式

AI エージェントは、テキストのファイルを変換なしで読み取れる。Word や Excel のファイルは、ZIP にまとめた XML であり[^2]、AI に渡す前に変換が入る。

- 変換で内容が抜けることがある。OpenAI の API は、Word のファイルからテキストだけを取り出し、図やグラフは AI に渡さない。Excel のファイルは、シートごとに先頭の 1,000 行までを読み取る[^3]
- 変換してから渡すよう求める製品もある。Claude の API は、Word や Excel のファイルを、テキストか PDF に変換してから渡すよう案内している[^4]
- 検索の対象から外れることがある。VS Code が AI エージェントの検索のために作成する索引は、テキストファイルが対象で、バイナリファイルは入らない[^5]

テキストであれば、差分表示で、AI が書き換えた箇所を行単位で確認できる。

### 文書の構造

テキストファイルは、見出しや表を書く決まった記法がない。Markdown は、見出し、リスト、表、コードブロックを記号で書ける。この構造が、文書の区切りと階層を AI に伝える。

- OpenAI は、Markdown の見出しとリストが、区切りを示し、階層を AI に伝えるのに役立つと説明している[^6]
- GitHub は、GitHub Copilot に渡す指示を、話題ごとに見出しで分け、箇条書きで書くと効果があると説明している[^7]
- Microsoft は、主要な LLM が、指示がなくても Markdown で応答することから、大量の Markdown の文章で学習し、Markdown をよく理解しているとみている[^1]

### 書式の少なさ

書式の記述が少ないと、トークン数を抑えられる。トークンは、AI が文章を処理する単位である。コンテキストウィンドウには上限があり、情報が増えると出力の精度も下がるため（1.3）、同じ内容を少ないトークン数で渡せる形式が向いている。

ある Web ページを、HTML のままの場合と Markdown に変換した場合とで比べた例では、Markdown のほうがトークン数が約80%少なくなった[^8]。

<div class="bars" markdown>

| 形式 | トークン数 |
| --- | --- |
| HTML | <meter value="16180" max="16180"></meter> 16,180 |
| Markdown | <meter value="3150" max="16180"></meter> 3,150 |

</div>

### AI エージェントでの採用

この3点を満たす Markdown を、AI エージェントは、読む文書にも書く文書にも使っている。

- 読む文書：AI エージェントに渡すルールやスキルは、Markdown のファイルである（1.3）
- 書く文書：AI エージェントが人に渡す文書は、Markdown が主流である。Claude Code の開発チームは2026年5月に、「Markdown は、エージェントが人とやり取りするファイル形式の主流になった」と述べている[^9]。GitHub Copilot の実装計画や、Kiro や GitHub Spec Kit の仕様書・設計書も、Markdown のファイルである[^10]

仕様書や設計書も Markdown で書くと、AI エージェントが作成した文書を、変換なしで次の作業のコンテキストにできる。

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

[^1]: [MarkItDown（Microsoft）の README「Why Markdown?」](https://github.com/microsoft/markitdown)
[^2]: [About the Open XML SDK for Office（Microsoft Learn）](https://learn.microsoft.com/en-us/office/open-xml/about-the-open-xml-sdk)
[^3]: [File inputs（OpenAI API Docs）](https://developers.openai.com/api/docs/guides/file-inputs)
[^4]: [PDF support（Claude Platform Docs）](https://platform.claude.com/docs/en/build-with-claude/pdf-support)
[^5]: [How Copilot understands your workspace（Visual Studio Code Docs）](https://code.visualstudio.com/docs/agents/reference/workspace-context)
[^6]: [Prompt engineering（OpenAI API Docs）](https://developers.openai.com/api/docs/guides/prompt-engineering)
[^7]: [Using custom instructions to unlock the power of Copilot code review（GitHub Docs）](https://docs.github.com/en/copilot/tutorials/customize-code-review)
[^8]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
[^9]: [Using Claude Code: The unreasonable effectiveness of HTML（claude.dev Blog）](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/)
[^10]: [Plan work with agents in VS Code（VS Code Docs）](https://code.visualstudio.com/docs/copilot/agents/planning) ／ [Specs（Kiro Docs）](https://kiro.dev/docs/specs/) ／ [Quick Start Guide（GitHub Spec Kit）](https://github.github.com/spec-kit/quickstart.html)
