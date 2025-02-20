```csharp
listen_addresses = '*' ・・・ 接続を許可するIP
max_wal_senders = 2    ・・・ WAL送信プロセス数
wal_keep_segments = 32 ・・・ レプリケーション維持のため、保持するWALセグメント数              (PostgreSQL 12まで)
wal_keep_size = 512    ・・・ レプリケーション維持のため、保持するWAL合計サイズ(単位省略 = MB) (PostgreSQL 14以降)
max_wal_size = 1GB     ・・・ PostgreSQLが使用するWAL全体の最大サイズ
min_wal_size = 80M     ・・・ PostgreSQLが使用するWAL全体の最小サイズ
wal_level = replica    ・・・ レプリケーション用のWAL記録

※ WALセグメント
WALのファイル単位
一定サイズで分割される