```csharp
【WebORCA】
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

[障害発生時]
・主サーバ
HVのNICを解除 or シャットダウン

・従サーバ
cd /tmp/
sudo -u postgres /usr/lib/postgresql/14/bin/pg_ctl promote -D /var/lib/postgresql/14/main/

主サーバのIPアドレスに変更
プログラム更新・マスタ更新・プラグイン更新

[復旧後]
・ORCA推奨
マスタ昇格したスタンバイサーバ → 新マスタサーバ
復旧した旧マスタサーバ → スタンバイ

・MNW
従サーバ(HV)をコピー or 従サーバのORCAダンプを主サーバにリストア


【商用版ORCA】
[主サーバ]
cd ~ && sudo -u postgres psql -c "CREATE USER replication WITH PASSWORD 'password' REPLICATION;"

sudo vi /etc/postgresql/12/main/postgresql.conf
listen_addresses = '*'
max_wal_senders = 2
wal_keep_segments = 32
max_wal_size = 1GB
min_wal_size = 80MB
wal_level = replica

sudo vi /etc/postgresql/12/main/pg_hba.conf
host    replication     all             192.168.5.50/32       md5

sudo systemctl restart postgresql

[従サーバ]
cd ~ && sudo vi /etc/postgresql/12/main/postgresql.conf
max_wal_senders = 2
hot_standby = on

sudo systemctl stop postgresql

sudo rm -rf /var/lib/postgresql/12/main
sudo -u postgres pg_basebackup -R -h 192.168.5.45 -p 5432 -U replication -D /var/lib/postgresql/12/main/ -W
Password: password

sudo systemctl restart postgresql
sudo systemctl restart jma-receipt

[同期確認]
・主サーバ
cd /tmp/ && sudo -u postgres psql -c "SELECT * FROM pg_stat_replication;"

・従サーバ
cd /tmp && sudo -u postgres psql -c "SELECT pg_last_xact_replay_timestamp();"
cd /tmp && sudo -u orca psql -Aqntc "SELECT pid from pg_stat_wal_receiver;"

・表示
MONTSUQI版オンプレ：「従サーバに接続しています」が表示

[障害発生時]
・主サーバ
HVのNICを解除 or シャットダウン

・従サーバ
cd /tmp/
sudo -u postgres /usr/lib/postgresql/14/bin/pg_ctl promote -D /var/lib/postgresql/14/main/

主サーバのIPアドレスに変更
プログラム更新・マスタ更新・プラグイン更新

[復旧後]
・ORCA推奨
マスタ昇格したスタンバイサーバ → 新マスタサーバ
復旧した旧マスタサーバ → スタンバイ

・MNW
従サーバ(HV)をコピー or 従サーバのORCAダンプを主サーバにリストア