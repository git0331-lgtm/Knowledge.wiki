マスタサーバ
```text
cat /etc/machine-id
```
```text
nmcli -f GENERAL.DEVICE,GENERAL.HWADDR device show eth0
```
```text
Get-VMNetworkAdapter -VMName * | Format-Table VMName,Name,MacAddress,DynamicMacAddressEnabled,SwitchName -AutoSize
```

<br>スタンバイサーバ
```text
sudo hostnamectl set-hostname ubuntu2204-standby
```
```text
cat /etc/hostname
```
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
```text
sudo nmcli connection modify "TEST" ipv4.method manual ipv4.addresses "192.168.151.50/23" ipv4.gateway "192.168.150.1" ipv4.dns "192.168.150.1"
```
```text
nmcli -f connection.id,connection.interface-name,802-3-ethernet.mac-address,802-3-ethernet.cloned-mac-address connection show "TEST"
```
```text
sudo nmcli connection modify "TEST" 802-3-ethernet.mac-address "" 802-3-ethernet.cloned-mac-address preserve
nmcli -f connection.id,connection.interface-name,802-3-ethernet.mac-address,802-3-ethernet.cloned-mac-address connection show "TEST"
```
```text
sudo rm -f /var/lib/NetworkManager/secret_key
```
```text
cat /etc/machine-id
```
```text
sudo rm -f /etc/machine-id
```
```text
sudo cp -p /etc/machine-id /root/machine-id.before-clone
```
```text
sudo sh -c 'rm -f /var/lib/dbus/machine-id && truncate -s 0 /etc/machine-id && ln -s /etc/machine-id /var/lib/dbus/machine-id && reboot'
```
```text
cat /etc/machine-id
```
```text
cat /var/lib/dbus/machine-id
```
```text
readlink -f /var/lib/dbus/machine-id
```
```text
sudo reboot
```

<br>マスタサーバ
```text
cd /tmp/ && sudo -u postgres psql -c "CREATE USER replication WITH PASSWORD 'password' REPLICATION;" && cd ~
```
```text
sudo vi /etc/postgresql/14/main/postgresql.conf
```
```text
#listen_addresses = 'localhost'         # what IP address(es) to listen on;
listen_addresses = '*'                  # what IP address(es) to listen on;

#max_wal_senders = 10           # max number of walsender processes
max_wal_senders = 2             # max number of walsender processes

#wal_keep_size = 0              # in megabytes; 0 disables
wal_keep_size = 512             # in megabytes; 0 disables

max_wal_size = 1GB
min_wal_size = 80MB

#wal_level = replica                    # minimal, replica, or logical
wal_level = replica                     # minimal, replica, or logical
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
```test
host    replication     all             192.168.151.50/32       md5
```
```text
host    replication     all             192.168.151.50/32       md5   ・・・ 192.168.151.50からのレプリケーション接続を許可
host    all             all             all                     trust ・・・ 全ての接続を許可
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
```text
sudo systemctl restart postgresql.service && sudo systemctl status postgresql.service
```

<br>スタンバイサーバ
```text
sudo vi /etc/postgresql/14/main/postgresql.conf
```
```text
#max_wal_senders = 10           # max number of walsender processes
max_wal_senders = 2             # max number of walsender processes

#hot_standby = on                       # "off" disallows queries during recovery
hot_standby = on                        # "off" disallows queries during recovery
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
sudo systemctl stop postgresql 
```
```text
cd /tmp/ && sudo rm -rf /var/lib/postgresql/14/main
```
```text
sudo -u postgres pg_basebackup -R -h 192.168.151.45 -p 5432 -U replication -D /var/lib/postgresql/14/main/ -W
```
```text
-R レプリケーション設定を自動作成
-h マスタサーバのIP指定
-p マスタサーバのポート指定
-U マスタサーバのレプリケーション専用ユーザ指定
-D スタンバイサーバのバックアップ保存先ディレクトリ
-W パスワード入力要求（環境変数 PGPASSWORD を設定していない限り、パスワードなし接続を試みる）
```

<br>マスタサーバ・スタンバイサーバ
```text
sudo systemctl restart postgresql.service && sudo systemctl status postgresql.service
```
```text
sudo systemctl restart jma-receipt-weborca && sudo systemctl status jma-receipt-weborca
```
```text
sudo reboot
```

<br>マスタサーバ<br>
```text
sudo -u postgres psql -c "SELECT pg_last_xact_replay_timestamp();" 
```

<br>スタンバイサーバ<br>
```text
sudo -u postgres psql -c "SELECT pg_last_xact_replay_timestamp();" 
```
```text
sudo -u orca psql -Aqntc "SELECT pid from pg_stat_wal_receiver;"
```
```text
WebORCAオンプレ版 ：「ログインに失敗しました」
MONTSUQI版オンプレ：「従サーバに接続しています」
```

<br>スタンバイサーバ（マスタサーバへ昇格）
```text
cd /tmp/ && sudo -u postgres /usr/lib/postgresql/14/bin/pg_ctl promote -D /var/lib/postgresql/14/main/
```