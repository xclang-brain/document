# 4. SKILL.md の書き方

SKILL.md には、Copilot がスキルを選ぶための name と description と、作業の手順を書く[^1]。

```markdown title=".github/skills/code-review/SKILL.md"
---
name: code-review
description: C のソースコードの変更を、課のレビュー観点でレビューする。コードのレビューを頼まれたときや、プルリクエストを作成する前に使う。
---

# コードレビュー

1. `git diff main` で、変更したファイルと行を確認する
2. `scripts/run-cppcheck.sh` を実行し、静的解析の警告を確認する
3. 変更した行を、[レビュー観点](references/checklist.md)の項目ごとに確認する
4. 指摘を、[報告のひな形](assets/report-template.md)の形式で出力する

指摘は、変更した行だけを対象にする。
```

## 4.1 name と description

先頭の `---` で囲んだ部分に、name と description を書く[^1]。

| 項目 | 書くこと | 決まり |
| --- | --- | --- |
| name | スキルの名前。`/code-review` のように、呼び出すときに使う[^2] | 小文字の英数字とハイフン、64文字まで。フォルダ名と同じにする |
| description | 何をするか、いつ使うか | 1,024文字まで |

Copilot は、3章の発見の段階で、description を読んでスキルを選ぶ。そのため、description には、依頼に出てくる語を入れる[^1]。

| | description |
| --- | --- |
| よくない | レビューする。 |
| よい | C のソースコードの変更を、課のレビュー観点でレビューする。コードのレビューを頼まれたときや、プルリクエストを作成する前に使う。 |

## 4.2 本文

本文には、作業の手順を順に書く。入力と出力の例や、例外の扱いも書く[^1]。

本文は、スキルが選ばれたときに全体が読み込まれる。500行以内にし、長い資料は付属のファイルに分ける[^1]。

[^1]: [Specification（Agent Skills）](https://agentskills.io/specification)
[^2]: [GitHub Copilot CLI のスキルを追加する（GitHub Docs）](https://docs.github.com/ja/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
