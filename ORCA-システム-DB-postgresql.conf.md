【レプリケーション動作仕様】
マスタサーバでWAL作成 → スタンバイサーバが要求 → マスタサーバがWAL送信

【レプリケーション関連の設定項目】
listen_addresses = '*' ・・・ 接続を許可するIP
max_wal_senders = 2    ・・・ WAL送信プロセス数
wal_keep_segments = 32 ・・・ スタンバイサーバとレプリケーションを維持するため、保持するWALセグメント数 (PostgreSQL 12まで)
wal_keep_size = 512    ・・・ スタンバイサーバとレプリケーションを維持するため、保持するWAL合計サイズ(単位省略 = MB) (PostgreSQL 14以降)
max_wal_size = 1GB     ・・・ PostgreSQLが使用するWAL全体の最大サイズ
min_wal_size = 80M     ・・・ PostgreSQLが使用するWAL全体の最小サイズ

※ WAL(Write-Ahead Log)
データベースの変更を記録したログ
データがディスクに書き込まれる前に変更内容を記録

※ WALセグメント
WALのファイル単位
一定サイズで分割される