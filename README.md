# PedantryFall（衒学の滝）

衒学の滝です。Google Apps Script から取得した単語とリンクを、画面上に降らせて表示する静的 Web ページです。

## 公開 URL・デモ

| URL | 確認結果 |
| --- | --- |
| https://atohsaaa.github.io/pedantryfall/ | HTTP 200（GitHub Pages、`main` ブランチ `/`、2026-12-10 時点） |

GitHub リポジトリの説明文どおりの用途で公開されています。カスタムドメインは Pages API 上 `cname: null` のため未設定です。

## 関連プロジェクト

同じ作者による、同型の「語彙が降ってくる」ページ [WordFall](https://github.com/ATOHSaaa/WordFall) があります。

- WordFall の説明: 物書きのための語彙辞典に収録されている語彙が降ってきます。
- 公開 URL（確認済み）: https://atohsaaa.github.io/WordFall/（HTTP 200）
- 本リポジトリ（pedantryfall）との違い: いずれも `index.html` 1 枚の静的ページですが、参照する `gasUrl`（単語データの取得先）が異なります。fork 関係ではありません。

## 主な機能

- 起動時に Google Apps Script の Web アプリから単語一覧（`word` と `url` を持つ JSON 配列）を取得する
- 200 ミリ秒（0.2 秒）ごとに、一覧からランダムに選んだ単語を画面上部から落下させる
- 各単語はリンクとなり、クリックで別タブで `url` を開く
- 横位置は画面幅の 0〜90% でランダム、落下時間は 20〜40 秒でランダム（CSS アニメーション）
- ホバー時に文字色と太さが変わる
- データ取得に失敗した場合は、画面上にエラー用のメッセージを表示する

## 使い方

1. [公開 URL](https://atohsaaa.github.io/pedantryfall/) を開くか、ローカルで `index.html` を表示する。
2. 降ってくる単語をクリックすると、対応する URL が新しいタブで開く。
3. 別の単語リストを使う場合は、`index.html` 内の `gasUrl` を書き換える。

## ローカルでの動かし方

ビルドツールや `package.json` は含まれていません。

### ブラウザで直接開く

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

## デプロイ

GitHub Pages により `main` ブランチのルートが公開されています（legacy ビルド、リポジトリ内にワークフローはありません）。`main` にマージすると上記公開 URL に反映されます。

## 使っている技術

- HTML / CSS / JavaScript（フレームワークなし）
- [Google Apps Script](https://developers.google.com/apps-script)（単語データの配信。`index.html` の `gasUrl` で Web アプリ URL を指定）
- [GitHub Pages](https://pages.github.com/)

## 作者

伊藤祥太（あとーす）

- https://atohs.me
- X: [@atohsaaa](https://x.com/atohsaaa)