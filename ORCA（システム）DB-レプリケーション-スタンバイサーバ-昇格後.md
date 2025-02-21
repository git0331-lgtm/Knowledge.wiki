```csharp
【シングル運用に適した設定】- 任意

【マスタサーバ】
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
#wal_level = replica


【スタンバイサーバ】
max_wal_senders = 2
hot_standby = on

↓

#max_wal_senders = 2
#hot_standby = on 