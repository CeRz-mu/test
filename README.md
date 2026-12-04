# かんたん帳簿

円建ての収入・支出を記録する、GitHub の動作確認用ミニアプリです。取引の登録・削除、日付順の履歴、収入・支出・残高の集計ができます。

## 開発環境

- Git はリポジトリの取得に使います。
- ブラウザーはアプリの起動に使います。
- Node.js 24 はローカルでのチェックに使います。バージョンは `node --version` で確認できます。
- Python 3 はローカル HTTP サーバーを使う場合に必要です。

リポジトリをクローンし、ルートに移動します。

```sh
git clone https://github.com/CeRz-mu/test.git
cd test
```

## 起動

リポジトリのルートにある `index.html` をブラウザーで開きます。

ブラウザーがローカルファイルでのデータ保存を制限する場合は、リポジトリのルートで次のコマンドを実行し、ブラウザーで `http://localhost:8000` を開きます。

```sh
python -m http.server 8000
```

Python 3 のコマンド名が `python3` の環境では、`python` を `python3` に置き換えます。サーバーはターミナルで `Ctrl+C` を押すと停止します。

取引データはブラウザーに保存されます。`index.html` を直接開く場合と `http://localhost:8000` で開く場合では保存先が異なります。テストには架空の取引を使ってください。

## ローカルでチェック

Node.js 24 を使い、リポジトリのルートで構文チェックと単体テストを実行します。

```sh
node --check app.js
node --test ledger.test.js
```

## GitHub で確認

push や PR の作成で GitHub Actions の `Ledger checks` が動き、上記と同じチェックが実行されます。

失敗したチェックを試す場合は、テスト用ブランチで `ledger.test.js` の残高の期待値を `-500` から `-501` に変えて push します。Actions のログで失敗内容を確認し、期待値を戻すと再び成功します。
