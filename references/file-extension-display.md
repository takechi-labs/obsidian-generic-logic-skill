# 拡張子の表示

## 扱うこと

Obsidian のファイル一覧や、開いているファイルの上の名前に、`.md` などの拡張子を表示させたいとき、どの方法を使い、どこまで表示されるか

## 答え方

### 0. 判断全体

スニペットの置き方と有効にする方法は、この判断では答えない（→ [CSSスニペットの適用](css-snippet.md)）。

### 1. `.md` の拡張子は、設定では出せないので、CSS スニペットで出す

ファイル一覧にも、開いているファイルの上の名前にも、`.md` の拡張子を出す設定は無い。設定「Show all file types」をオンにしても、`.md` の拡張子は出ない。この設定は、Obsidian が開けない種類のファイル（`.txt`・`.exe` など）を、一覧に出すかどうかを決めるもの。`.md` は、CSS スニペットで名前の後ろに足す。拡張子を見せるために、ファイル名を変えない。

| ファイル | ファイル一覧の初めの表示 |
|---|---|
| `.md` | 名前だけ。拡張子は出ない |
| `.md` のほかで、Obsidian が開ける種類（`.jpg`・`.mp4` など） | 名前の横に、拡張子のラベルが出る |
| Obsidian が開けない種類 | 一覧に出ない。「Show all file types」をオンにすると出る |

### 2. `.md` は、名前の要素ではなく、名前を囲む要素の後ろに足す

`.md` は、名前を囲む要素の `::after` に足す。名前の要素の `::after` に足さない。名前の要素は、長い名前を「…」で切るので、そこに足した `.md` も一緒に切れて見えなくなる。

| 出す所 | 足す要素 | 足さない要素（名前） | `.md` だけに絞る条件 |
|---|---|---|---|
| ファイル一覧 | `nav-file-title` | `nav-file-title-content` | `data-path` の末尾が `.md` |
| 開いているファイルの上の名前 | `view-header-title-container` | `view-header-title` | 囲む `workspace-leaf-content` の `data-type` が `markdown` |

上の名前の要素は、初めは縮まないので、幅が狭いと `.md` が枠の外に押し出される。名前の要素を縮むようにして、`.md` の場所を残す。

### 3. 名前を変えている間は、足した `.md` を外す

名前を変えている間は、スニペットの対象から外す。ファイル一覧では、行の中に `is-being-renamed` の要素がある間、上の名前では、名前の欄にカーソルがある間（`:focus-within`）が、これに当たる。外さないと、入力中の名前の後ろにも `.md` が見え、名前の一部と取り違える。

### 4. 変わるのは、CSS で指した所の見た目だけ

スニペットで変わるのは、CSS で指した所の見た目だけ。ファイル名とリンクは変わらない。ファイル一覧だけに足しても、上の名前・タブ・本文の上の題・リンクの候補には `.md` は出ない。出す所ごとに、CSS を足す。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 拡張子を出したいファイルの種類 | 対象の値 | ○ | 拡張子の一覧（例：`[".md"]`） | 判断できない |
| スニペットの適用の答え | 別の判断 | ○ | [css-snippet.md](css-snippet.md) の答え | 答え方1を、CSS を示すところまでにする |

## 計算

なし

## 道具

答え方1〜3：ファイル一覧には、次の CSS を使う。

```css
.nav-file-title[data-path$=".md"]:not(:has(.is-being-renamed))::after {
  content: ".md";
  flex-shrink: 0;
  color: var(--text-faint);
}
```

開いているファイルの上の名前には、次の CSS を使う。

```css
.workspace-leaf-content[data-type="markdown"] .view-header-title-container:not(:focus-within)::after {
  content: ".md";
  flex-shrink: 0;
  margin-inline-start: calc(-1 * var(--size-4-1));
  color: var(--text-faint);
}
.workspace-leaf-content[data-type="markdown"] .view-header-title-container:not(:focus-within) .view-header-title {
  flex-shrink: 1;
  min-width: 0;
}
```
