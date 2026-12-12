# 4. SKILL.md の書き方

SKILL.md には、Copilot がスキルを選ぶための name と description と、作業の手順を書く[^1]。

```markdown title=".github/skills/code-review/SKILL.md"
---
name: code-review
description: C のソースコードの変更を、課のレビュー観点でレビューする。コードのレビューを頼まれたときや、プルリクエストを作成する前に使う。
---

# コードレビュー

1. `git diff main` で、変更したファイルと行を確認する
2. 変更した行を、次の観点で確認する
    - 待ちループ：ハードウェアを待つループに、タイムアウトがある
    - 割り込み：割り込み処理と共有する変数に `volatile` が付いている
    - 戻り値：関数の戻り値を確認している
    - バッファ：配列の添字が、配列の大きさを超えない
    - 数値：意味のある数値を、マクロで定義している
3. 指摘を、次の形式の表で出力する

| ファイル:行 | 重要度 | 指摘 | 修正案 |
| --- | --- | --- | --- |
| uart.c:42 | 高 | 受信待ちのループにタイムアウトがない | 経過時間を確認し、上限で抜ける |

指摘は、変更した行だけを対象にする。
```

## 4.1 name と description

先頭の `---` で囲んだ部分に、name と description を書く[^1]。

| 項目 | 書くこと | 決まり |
| --- | --- | --- |
| name | スキルの名前。`/code-review` のように、呼び出すときに使う[^2] | 小文字の英数字とハイフン、64文字まで。フォルダ名と同じにする |
| description | 何をするかと、どんな依頼のときに使うか | 1,024文字まで |

Copilot は、依頼の内容と description を照らしてスキルを選ぶ（3章）。そのため、description には、どんな依頼のときに使うかを、依頼に出てくる語で書く[^3]。

| | description |
| --- | --- |
| よくない | レビューする。 |
| よい | C のソースコードの変更を、課のレビュー観点でレビューする。**コードのレビューを頼まれたとき**や、**プルリクエストを作成する前**に使う。 |

## 4.2 本文

本文には、一般的なレビューのしかたは書かず、Copilot が知らない課の決まりだけを書く[^4]。

決まりは、作業の順に手順として書く。出力の形式は、文章で説明せず、表の例で示す[^4]。

本文は、スキルが選ばれるたびに全体が読み込まれる。500行以内にし、長くなる資料は別のファイルに分ける[^1]。

[^1]: [Specification（Agent Skills）](https://agentskills.io/specification)
[^2]: [GitHub Copilot CLI のスキルを追加する（GitHub Docs）](https://docs.github.com/ja/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
[^3]: [Optimizing skill descriptions（Agent Skills）](https://agentskills.io/skill-creation/optimizing-descriptions)
[^4]: [Best practices for skill creators（Agent Skills）](https://agentskills.io/skill-creation/best-practices)
