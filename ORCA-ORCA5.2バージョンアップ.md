```csharp
＊＊＊＊＊ バックアップ・同期解除 ＊＊＊＊＊

「主サーバ」
・バックアップ
sudo -u orca pg_dump -Fc orca > XXXX.dump
または
pg_dump -O orca > XXXX.back

HVバックアップ

・患者数確認
ORCAにログインし、当日来院数を確認

・allsync(不整合が発生している場合に実行)
bash /usr/lib/jma-receipt/bin/jma-dbsync.sh -v -allsync

・同期解除
sudo dpkg-reconfigure jma-receipt


＊＊＊＊＊ ORCA5.2バージョンアップ ＊＊＊＊＊

「主サーバ・従サーバ」
・プログラム更新、マスタ更新、プラグイン更新
ORCAにログインし、プログラム更新、マスタ更新、プラグイン更新を実行

・スキーマチェック
cd /tmp && rm -f jma-receipt-dbscmchk.tgz && rm -rf jma-receipt-dbscmchk
wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz
tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
sudo bash jma-receipt-dbscmchk.sh

・apt-lineダウンロード
cd /etc/apt/sources.list.d && sudo rm ./jma-receipt-bionic51.list* && ls -alt
sudo wget https://ftp.orca.med.or.jp/pub/ubuntu/jma-receipt-bionic52.list && cd

・apt-lineコピー
apt-line.zip をコピー
sudo chmod 777 /home/orca/apt-line.zip && mkdir apt-line && unzip -qq apt-line.zip -d ./apt-line

sudo chown root.root -R ./apt-line/ && sudo chmod 664 ./apt-line/sources.list && sudo cp ./apt-line/sources.list /etc/apt/
find ./apt-line -type f -not -name 'sources.list' -exec sudo chmod 644 {} \;
find ./apt-line -type f -not -name 'sources.list' -exec sudo cp {} /etc/apt/sources.list.d \;

・アップデート
sudo apt update
sudo apt dist-upgrade -dy
sudo apt dist-upgrade
Y
Y

・エンコーディング設定(DBがUTF-8の場合に実行)
sudo vi /etc/jma-receipt/db.conf
DBENCODING="UTF-8"

・DBセットアップ
sudo jma-setup

・サービス再起動
sudo systemctl restart jma-receipt.service

・ORCAログイン
ORCAに正常にログイン出来るか確認

※ログインできない場合 or 医療機関情報が取得できませんと表示される場合は以下を実行
sudo /etc/init.d/postgresql restart
sudo systemctl stop jma-receipt
sudo systemctl start jma-receipt

上記のコマンドで改善されない場合は以下を実行
sudo reboot

・プログラム更新
ORCAにログインし、プログラム更新
grep ERROR /var/log/jma-receipt/orca-db-install-5.2.0.log
→ エラーがないことを確認

・スキーマチェック
cd /tmp && rm -f jma-receipt-dbscmchk.tgz && rm -rf jma-receipt-dbscmchk
wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz
tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
sudo bash jma-receipt-dbscmchk.sh

・マスタ更新
ORCAにログインし、マスタ更新
(/var/lib/jma-receipt/master/XXXXXXXX(医療機関番号)/orca-mstlog/ 配下の.errファイル または .prfファイルの内容を確認)

・プラグイン更新
ORCAにログインし、プラグイン更新を実行


＊＊＊＊＊ レプリケーション設定・主従同期 ＊＊＊＊＊

「主サーバ」
・レプリケーションユーザ作成
cd ~ && sudo -u postgres psql -c "CREATE USER replication WITH PASSWORD 'password' REPLICATION;"

・postgresql.confの編集
sudo vi /etc/postgresql/12/main/postgresql.conf

listen_addresses = '*'

max_wal_senders = 2
wal_keep_segments = 32 → postgre14には存在しない・スキップ

max_wal_size = 1GB
min_wal_size = 80MB
wal_level = replica

・pg_hba.confの編集(最下部に追記)
sudo vi /etc/postgresql/12/main/pg_hba.conf

host    replication     all             192.168.5.50/32       md5

・PostgreSQLの再起動
sudo systemctl restart postgresql

「従サーバ」
・postgresql.confの編集
cd ~ && sudo vi /etc/postgresql/12/main/postgresql.conf

max_wal_senders = 2
hot_standby = on

・PostgreSQLの停止
sudo systemctl stop postgresql

・コマンドによる同期
sudo rm -rf /var/lib/postgresql/12/main
sudo -u postgres pg_basebackup -R -h 192.168.5.45 -p 5432 -U replication -D /var/lib/postgresql/12/main/ -W
Password: password

「主サーバ・従サーバ」
・各種プロセスの再起動
sudo systemctl restart postgresql && sudo systemctl restart jma-receipt

・同期確認
主サーバでマスタ更新後、従サーバで以下を実行し、マスタ更新を行った日時が表示されれば同期されている
sudo -u postgres psql -c "SELECT pg_last_xact_replay_timestamp();" 


＊＊＊＊＊ 自動プログラム更新の有効化 ＊＊＊＊＊

---

＊＊＊＊＊ Claim(必要な場合に実行) ＊＊＊＊＊

「主サーバ(ゲスト側)」
・Claimの起動
sudo systemctl enable claim.service
sudo systemctl start claim.service 
※待ちポート番号(初期ポート番号:8210)を変更する場合は、/etc/jma-receipt/jma-receipt.env を編集
CLAIM_PORT=XXXX


＊＊＊＊＊ DBデーター数確認 ＊＊＊＊＊

psql orca

\o ~/orca.txt
SELECT pg_class.relname , (pg_class.reltuples / 1) FROM pg_stat_user_tables INNER JOIN pg_class ON pg_stat_user_tables.relname = pg_class.relname order by cast(pg_class.reltuples as numeric) desc;
\q

awk -F '[^0-9]+' '{for(i=1;i<=NF;i++){if($i!="")print $i}}' orca.txt | awk '{s += $1} END {print s}'