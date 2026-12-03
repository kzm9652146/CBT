INSIGHT CBT - アイコン更新用ファイル

同梱ファイル
- apple-touch-icon.png : iPhoneホーム画面用（180x180）
- icon-512.png : PWA用（512x512）

GitHubリポジトリのルートに apple-touch-icon.png を置き、icon-512.png は icons フォルダに置いてください。

index.html の <head> 内に追加：
<link rel="apple-touch-icon" href="./apple-touch-icon.png">

manifest.webmanifest の icons 配列に追加（既存のアイコン定義は残してOK）：
{
  "src": "./icons/icon-512.png",
  "sizes": "512x512",
  "type": "image/png",
  "purpose": "any"
}

反映後、GitHub Pagesの更新を待ち、iPhoneホーム画面の古いINSIGHTアイコンを削除してから、Safariで公開URLを開き直して「ホーム画面に追加」してください。
