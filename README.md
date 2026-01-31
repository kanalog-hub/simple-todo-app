# TODOアプリ

シンプルで使いやすいWebベースのTODOリストアプリケーションです。

## 機能

- ✅ TODO項目の追加・削除
- ✅ 完了/未完了のチェック
- ✅ フィルタリング（全て・未完了・完了済み）
- ✅ ローカルストレージでのデータ永続化
- ✅ レスポンシブデザイン
- ✅ アニメーション効果

## 使い方

1. `index.html` をブラウザで開く
2. 入力欄に新しいタスクを入力
3. 「追加」ボタンをクリックまたはEnterキーで追加
4. チェックボックスで完了/未完了を切り替え
5. 「削除」ボタンで個別のタスクを削除
6. フィルターボタンでタスクを絞り込み
7. 「完了済みを削除」ボタンで完了したタスクをまとめて削除

## ファイル構成

```
todo/
├── index.html    # メインのHTMLファイル
├── style.css     # スタイルシート
├── script.js     # JavaScriptロジック
└── README.md     # このファイル
```

## 技術スタック

- HTML5
- CSS3（グラデーション、アニメーション）
- バニラJavaScript（ES6+）
- LocalStorage API

## ブラウザ対応

モダンブラウザすべてに対応しています：
- Chrome
- Firefox
- Safari
- Edge

## ローカルで開く方法

ブラウザで `index.html` を直接開くか、ローカルサーバーを使用します。

### 簡易サーバーの例

```bash
# Pythonの場合
python -m http.server 8000

# Node.jsのhttp-serverの場合
npx http-server
```

その後、ブラウザで `http://localhost:8000` にアクセスします。
