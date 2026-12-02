# 8. MkDocs と HTML 化

- MkDocs は、Markdown のファイルから Web サイト（HTML）を生成するツール。設定は `mkdocs.yml` の1ファイルにまとめる[^1]
- HTML に変換しておけば、Markdown を知らない人でもブラウザだけで読める

```mermaid
flowchart LR
    A["Markdown<br/>docs/*.md"] --> C["mkdocs build"]
    B["設定<br/>mkdocs.yml"] --> C
    C --> D["HTML<br/>site/*.html"]
    D --> E["Web サーバーに置いて<br/>ブラウザで閲覧"]
```

## 8.1 フォルダ構成

フォルダ構成の例です。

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

## 8.2 mkdocs.yml

`mkdocs.yml` の例です（主な設定のみ）。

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

## 8.3 コマンド

Python がインストールされた PC で、次のコマンドを実行します。

| コマンド | 動作 |
| --- | --- |
| `pip install mkdocs-material` | MkDocs と、テーマの Material for MkDocs をインストールする |
| `mkdocs serve` | 手元の PC でサイトをプレビューする。Markdown のファイルを保存すると表示が自動で更新される |
| `mkdocs build` | `site/` フォルダに HTML を出力する |

## 8.4 公開

`site/` フォルダの中身を Web サーバーに置けば、サイトとして公開できます[^2]。

## おわりに

実は、この資料も Markdown で書き、MkDocs で HTML に変換したものです。

- 8.1 のフォルダ構成と 8.2 の `mkdocs.yml` は、この資料で実際に使っているもの
- 公開には GitHub Actions を使っている。GitHub に push すると `mkdocs build` が自動で実行され、GitHub Pages に公開される

[^1]: [MkDocs](https://www.mkdocs.org/)
[^2]: [Deploying your docs（MkDocs）](https://www.mkdocs.org/user-guide/deploying-your-docs/)
