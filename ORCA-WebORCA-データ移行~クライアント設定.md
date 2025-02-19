```csharp
【バックアップ】
sudo -u orca pg_dump -Fc orca > MNW_2024XXXX.dump

【リストア】
sudo systemctl stop jma-receipt-weborca
(REMORA4サービス停止)

sudo cp -p MNW_20240417.dump /tmp/
/opt/jma/weborca/app/bin/onpre_db_import.sh /tmp/MNW_20240417.dump
(ログ出力先 : /tmp/jma-receipt_db_check.log ・/tmp/onpre_db_import/)

sudo /opt/jma/weborca/app/bin/jma-setup
sudo weborca-install && sudo weborca-install -l
sudo systemctl start jma-receipt-weborca

【スキーマチェック】
cd /tmp && rm -f jma-receipt-dbscmchk.tgz && rm -rf jma-receipt-dbscmchk
wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz && tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
sudo bash jma-receipt-dbscmchk.sh

【今日のみ作業】
9000(WE043消す)
9600(自動プログラム更新 → sudo weborca-install)

【主従同期】
[主サーバ]
cd /tmp/ && sudo -u postgres psql -c "CREATE USER replication WITH PASSWORD 'password' REPLICATION;" && cd ~

sudo vi /etc/postgresql/14/main/postgresql.conf
listen_addresses = '*'
max_wal_senders = 2
max_wal_size = 1GB
min_wal_size = 80MB
wal_level = replica

sudo vi /etc/postgresql/14/main/pg_hba.conf
host    replication     all             192.168.5.50/32       md5

sudo systemctl restart postgresql 

[従サーバ]
sudo vi /etc/postgresql/14/main/postgresql.conf
max_wal_senders = 2
hot_standby = on

sudo systemctl stop postgresql 

cd /tmp/
sudo rm -rf /var/lib/postgresql/14/main
sudo -u postgres pg_basebackup -R -h 192.168.5.45 -p 5432 -U replication -D /var/lib/postgresql/14/main/ -W

sudo systemctl restart postgresql
sudo systemctl restart jma-receipt-weborca

[同期確認]
・主サーバ
cd /tmp/ && sudo -u postgres psql -c "SELECT * FROM pg_stat_replication;"

・従サーバ
cd /tmp && sudo -u postgres psql -c "SELECT pg_last_xact_replay_timestamp();"
cd /tmp && sudo -u orca psql -Aqntc "SELECT pid from pg_stat_wal_receiver;"

・表示
WebORCAオンプレ版 ：「ログインに失敗しました」が表示
MONTSUQI版オンプレ：「従サーバに接続しています」が表示

【クライアント設定】
・Chromeインストール
https://www.google.com/chrome/

・拡張OSネイティブモジュールインストール
https://www.orcamo.co.jp/products/extensions.html

・Chrome 拡張機能
https://chrome.google.com/webstore/detail/orcamo%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E6%8B%A1%E5%BC%B5/glokdofbfejoahcgamdejipijoecnlgf?hl=ja

・Chrome追加設定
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

・chrome再起動
chrome://restart

・ショートカット作成
http://192.168.5.45:8000/?scale_mode=percent
※作成時、ウィンドウで開くを選択

・拡張OSネイティブモジュール設定
オンプレサーバIP : 192.168.5.45
プリンタ設定 : 何か入れる

・WebORCAログイン
ログイン確認

・ダウンロード設定
設定 → プライバシーとセキュリティ → サイトの設定 → すべてのサイトに保存されている権限とデータ表示
→ 192.168.5.45:8000 - http → 安全でないコンテンツ → 許可する
→ 192.168.5.45 → 安全でないコンテンツ → 許可する

【アイコン】
%SystemRoot%\System32\SHELL32.dll