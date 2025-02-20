```csharp
cd /tmp/
sudo -u postgres /usr/lib/postgresql/14/bin/pg_ctl promote -D /var/lib/postgresql/14/main/

pg_ctlコマンド :
PostgreSQL の管理コマンド

promoteサブコマンド :
スタンバイサーバをマスタサーバに昇格

promoteサブコマンドオプション :
-D ディレクトリ指定



※ 昇格後、スタンドアロン運用に適した設定変更 - 任意

・従サーバ
cd ~ && sudo vi /etc/postgresql/14/main/postgresql.conf

max_wal_senders = 2
hot_standby = on

↓

#max_wal_senders = 2
#hot_standby = on 


・主サーバ
cd ~ && sudo vi /etc/postgresql/14/main/postgresql.conf

listen_addresses = '*'
max_wal_senders = 2
wal_keep_segments = 32 (postgresql ver12までの設定)
wal_keep_size = 512 (postgresql ver14以降で設定)
max_wal_size = 1GB
min_wal_size = 80MB
wal_level = replica

↓

listen_addresses = '*'
#max_wal_senders = 2
#wal_keep_segments = 32  (postgresql ver12までの設定)
#wal_keep_size = 512 (postgresql ver14以降で設定)
max_wal_size = 1GB 
min_wal_size = 80MB 