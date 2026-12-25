---
sources:
  S1:
    name: "Obsidian Help: Obsidian CLI"
    url: "https://obsidian.md/help/cli"
    checked: "2026-12-24"
  S2:
    name: "Obsidian Help: Obsidian Headless"
    url: "https://obsidian.md/help/headless"
    checked: "2026-12-24"
---

# コマンドの起動の理由

[判断ファイル](../references/command-launch.md)

## 答え方の理由

### 0. 判断全体

- （知見）「Troubleshooting」の節に、CLI は起動中のアプリにつなぐと書いてある。（出典：S1）

### 1. Windows では `Obsidian.com` を呼び、`Obsidian.exe` を CLI として呼ばない

1. （知見）Windows の 1.16.2 で、Git Bash の `obsidian` は `Obsidian.exe` に解決され、検索は6回とも結果が空だった。同じ検索を `obsidian.com` で呼ぶと、結果が返った。（実測：2026-12-24〜2026-12-24・6件）
2. （知見）`version`・`read`・`vault` は、`Obsidian.exe` でも結果が返り、先頭に空行が入った。PowerShell から `Obsidian.exe` を直接呼んだときも、空行が入った。（実測：2026-12-24〜2026-12-24・7件）

### 2. Git Bash では、`/` で始まる値のパス変換を止める

1. （知見）`/` で始まる語の検索が、2種類のコマンドでどちらもエラーになり、`MSYS_NO_PATHCONV=1` を付けると結果が返った。（実測：2026-12-24〜2026-12-24・4件）

### 3. アプリが起動していなければ、コマンドに起動を任せず、先にアプリを開く

1. （原因）公式の文書の「Get started」の節を根拠に、指示者へ「最初のコマンドで立ち上がる」と伝えたが、Windows の 1.16.2 で試したら違った。（発生日：2026-12-24）
2. （知見）アプリを閉じた状態で `Obsidian.com` を呼ぶと、どれも終了コード 1 で、1分待ってもアプリは立ち上がらなかった。（実測：2026-12-24〜2026-12-24・13件）
3. （原因）アプリを閉じた状態で、Git Bash から `Obsidian.exe` に検索を渡したら、それがアプリの本体になり、2分の上限までコマンドが戻らなかった。（発生日：2026-12-24）

### 4. 起動の途中のエラーを、コマンドが無いとみなさない

1. （知見）約64万ファイルの保管庫で、起動の直後に `vault` を呼ぶと、25秒待ってから「コマンドが無い」のエラーが終了コード 0 で返り、約30秒後に同じコマンドが通った。（実測：2026-12-24〜2026-12-24・1件）

### 5. アプリを動かせない環境では、CLI ではなく Obsidian Headless を使う

1. （知見）CLI はアプリを操作し、Headless はアプリなしで動くと書いてある。「Services」の節にあるのは、Sync と Publish だけ。（出典：S2）

## 判断定数の理由

なし
