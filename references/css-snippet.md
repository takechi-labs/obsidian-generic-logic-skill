# CSSスニペットの適用

## 扱うこと

Obsidian の見た目を CSS スニペットで変えるとき、どこに置き、どう有効にし、効いたかを何で確かめるか

## 答え方

### 0. 判断全体

どの実行ファイルでコマンドを呼ぶかは、この判断では答えない（→ [コマンドの起動](command-launch.md)）。

### 1. スニペットは、保管庫ごとの設定フォルダの `snippets` に置く

スニペットは、保管庫の直下の設定フォルダ（初期値は `.obsidian`）の `snippets/<名前>.css` に置く。`snippets` は初めは無いので、無ければ作る。効くのはその保管庫だけで、ほかの保管庫でも使うなら、それぞれに置く。設定フォルダは `.` で始まるので、CLI の `create` では書けない。ファイルを直接書く。

### 2. 置いただけでは効かないので、名前を指して有効にする

置いただけでは効かない。CLI の `snippet:enable` か、設定の「外観」の「CSS スニペット」で有効にする。CLI で渡す名前には、`.css` を付けない。置いた直後でも、アプリの再起動も再読み込みも無しに、CLI で有効にできる。名前が無いときの `Error: Snippet "…" not found.` も、終了コード 0 で返る。

### 3. 効いたかは、有効の一覧だけで決めず、数秒待ってから画面で確かめる

有効の一覧に出ることは、CSS が狙った所に当たったことを示さない。画面か、要素に当たっているスタイルを見て確かめる。切り替えの直後は前の見た目のままなので、数秒待ってから見る。直後の結果で、効いていないと決めない。要素に当たっているスタイルだけで決めず、最後は画面で見る。スタイルが当たっていても、はみ出した所が切れて見えないことがある。

アプリの窓がほかの窓に隠れている間は、`dev:screenshot` が、隠れる前の古い画面を返す。画面に出ていないことを、効いていないとみなす前に、窓が隠れていないかを確かめる。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 当てる CSS と、当てる保管庫 | 対象の値 | ○ | CSS の本文と、保管庫のフォルダのパス | 判断できない |

## 計算

なし

## 道具

答え方2：`obsidian snippet:enable name=<名前>`。外すときは `obsidian snippet:disable name=<名前>`。

答え方3：`obsidian snippets:enabled` で有効の一覧、`obsidian dev:screenshot path=<画像の絶対パス>` で画面が取れる。窓が隠れているかは、`obsidian eval code="document.visibilityState"` が `hidden` を返すかで分かる。隠れた窓のまま今の画面を取るには、次の順に流す。2つ目の結果の `data` が、PNG を base64 にしたもの。

```bash
obsidian dev:cdp method=Emulation.setFocusEmulationEnabled params='{"enabled":true}'
obsidian dev:cdp method=Page.captureScreenshot params='{"format":"png"}'
obsidian dev:cdp method=Emulation.setFocusEmulationEnabled params='{"enabled":false}'
```
