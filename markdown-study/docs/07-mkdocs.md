# 7. MkDocs と HTML 化

- MkDocs は、Markdown のファイルから HTML のサイトを作るツール。設定は `mkdocs.yml` の1ファイルに書く[^1]
- HTML にすると、Markdown を知らない人も、ブラウザだけで読める
- この資料も MkDocs で HTML にしている

```mermaid
flowchart LR
    A["Markdown<br/>docs/*.md"] --> C["mkdocs build"]
    B["設定<br/>mkdocs.yml"] --> C
    C --> D["HTML<br/>site/*.html"]
    D --> E["Web サーバーに置き、<br/>ブラウザで読む"]
```

## 7.1 フォルダ構成

この資料のフォルダ構成です。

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

## 7.2 mkdocs.yml

この資料の `mkdocs.yml` から、主な設定を抜き出したものです。

```yaml
site_name: Markdown 勉強会     # サイト名
theme:
  name: material               # テーマ（見た目）
  language: ja
markdown_extensions:
  - attr_list                  # 画像の大きさの指定（6.4）
  - pymdownx.superfences:      # Mermaid の表示（5章）
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
nav:                           # 左側に出る目次
  - 概要: index.md
  - 1. 最新の AI 動向: 01-ai-trends.md
```

## 7.3 コマンド

Python が入った PC で、次のコマンドを実行します。

| コマンド | 動作 |
| --- | --- |
| `pip install mkdocs-material` | MkDocs と、テーマの Material for MkDocs をインストールする |
| `mkdocs serve` | 手元の PC でサイトを表示する。Markdown を保存すると、表示が更新される |
| `mkdocs build` | `site/` フォルダに HTML を出力する |

!!! note "Material for MkDocs の保守期限"

    テーマの Material for MkDocs は、2027年5月5日で保守が終わります。`mkdocs build` の実行時にも、その案内が表示されます。開発元は後継のツール「Zensical」に開発を移しており、Zensical は `mkdocs.yml` を読めます（プラグインは一部のみ対応）[^2]。

## 7.4 公開

- `site/` フォルダの中身を Web サーバーに置くと、サイトとして公開できる[^3]
- この資料は、GitHub に push すると、GitHub Actions が `mkdocs build` を実行し、GitHub Pages に公開する

[^1]: [MkDocs](https://www.mkdocs.org/)
[^2]: [Zensical – A modern static site generator（Material for MkDocs）](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/)
[^3]: [Deploying your docs（MkDocs）](https://www.mkdocs.org/user-guide/deploying-your-docs/)
