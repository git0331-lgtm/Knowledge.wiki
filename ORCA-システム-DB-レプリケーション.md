```csharp
【レプリケーション動作仕様】
マスタサーバでWAL作成 → スタンバイサーバが要求 → マスタサーバがWAL送信

※ WAL(Write-Ahead Log)
データベースの変更を記録したログ
データがディスクに書き込まれる前に変更内容を記録


【マスタサーバ】
<postgresql.conf>
listen_addresses = '*' ・・・ 接続を許可するIP
max_wal_senders = 2    ・・・ WAL送信プロセス数
wal_keep_segments = 32 ・・・ スタンバイサーバとレプリケーションを維持するため、保持するWALセグメント数 (PostgreSQL 12まで)
wal_keep_size = 512    ・・・ スタンバイサーバとレプリケーションを維持するため、保持するWAL合計サイズ(単位省略 = MB) (PostgreSQL 14以降)
max_wal_size = 1GB     ・・・ PostgreSQLが使用するWAL全体の最大サイズ
min_wal_size = 80M     ・・・ PostgreSQLが使用するWAL全体の最小サイズ

※ WALセグメント
WALのファイル単位
一定サイズで分割される

<pg_hba.conf>
host    replication     all             IP指定       md5

※ replication
レプリケーション接続に関しての設定

※ md5
パスワード認証要求
パスワードはmd5ハッシュ化される


host    all     all             all                     trust 

※trust
パスワード認証要求なし


【スタンバイサーバ】
<postgresql.conf>
max_wal_senders = 2    ・・・ WAL送信プロセス数
hot_standby = on       ・・・ 読み取り専用

※ max_wal_senders
実際はマスタサーバの設定に依存
マスタサーバ側設定を推測するための設定