```csharp
【WebORCA構築手順書URL】- 必要に応じて参照
https://ftp.orca.med.or.jp/pub/data/weborca/weborca-setup-20231012.pdf

【医療機関テナント】
証明書 : client
ID : u0000
パスワード : 

【バックアップ-1】
sudo -u orca pg_dump -Fc orca > MNW_2024XXXX-1.dump

【ORCAプラグイン削除】
組込み済みプラグイン削除

【ミドルウェア更新】
sudo apt-get update
sudo apt-get dist-upgrade

【ORCAプログラム・マスタ更新】
プログラム更新
マスタ更新

【不要テーブル削除】
wget http://ftp.orca.med.or.jp/pub/data/ginbee/fix_db_20170922.tgz
tar xvzf fix_db_20170922.tgz
sudo -u orca psql orca < fix_db_20170922.sql
※不要なテーブル削除時に、該当テーブルが存在しない旨のメッセージが表示されるが、無視して問題なし

【スキーマチェック】
cd /tmp
rm -f jma-receipt-dbscmchk.tgz
rm -rf jma-receipt-dbscmchk
wget http://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz
tar xvzf jma-receipt-dbscmchk.tgz
cd jma-receipt-dbscmchk
sudo bash jma-receipt-dbscmchk.sh

【バックアップ-2】
sudo systemctl stop jma-receipt
sudo -u orca pg_dump -Fc orca > MNW_2024XXXX-2.dump

【リストア】
管理サイトログイン
【バックアップ-2】で作成したデータをリストア

【クライアント設定】
・インストール
ca.crt（信頼されたルート証明書）
p12（個人）

・Chromeインストール
https://www.google.com/chrome/

拡張OS ネイティブモジュールをインストールする
https://www.orcamo.co.jp/products/extensions.html

Chrome 拡張機能をインストールする
https://chrome.google.com/webstore/detail/orcamo%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E6%8B%A1%E5%BC%B5/glokdofbfejoahcgamdejipijoecnlgf?hl=ja

・追加設定
chrome://settings/downloads
Windows：C:\Users\ユーザ名\Downloads
ダウンロード前に各ファイルの保存先を確認する：OFF
完了したらダウンロードを表示する：OFF

chrome://settings/content/pdfDocuments
「サイトにアクセスしたときにこの設定の動作を自動的に行います」の設定を「Chrome で PDF を開く」をチェック

chrome://settings/content/automaticDownloads
chrome://settings/content/popups
許可するサイトに追加
https://[*.]orcamo.jp

・chrome再起動
chrome://restart

・ショートカット作成
https://weborca.cloud.orcamo.jp/?scale_mode=percent