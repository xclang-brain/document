# 7. GitHub Actions

GitHub Actions を使うと、プルリクエストのたびに、ビルドとテストを自動で実行できる[^1]。

## 7.1 仕組み

リポジトリで起きたイベントをきっかけに、ワークフローが起動する[^1]。

<picture>
  <source media="(max-width: 600px)" srcset="img/actions-narrow.png 2x">
  <img src="img/actions.png" alt="プルリクエストのイベントで、ワークフローが起動する。ワークフローのジョブは、ランナーの上で、リポジトリの取得、ビルド、テストのステップを順に実行し、成功か失敗の結果を返す">
</picture>

| 用語 | 内容 |
| --- | --- |
| ワークフロー | 自動で実行する処理の定義。リポジトリの `.github/workflows` に、YAML ファイルで置く |
| イベント | ワークフローを起動するきっかけ。プルリクエストの作成、push など |
| ジョブ | 1つのランナーで実行する、ステップのまとまり |
| ステップ | 実行するコマンド、またはアクション |
| アクション | よく使う処理を、再利用できるようにまとめたもの |
| ランナー | ジョブを実行するサーバー。GitHub が用意するランナーと、自分たちで用意するランナーがある |

## 7.2 ワークフローの例

次のワークフローは、プルリクエストを作成したときと、そのブランチに push したときに、ビルドとテストを実行する[^2]。

```yaml title=".github/workflows/test.yml"
name: test
on: pull_request                   # イベント
jobs:
  test:                            # ジョブ
    runs-on: ubuntu-latest         # ランナー（GitHub が用意する Ubuntu）
    steps:
      - uses: actions/checkout@v6  # ステップ 1：リポジトリを取得するアクション
      - run: make                  # ステップ 2：ビルド
      - run: make test             # ステップ 3：テスト
```

## 7.3 結果の確認

結果は、プルリクエストの「Checks」タブに表示される[^3]。失敗したときは、ログでステップごとの結果を確認する[^4]。

![GitHub Actions のジョブのログ。ステップごとに、結果と実行時間が表示されている](img/gh-actions-log.png){ width="560" }

`main` の保護の設定で必須にすると、ワークフローが成功するまで、プルリクエストをマージできない[^3]。

[^1]: [GitHub Actionsについて（GitHub Docs）](https://docs.github.com/ja/actions/get-started/understand-github-actions)
[^2]: [ワークフローをトリガーするイベント（GitHub Docs）](https://docs.github.com/ja/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)
[^3]: [状態の確認（GitHub Docs）](https://docs.github.com/ja/pull-requests/reference/status-checks)
[^4]: [GitHub Actionsのクイック スタート（GitHub Docs）](https://docs.github.com/ja/actions/get-started/quickstart)。画像は、このページのもの（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)）
