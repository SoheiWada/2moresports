# バスケットボール×トランポリン | 2more_sports

バスケットボールのジャンプ力・体幹を同時強化するトランポリントレーニングの静的ホームページです。

## 🚀 デモサイト

GitHub Pagesで公開: `https://<your-username>.github.io/triple-tyson/`

## 📋 目次

- [セットアップ](#セットアップ)
- [GitHub Pagesへのデプロイ](#github-pagesへのデプロイ)
- [動画の追加方法](#動画の追加方法)
- [カスタマイズ](#カスタマイズ)

## セットアップ

### 1. リポジトリのクローン

```bash
git clone <your-repo-url>
cd triple-tyson
```

### 2. ローカルでの確認

シンプルなHTTPサーバーを起動して確認できます：

```bash
# Python 3の場合
python3 -m http.server 8000

# その後、ブラウザで http://localhost:8000 にアクセス
```

## GitHub Pagesへのデプロイ

### 初回デプロイ

1. **GitHubリポジトリにプッシュ**

```bash
git add .
git commit -m "Initial commit: Basketball trampoline training website"
git push origin main
```

2. **GitHub Pagesを有効化**

- GitHubリポジトリページにアクセス
- `Settings` → `Pages` を開く
- **Source** を `main` ブランチに設定
- `Save` をクリック

3. **公開URLの確認**

数分後、以下のURLでサイトが公開されます：
```
https://<your-username>.github.io/triple-tyson/
```

### 更新方法

ファイルを編集後、以下のコマンドで更新：

```bash
git add .
git commit -m "Update: <変更内容>"
git push origin main
```

数分後に自動的にサイトが更新されます。

## 動画の追加方法

### 1月11日撮影後の動画追加手順

#### ステップ1: 動画ファイルの準備

1. 撮影した動画をMP4形式に変換
2. ファイルサイズを最適化（推奨: 50MB以下）
3. 動画を `training.mp4` としてリネーム

**動画変換の例（FFmpegを使用）:**

```bash
# 1080pに圧縮
ffmpeg -i 元の動画.mov -vcodec h264 -acodec aac -s 1920x1080 -b:v 3M training.mp4
```

#### ステップ2: 動画ファイルの配置

```bash
# videosフォルダに動画をコピー
cp training.mp4 videos/
```

#### ステップ3: index.htmlの編集

`index.html` の動画セクション（約260行目）を以下のように編集：

```html
<!-- この部分のコメントを解除 -->
<video controls poster="videos/placeholder.jpg">
    <source src="videos/training.mp4" type="video/mp4">
    お使いのブラウザは動画タグをサポートしていません。
</video>

<!-- プレースホルダーをコメントアウトまたは削除 -->
<!-- <div class="video-placeholder">
    ...
</div> -->
```

#### ステップ4: GitHubにプッシュ

```bash
git add videos/training.mp4 index.html
git commit -m "Add training video filmed on 2026-01-11"
git push origin main
```

### 動画が大きい場合の代替案

動画ファイルが大きすぎる（100MB以上）場合は、YouTube埋め込みを推奨：

1. YouTubeに動画をアップロード
2. `index.html`の動画セクションを以下に置き換え：

```html
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden;">
    <iframe 
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;" 
        src="https://www.youtube.com/embed/<動画ID>" 
        frameborder="0" 
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
        allowfullscreen>
    </iframe>
</div>
```

## カスタマイズ

### 連絡先の変更

`index.html` の以下の箇所を編集：

- Instagram URL（約682行目）
- その他のSNSリンク

### 料金の変更

`index.html` の料金セクション（約600行目）を編集

### カラーテーマの変更

CSSの以下の変数を変更：

- プライマリーカラー: `#1e3c72`, `#2a5298` (青)
- アクセントカラー: `#ff6b35`, `#f7931e` (オレンジ)

## カスタムドメインの設定（オプション）

独自ドメインを使用する場合：

1. リポジトリのルートに `CNAME` ファイルを作成
2. ファイル内にドメインを記載（例: `www.2more-sports.com`）
3. DNSレコードを設定（Aレコードで GitHubのIPを指定）

詳細: [GitHub Pages カスタムドメインガイド](https://docs.github.com/ja/pages/configuring-a-custom-domain-for-your-github-pages-site)

## ファイル構成

```
triple-tyson/
├── index.html                           # メインページ
├── videos/                              # 動画ファイル
│   ├── placeholder.jpg                  # プレースホルダー画像
│   └── training.mp4                     # トレーニング動画（1/11撮影後）
├── basketball_trampoline_flyer.html     # 元のチラシ（参考用）
└── README.md                            # このファイル
```

## トラブルシューティング

### サイトが表示されない

- GitHub Pagesの設定を確認（Settings → Pages）
- ブランチが `main` になっているか確認
- 10分程度待ってから再度アクセス

### 動画が再生されない

- ファイル形式がMP4（H.264）か確認
- ファイルパスが正しいか確認
- ブラウザのコンソールでエラーを確認

### レスポンシブデザインが崩れる

- ブラウザのキャッシュをクリア
- デベロッパーツールで確認

## 📞 お問い合わせ

Instagram: [@2more_sports](https://instagram.com/2more_sports)

---

© 2026 2more_sports - enjoy sports
