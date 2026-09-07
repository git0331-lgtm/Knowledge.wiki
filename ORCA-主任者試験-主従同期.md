★スタンバイサーバ<br>

ホスト名
```text
sudo hostnamectl set-hostname ubuntu2204-standby
```
```text
cat /etc/hostname
```

<br>ローカル名前解決
```text
sudo vi /etc/hosts
```

```text
127.0.0.1 localhost
127.0.1.1 ubuntu2204-standby
```

```text
cat /etc/hosts
```

<br>MACアドレス
```text
nmcli -f connection.id,connection.interface-name,802-3-ethernet.mac-address,802-3-ethernet.cloned-mac-address connection show "TEST"
```

もし、以下のどちらかにメインVMの古いMACアドレスが入っていた場合

・802-3-ethernet.mac-address<br>
・802-3-ethernet.cloned-mac-address

<br>以下を実行

```text
sudo nmcli connection modify "TEST" 802-3-ethernet.mac-address "" 802-3-ethernet.cloned-mac-address preserve
```

<br>確認

```text
nmcli -f connection.id,connection.interface-name,802-3-ethernet.mac-address,802-3-ethernet.cloned-mac-address connection show "TEST"
```

※802-3-ethernet.mac-address<br>
　→ このMACアドレスのNICにだけTESTを適用するという制限

※802-3-ethernet.cloned-mac-address<br>
　→ NIC自身が実際に使用するMACアドレスを変更する設定

※preserve<br>
　→ Hyper-Vが仮想NICに割り当てたMACアドレスをそのまま使用する


<br>NetworkManager固有ID
```text
sudo rm -f /var/lib/NetworkManager/secret_key
```

<br>マシンID
```text
cat /etc/machine-id
```

```text
sudo rm -f /etc/machine-id
```
```text
sudo rm -f /var/lib/dbus/machine-id
```

```text
sudo systemd-machine-id-setup
```

```text
sudo ln -s /etc/machine-id /var/lib/dbus/machine-id
```

```text
ls -l /var/lib/dbus/machine-id
```

```text
cat /etc/machine-id
```
```text
cat /var/lib/dbus/machine-id
```

<br>再起動
```text
sudo reboot
```

<br>★マスタサーバ
```text
cd /tmp/ && sudo -u postgres psql -c "CREATE USER replication WITH PASSWORD 'password' REPLICATION;" && cd ~
```
```text
sudo vi /etc/postgresql/14/main/postgresql.conf
```
```text
listen_addresses = '*' ・・・ 接続を許可するIP
max_wal_senders = 2    ・・・ WAL送信プロセス数
wal_keep_segments = 32 ・・・ レプリケーション維持のため、保持するWALセグメント数 (PostgreSQL 12まで)
wal_keep_size = 512    ・・・ レプリケーション維持のため、保持するWAL合計サイズ(単位省略 = MB) (PostgreSQL 14以降)
max_wal_size = 1GB     ・・・ PostgreSQLが使用するWAL全体の最大サイズ
min_wal_size = 80M     ・・・ PostgreSQLが使用するWAL全体の最小サイズ
wal_level = replica    ・・・ レプリケーション用のWAL記録
```

```text
sudo vi /etc/postgresql/14/main/pg_hba.conf
```
```text
host    replication     all             192.168.5.50/32       md5   ・・・ 192.168.5.50からのレプリケーション接続を許可
host    all             all             all                   trust ・・・ 全ての接続を許可
```

```text
replication
レプリケーション接続に関しての設定

md5
パスワード認証要求
パスワードはmd5ハッシュ化される

trust
パスワード認証要求なし

適用順序
上から順に評価され、最初に一致するルールが適用
最下部の host all all trust は上部の設定が全て無視される
```

<br>★スタンバイサーバ
```text
sudo vi /etc/postgresql/14/main/postgresql.conf
```
```text
max_wal_senders = 2    ・・・ WAL送信プロセス数
hot_standby = on       ・・・ 読み取り専用
```
```text
max_wal_senders
実際はマスタサーバの設定に依存
マスタサーバ設定を推測するための記述
```

```text
cd /tmp/ && sudo rm -rf /var/lib/postgresql/14/main
```
```text
sudo -u postgres pg_basebackup -R -h 192.168.5.45 -p 5432 -U replication -D /var/lib/postgresql/14/main/ -W
```
```text
-R レプリケーション設定を自動作成
-h マスタサーバのIP指定
-p マスタサーバのポート指定
-U マスタサーバのレプリケーション専用ユーザ指定
-D スタンバイサーバのバックアップ保存先ディレクトリ
-W パスワード入力要求（環境変数 PGPASSWORD を設定していない限り、パスワードなし接続を試みる）
```

<br>★マスタサーバ・スタンバイサーバ
sudo systemctl restart postgresql.service && sudo systemctl status .service
sudo systemctl restart jma-receipt-weborca.service && sudo systemctl status jma-receipt-weborca.service


<br>★スタンバイサーバ
<br>最終適用されたWALトランザクションタイムスタンプ取得
```text
sudo -u postgres psql -c "SELECT pg_last_xact_replay_timestamp();" 
```

<br>同期プロセスID確認
```text
sudo -u orca psql -Aqntc "SELECT pid from pg_stat_wal_receiver;"
```

<br>同期後、スタンバイサーバ接続時の表示
```text
WebORCAオンプレ版 ：「ログインに失敗しました」
MONTSUQI版オンプレ：「従サーバに接続しています」
```

<br>マスタサーバ昇格
```text
cd /tmp/ && sudo -u postgres /usr/lib/postgresql/14/bin/pg_ctl promote -D /var/lib/postgresql/14/main/
```
```text
pg_ctl
管理コマンド

promote
スタンバイサーバをマスタサーバに昇格
-D ディレクトリ指定
```

<br>シングル運用に適した設定

<br>マスタサーバ
```text
listen_addresses = '*'
max_wal_senders = 2
wal_keep_segments = 32 (postgresql ver12までの設定)
wal_keep_size = 512　 (postgresql ver14以降で設定)
max_wal_size = 1GB
min_wal_size = 80MB
wal_level = replica
```

↓

```text
listen_addresses = '*'
#max_wal_senders = 2
#wal_keep_segments = 32  (PostgreSQL 12まで)
#wal_keep_size = 512 (PostgreSQL 14以降)
max_wal_size = 1GB 
min_wal_size = 80MB 
#wal_level = replica
```

<br>スタンバイサーバ
```text
max_wal_senders = 2
hot_standby = on
```

↓

```text
#max_wal_senders = 2
hot_standby = off
```