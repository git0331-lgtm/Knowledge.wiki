```csharp
【Chromeインストール】
https://www.google.com/intl/ja_jp/chrome/

【拡張OSネイティブモジュールインストール】
https://www.orcamo.co.jp/products/extensions.html

【Chrome 拡張機能】
https://chrome.google.com/webstore/detail/orcamo%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E6%8B%A1%E5%BC%B5/glokdofbfejoahcgamdejipijoecnlgf?hl=ja

【Chrome追加設定】
chrome://settings/content/pdfDocuments
ChromeでPDFを開く

chrome://settings/downloads
Windows：C:\Users\ユーザ名\Downloads
ダウンロード前に各ファイルの保存先を確認する：OFF
完了したらダウンロードを表示する：OFF

chrome://settings/content/pdfDocuments
「サイトにアクセスしたときにこの設定の動作を自動的に行います」の設定を「Chrome で PDF を開く」をチェック

chrome://settings/content/automaticDownloads
許可するサイトに追加
192.168.5.45:8000

chrome://settings/content/popups
許可するサイトに追加
http://192.168.5.45:8000

【chrome再起動】
chrome://restart

【ダウンロード設定】
設定 → プライバシーとセキュリティ → サイトの設定 → すべてのサイトに保存されている権限とデータ表示
→ 192.168.5.45:8000 - http → 安全でないコンテンツ → 許可する
→ 192.168.5.45 → 安全でないコンテンツ → 許可する

【ショートカット作成】
http://192.168.5.45:8000/?scale_mode=percent
※作成時、ウィンドウで開くを選択

・拡張OSネイティブモジュール設定
オンプレサーバIP : 192.168.5.45
プリンタ設定 : 何か入れる

【chrome再起動】
chrome://restart

【WebORCAログイン】
ログイン確認

【アイコン】
%SystemRoot%\System32\SHELL32.dll