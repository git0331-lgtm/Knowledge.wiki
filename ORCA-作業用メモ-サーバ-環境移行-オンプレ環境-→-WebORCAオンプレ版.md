```csharp
【バックアップ】
sudo -u orca pg_dump -Fc orca > XXX.dump

【ORCAサービス停止】
sudo systemctl stop jma-receipt
or
sudo systemctl stop jma-receipt-weborca

【リストア】
sudo cp -p XXX.dump /tmp/
/opt/jma/weborca/app/bin/onpre_db_import.sh /tmp/MNW_20240417.dump
(ログ出力先 : /tmp/jma-receipt_db_check.log ・/tmp/onpre_db_import/)

sudo /opt/jma/weborca/app/bin/jma-setup
sudo weborca-install && sudo weborca-install -l
sudo systemctl start jma-receipt-weborca

【スキーマチェック】
cd /tmp && rm -f jma-receipt-dbscmchk.tgz && rm -rf jma-receipt-dbscmchk
wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz && tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
sudo bash jma-receipt-dbscmchk.sh

【同期】
主サーバ
cd /tmp/ && sudo -u postgres psql -c "CREATE USER replication WITH PASSWORD 'password' REPLICATION;" && cd ~

sudo vi /etc/postgresql/14/main/postgresql.conf
listen_addresses = '*'
max_wal_senders = 2
wal_keep_segments = 32 (postgresql ver12までの設定)
wal_keep_size = 512 (postgresql ver14以降で設定)
max_wal_size = 1GB
min_wal_size = 80MB
wal_level = replica

sudo vi /etc/postgresql/14/main/pg_hba.conf
host    replication     all             192.168.5.50/32       md5

sudo systemctl restart postgresql 

従サーバ
sudo vi /etc/postgresql/14/main/postgresql.conf
max_wal_senders = 2
hot_standby = on

sudo systemctl stop postgresql 

cd /tmp/
sudo rm -rf /var/lib/postgresql/14/main
sudo -u postgres pg_basebackup -R -h 192.168.5.45 -p 5432 -U replication -D /var/lib/postgresql/14/main/ -W

sudo systemctl restart postgresql
sudo systemctl restart jma-receipt-weborca

【同期確認】
主サーバ
cd /tmp/ && sudo -u postgres psql -c "SELECT * FROM pg_stat_replication;"

従サーバ
cd /tmp && sudo -u postgres psql -c "SELECT pg_last_xact_replay_timestamp();"
cd /tmp && sudo -u orca psql -Aqntc "SELECT pid from pg_stat_wal_receiver;"

表示
WebORCAオンプレ版 ：「ログインに失敗しました」が表示
MONTSUQI版オンプレ：「従サーバに接続しています」が表示