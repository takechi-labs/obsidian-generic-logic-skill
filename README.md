# obsidian-cli-generic-logic-skill

Obsidian を、主に CLI（`obsidian` コマンド）で扱うときの、一般的な判断を持つロジックスキル。
CLI の有効化、コマンドの起動、保管庫とファイルの指定、本文の書き込み、結果の見分け方、CSS スニペットの適用、拡張子の表示、プロパティの型について、仕様と、動かして分かった癖とその避け方を答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) か [Codex](https://developers.openai.com/codex)
- [Obsidian](https://obsidian.md/download) のデスクトップアプリ（インストーラーのバージョンが 1.12.7 以上）

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/takechi-labs/obsidian-cli-generic-logic-skill.git .claude/skills/obsidian-cli-generic-logic-skill
```

## セットアップ

### CLIを有効にする

1. Obsidian の設定を開き、「General」（日本語の画面では「Obsidianについて」）の「高度な設定」にある「コマンドラインインターフェース」をオンにする。
2. 続けて出る画面で「登録」を押す。
3. ターミナルを開き直し、`obsidian version` でバージョンが表示されるのを確かめる。Windows の Git Bash では `obsidian.com version` にする。

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接聞くときも、`/obsidian-cli-generic-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

- 「/obsidian-cli-generic-logic-skill このPCで Obsidian の CLI を使えるようにして」
- 「/obsidian-cli-generic-logic-skill 保管庫から「買い物」と書いたメモを探して」
- 「/obsidian-cli-generic-logic-skill Git Bash で検索の結果が空になるのはなぜ？」
- 「/obsidian-cli-generic-logic-skill ファイル一覧に .md の拡張子を出して」
- 「/obsidian-cli-generic-logic-skill プロパティの型は、マークダウンのファイルに保存される？」
