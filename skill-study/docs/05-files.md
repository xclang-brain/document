# 5. 付属ファイル

作業に使うファイルは、役割ごとのフォルダに置き、SKILL.md の手順から参照する[^1]。

| フォルダ | 置くもの[^1] | `code-review` の例 |
| --- | --- | --- |
| scripts/ | AI エージェントが実行するスクリプト | `run-cppcheck.sh`：変更した `.c` ファイルを静的解析する |
| references/ | 必要なときに読む資料 | `checklist.md`：課のレビュー観点 |
| assets/ | ひな形やデータ | `report-template.md`：指摘の報告の形式 |

SKILL.md からは、スキルのフォルダからの相対パスで参照する[^1]。

```markdown
3. 変更した行を、[レビュー観点](references/checklist.md)の項目ごとに確認する
```

レビュー観点を references/ に分けると、観点が増えても、SKILL.md の本文は長くならない。

```markdown title=".github/skills/code-review/references/checklist.md"
# レビュー観点

| 観点 | 確認すること |
| --- | --- |
| 待ちループ | ハードウェアを待つループに、タイムアウトがある |
| 割り込み | 割り込み処理と共有する変数に `volatile` が付いている |
| 戻り値 | 関数の戻り値を確認している |
| バッファ | 配列の添字が、配列の大きさを超えない |
| 数値 | 意味のある数値を、マクロで定義している |
```

[^1]: [Specification（Agent Skills）](https://agentskills.io/specification)
