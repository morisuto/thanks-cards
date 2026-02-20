# Thanks Cards ─ 神奈川・南関東ブロック

衆議院選挙の活動振り返り（KPT）から抽出した **24件のTHANKS** をカード形式で表示するサイトです。

## ページ構成

| ページ | 説明 |
|--------|------|
| `index.html` | トップページ（ナビゲーション） |
| `cards.html` | 個別カード一覧（24枚） |
| `wall.html` | ウォールボード（付箋風） |

## GitHub Pages での公開手順

```bash
# 1. リポジトリ作成（GitHub上で新規作成 or CLI）
gh repo create thanks-cards --public

# 2. ファイルをpush
cd thanks-site
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/thanks-cards.git
git push -u origin main

# 3. GitHub Pages を有効化
#    Settings > Pages > Source: "Deploy from a branch" > Branch: main / root > Save
#    数分後に https://<your-username>.github.io/thanks-cards/ でアクセス可能
```

## データソース

- 街頭活動 KPT（神奈川）: 19件
- コミュニケーション KPT（神奈川）: 2件
- SNS活動・切り抜き KPT（神奈川）: 3件
