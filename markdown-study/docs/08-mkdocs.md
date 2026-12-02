# 8. MkDocs と HTML 化

## 8.1 Markdown と HTML の使い分け

原稿は Markdown で書き、AI には Markdown のまま渡し、人は HTML に変換したものを読む、という使い分けが広がっている。

```mermaid
flowchart LR
    M["Markdown<br/>（原稿）"] -->|"そのまま渡す"| AI(["AI"])
    M -->|"HTML に変換"| H["HTML"]
    H -->|"ブラウザで読む"| P(["人"])
```

- 開発ツールの公式ドキュメントには、人向けの HTML のページとは別に、同じ内容の Markdown を提供しているものがある。VS Code や Claude Code のドキュメントは、URL の末尾に `.md` を付けると Markdown で取得できる[^1]
- Cloudflare は、同じ Web ページを、人には HTML で、AI には Markdown で返す機能を2026年2月に公開した[^2]
- Claude Code の開発チームは、人が読む出力には、Markdown より読みやすい HTML を使うことが増えていると紹介している（2026年5月）[^3]

## 8.2 MkDocs

この使い分けを実現する手段の1つが MkDocs である。

- MkDocs は、Markdown のファイルから Web サイト（HTML）を生成するツール[^4]
- 設定は `mkdocs.yml` の1ファイルにまとめる
- 生成した Web サイトは、Markdown を知らない人でもブラウザだけで読める

## 8.3 フォルダ構成

フォルダ構成の例を示す。

```text
markdown-study/
├── mkdocs.yml            # 設定（サイト名、テーマ、目次）
└── docs/                 # Markdown と画像を置く
    ├── index.md
    ├── 01-ai-trends.md
    ├── …
    └── img/
        └── uart-frame.png
```

## 8.4 mkdocs.yml

`mkdocs.yml` の例を示す（主な設定のみ）。

```yaml
site_name: Markdown 勉強会     # サイト名
theme:
  name: material               # テーマ（見た目）
  language: ja
markdown_extensions:
  - attr_list                  # 画像の大きさの指定（7.4）
  - pymdownx.superfences:      # Mermaid の表示（6章）
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
nav:                           # 左側に出る目次
  - 概要: index.md
  - 1. 最新の AI 動向: 01-ai-trends.md
```

## 8.5 コマンド

Python がインストールされた PC で、次のコマンドを実行する。

| コマンド | 動作 |
| --- | --- |
| `pip install mkdocs-material` | MkDocs と、テーマの Material for MkDocs をインストールする |
| `mkdocs serve` | 手元の PC でサイトをプレビューする。Markdown のファイルを保存すると表示が自動で更新される |
| `mkdocs build` | `site/` フォルダに HTML を出力する |

## 8.6 公開

`site/` フォルダの中身を Web サーバーに置けば、サイトとして公開できる[^5]。

公開先としてよく使われるのが、GitHub Pages（GitHub のリポジトリから Web サイトを公開する機能）である。GitHub Actions（GitHub 上で処理を自動実行する機能）と組み合わせると、ビルドから公開までを自動化できる[^6]。

1. Markdown のファイルを編集し、プルリクエスト（変更のレビュー依頼）を出す
2. レビューを受けて、マージ（変更の取り込み）する
3. GitHub Actions が自動でビルドし、GitHub Pages に公開する

## おわりに

この資料も Markdown で書き、MkDocs で HTML に変換したものである。

[^1]: [Markdown and Visual Studio Code（Markdown 版）](https://code.visualstudio.com/docs/languages/markdown.md) ／ [概要（Claude Code Docs、Markdown 版）](https://code.claude.com/docs/ja/overview.md)
[^2]: [Introducing Markdown for Agents（Cloudflare Blog）](https://blog.cloudflare.com/markdown-for-agents/)
[^3]: [Using Claude Code: The unreasonable effectiveness of HTML（claude.dev Blog）](https://claude.dev/blog/using-claude-code-the-unreasonable-effectiveness-of-html/)
[^4]: [MkDocs](https://www.mkdocs.org/)
[^5]: [Deploying your docs（MkDocs）](https://www.mkdocs.org/user-guide/deploying-your-docs/)
[^6]: [Publishing your site（Material for MkDocs）](https://squidfunk.github.io/mkdocs-material/publishing-your-site/)
