# 開発環境
```bash
# image 作成
$> docker-compose build
# 立ち上げ
$> docker-compose up -d
# bash 実行など
$> docker-compose exec app bash
```

## コンテナ
```bash
$> cd app/
# ionic server 起動 (http://localhost:3001)
$> npm run start
```

# iOS
## Mac 事前準備
* xcode
* `sudo gem install -n /usr/local/bin cocoapods`

## ビルド
```bash
# docker
$> docker-compose up -d
$> docker-compose exec app bash
$> cd app/
$> ionic build
$> ionic cap add ios

# Mac
$> cd app/
$> npx cap sync
```