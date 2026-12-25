# obsidian-generic-logic-skill

Obsidian を扱うときの、一般的な判断を持つロジックスキル。
CLI（`obsidian` コマンド）の使い方、見た目の変え方（CSS スニペット・拡張子の表示）、隠しファイルの表示、プラグインの導入と自作、プロパティの型について、仕様と、動かして分かった癖とその避け方を答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) か [Codex](https://developers.openai.com/codex)
- [Obsidian](https://obsidian.md/download) のデスクトップアプリ（インストーラーのバージョンが 1.12.7 以上）

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/takechi-labs/obsidian-generic-logic-skill.git .claude/skills/obsidian-generic-logic-skill
```

## セットアップ

### CLIを有効にする

1. Obsidian の設定を開き、「General」（日本語の画面では「Obsidianについて」）の「高度な設定」にある「コマンドラインインターフェース」をオンにする。
2. 続けて出る画面で「登録」を押す。
3. ターミナルを開き直し、`obsidian version` でバージョンが表示されるのを確かめる。Windows の Git Bash では `obsidian.com version` にする。

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接聞くときも、`/obsidian-generic-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

- 「/obsidian-generic-logic-skill このPCで Obsidian の CLI を使えるようにして」
- 「/obsidian-generic-logic-skill 保管庫から「買い物」と書いたメモを探して」
- 「/obsidian-generic-logic-skill Git Bash で検索の結果が空になるのはなぜ？」
- 「/obsidian-generic-logic-skill ファイル一覧に .md の拡張子を出して」
- 「/obsidian-generic-logic-skill プロパティの型は、マークダウンのファイルに保存される？」
- 「/obsidian-generic-logic-skill .env や .git も一覧に出したい」
- 「/obsidian-generic-logic-skill 自作のプラグインを入れたら Obsidian が開かなくなった」
