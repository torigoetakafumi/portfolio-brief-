# Portfolio Brief — セットアップガイド

## フォルダ構成

```
portfolio-site/
├── netlify.toml              ← Netlify設定
├── netlify/
│   └── functions/
│       └── claude.js         ← APIプロキシ（サーバー側）
└── public/
    └── index.html            ← メインサイト
```

## デプロイ手順（Netlify）

### 1. GitHubにアップロード
このフォルダをGitHubリポジトリとして公開してください。

### 2. Netlifyでサイトを作成
1. https://netlify.com にアクセス
2. 「Add new site」→「Import an existing project」
3. GitHubリポジトリを選択
4. Build settings:
   - Build command: （空欄のまま）
   - Publish directory: `public`
5. 「Deploy site」をクリック

### 3. APIキーを設定（重要）
1. Netlifyのダッシュボード → Site settings
2. 「Environment variables」→「Add a variable」
3. Key: `ANTHROPIC_API_KEY`
4. Value: あなたのAnthropic APIキー（https://console.anthropic.com で取得）

### 4. 再デプロイ
環境変数を設定したら「Deploys」→「Trigger deploy」で再デプロイ。

## 使い方
- サイトを開いて「本日のブリーフを生成」ボタンを押すだけ
- 毎日押すと日付タブが増えて過去分も閲覧可能
- データはブラウザのlocalStorageに保存されます

## 注意
- Anthropic APIは有料です（従量課金）
- 1回の生成で約$0.01〜0.03程度かかります
