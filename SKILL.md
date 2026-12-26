---
name: obsidian-generic-logic-skill
description: "文脈: Obsidian。種類: 一般的な業務知識。使う場面: 名前で指名されたときだけ使い、会話の内容からは選ばない。"
metadata:
  skill-version: "0.11.0"
  design-name: "人の判断を切り出すAgent Skillsの設計"
  design-version: "9.0.0"
  design-url: "https://app.notion.com/p/3eaf2fd6925e8102b86fee3b6b3dd5a3"
---

# 索引

| 判断名 | 扱うこと | ファイル | 依存する判断 | 計算 |
|---|---|---|---|---|
| CLIの有効化 | Obsidian の CLI を使えるようにするとき、何がそろっているかをどう確かめ、どこで有効にし、登録で何が変わるか | [cli-setup.md](references/cli-setup.md) | — | — |
| コマンドの起動 | Obsidian の CLI のコマンドを動かすとき、どの実行ファイルを呼び、アプリが起動していないときにどうするか | [command-launch.md](references/command-launch.md) | — | — |
| 対象の指定 | Obsidian の CLI で保管庫やファイルを指すとき、どの引数をどこに書き、何が対象から外れるか | [target-selection.md](references/target-selection.md) | — | — |
| 本文の書き込み | Obsidian の CLI でファイルを作る・本文を足すとき、同じ名前のファイルと、本文の中の `\` がどう扱われるか | [content-writing.md](references/content-writing.md) | — | — |
| 結果の見分け方 | Obsidian の CLI のコマンドが返した結果を、成功と失敗のどちらと、何で見分けるか | [result-check.md](references/result-check.md) | — | — |
| CSSスニペットの適用 | Obsidian の見た目を CSS スニペットで変えるとき、どこに置き、どう有効にし、効いたかを何で確かめるか | [css-snippet.md](references/css-snippet.md) | — | — |
| 拡張子の表示 | Obsidian のファイル一覧や、開いているファイルの上の名前に、`.md` などの拡張子を表示させたいとき、どの方法を使い、どこまで表示されるか | [file-extension-display.md](references/file-extension-display.md) | `css-snippet.md` | — |
| 隠しファイルの表示 | `.` で始まるファイルとフォルダを、Obsidian のファイル一覧に表示させたいとき、どの方法を使い、どこまでを出すか | [hidden-file-display.md](references/hidden-file-display.md) | `plugin-setup.md` | — |
| 開いたときの表示モード | Obsidian でノートを開いたときに、閲覧モードと編集モードのどちらで開くかを決めたいとき、どの設定を使い、どこまで効き、足りない分をどう補うか | [default-view-mode.md](references/default-view-mode.md) | `plugin-setup.md` | — |
| Git で管理する保管庫の同期 | Git で管理している保管庫を、Obsidian の画面から pull・commit・push したいとき、何を使い、どこまで自動にし、何に気をつけるか | [git-sync.md](references/git-sync.md) | `plugin-setup.md` | — |
| プラグインの導入と自作 | Obsidian にコミュニティプラグインや自作のプラグインを入れるとき、何を伝え、どこに置き、どう確かめ、起動しなくなったらどう戻すか | [plugin-setup.md](references/plugin-setup.md) | — | — |
| プロパティの型 | Obsidian のプロパティの型（文字・リスト・日付など）を決める・変えるとき、どの型を選び、型がどこに保存され、ほかの人やほかのファイルにどう効くか | [property-type.md](references/property-type.md) | — | — |

# 手続きに使う道具

なし

# このスキルの設計上の決まりごと

1. このスキルは判断を答えるだけで、判断の対象もデータも持たない。対象の値は、材料の写しとして受け取る。データを取りに行かず、保存もせず、IDも受け取らない。
2. 答える範囲は、聞きたい事を索引の「扱うこと」と照らして決める。索引の「依存する判断」にある判断を、先に出す。
3. 判断ファイルの「求める材料」がそろわなければ答えない。計算がある判断は、`uv run <skill-dir>/scripts/judge.py <判断> <材料.json>` で計算する。<判断> は `references/` のファイル名。依存する判断の材料も、一緒に渡す。
4. 答えは、指定された形にそろえ、当てはめた答え方と組にして返す。理由のファイル（`reasons/<判断>.reason.md`）は、当てはめるときは読まず、判断を足す・直すときと、指示者に理由を聞かれたときだけ読む。
5. 中核判断は、判断ファイルで答えられなければ、一般論で答えず「判断が無い」と返す。「未決」に当たったら、未決であることと、決めるまでの暫定の扱いを含める。一般的な業務知識は、判断ファイルに無いことを一般知識で補ってよい。
6. 読み込まれたら、索引の「扱うこと」に当たる作業で、その判断ファイルに従う。どの道具をどう呼ぶかは、判断ファイルの「道具」が示す。手続きは代わりに行わず、呼び出し側が道具を呼ぶ。操作する対象のIDは、材料ではなく、道具の引数で渡す。
