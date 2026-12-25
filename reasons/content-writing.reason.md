---
sources:
  S1:
    name: "Obsidian Help: Obsidian CLI"
    url: "https://obsidian.md/help/cli"
    checked: "2026-12-24"
---

# 本文の書き込みの理由

[判断ファイル](../references/content-writing.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. `create` は、同じ名前があると、番号を付けた別のファイルを作る

1. （知見）同じパスで2回 `create` すると、2回目は ` 1` の付いた別のファイルになり、元のファイルは変わらなかった。`overwrite` を付けると `Overwrote: ` が返り、元のファイルが置き換わった。（実測：2026-12-24〜2026-12-24・2件）

### 2. Windows のパスやコードを含む本文には、`raw` を付ける

1. （知見）`C:\new\table` を `append` すると、改行とタブに化けた。`raw` を付けると、そのまま書けた。`raw` と実際の改行を一緒に渡すと、どちらも意図のとおりになった。（実測：2026-12-24〜2026-12-24・3件）

### 3. `delete` は、`permanent` を付けない

1. （知見）「Files and folders」の節に、`delete` は既定でゴミ箱へ移し、`permanent` はゴミ箱を通らないと書いてある。（出典：S1）
2. （知見）Windows で `permanent` を付けずに消すと、ごみ箱に入った。（実測：2026-12-24〜2026-12-24・1件）

## 判断定数の理由

なし
