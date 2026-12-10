# PedantryFall（衒学の滝）

Google Apps Script から取得した単語とリンクを、画面上に降らせて表示する静的 Web ページです。

## 主な機能

- 起動時に外部 API から単語一覧（`word` と `url` を持つ JSON）を取得する
- 一覧からランダムに選んだ単語を、一定間隔で画面上部から落下させる
- 各単語はリンクとなり、クリックで別タブで `url` を開く
- 横位置と落下時間をランダムにし、CSS アニメーションで落ちる表現を行う
- ホバー時に文字色と太さが変わる
- データ取得に失敗した場合は、画面上にエラー用のメッセージを表示する

## 使い方

1. ページをブラウザで開く（`index.html`）。
2. 表示された単語をクリックすると、対応する URL が新しいタブで開く。
3. 単語データの取得先は `index.html` 内の `gasUrl` で指定されている。別のデータソースを使う場合は、この定数を書き換える。

## ローカルでの動かし方

ビルドツールや `package.json` は含まれていません。

### ブラウザで直接開く

リポジトリを取得したうえで、`index.html` をブラウザで開いてください。

```bash
git clone https://github.com/ATOHSaaa/pedantryfall.git
cd pedantryfall
```

その後、ファイルマネージャから `index.html` を開くか、ブラウザにドラッグ＆ドロップします。

### 簡易 HTTP サーバー（推奨）

`fetch` による外部 API 呼び出しを行うため、ローカルでは簡易サーバー経由での表示を推奨します。

Python 3 が入っている環境の例:

```bash
cd pedantryfall
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000/` を開きます。

## 使っている技術

- HTML / CSS / JavaScript（フレームワークなし）
- [Google Apps Script](https://developers.google.com/apps-script)（単語データの配信。リポジトリ外の Web アプリ URL を `index.html` の `gasUrl` で参照）

## 作者

伊藤祥太（あとーす）

- https://atohs.me
- X: [@atohsaaa](https://x.com/atohsaaa)