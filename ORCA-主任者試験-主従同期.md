<pre>
★ホスト名
sudo hostnamectl set-hostname ubuntu2204-standby
cat /etc/hostname


★ローカル名前解決
sudo vi /etc/hosts

127.0.0.1 localhost
127.0.1.1 ubuntu2204-standby

cat /etc/hosts


★MACアドレス
nmcli -f connection.id,connection.interface-name,802-3-ethernet.mac-address,802-3-ethernet.cloned-mac-address connection show "TEST"

---

もし、以下のどちらかにメインVMの古いMACアドレスが入っていた場合

・802-3-ethernet.mac-address
・802-3-ethernet.cloned-mac-address

以下を実行

sudo nmcli connection modify "TEST" 802-3-ethernet.mac-address "" 802-3-ethernet.cloned-mac-address preserve

確認

nmcli -f connection.id,connection.interface-name,802-3-ethernet.mac-address,802-3-ethernet.cloned-mac-address connection show "TEST"

※802-3-ethernet.mac-address
　→ このMACアドレスのNICにだけTESTを適用するという制限

※802-3-ethernet.cloned-mac-address
　→ NIC自身が実際に使用するMACアドレスを変更する設定

※preserve
　→ Hyper-Vが仮想NICに割り当てたMACアドレスをそのまま使用する

-------------------------------------------------------------


★NetworkManager固有ID
sudo rm -f /var/lib/NetworkManager/secret_key


★マシンID
cat /etc/machine-id

sudo rm -f /etc/machine-id
sudo rm -f /var/lib/dbus/machine-id

sudo systemd-machine-id-setup

sudo ln -s /etc/machine-id /var/lib/dbus/machine-id

ls -l /var/lib/dbus/machine-id

cat /etc/machine-id
cat /var/lib/dbus/machine-id


★再起動
sudo reboot

★主サーバ
cd /tmp/ 
sudo -u postgres psql -c "CREATE USER replication WITH PASSWORD 'password' REPLICATION;"

sudo vi postgresql.conf
listen_addresses = '*' ・・・ 接続を許可するIP
max_wal_senders = 2    ・・・ WAL送信プロセス数
wal_keep_segments = 32 ・・・ レプリケーション維持のため、保持するWALセグメント数 (PostgreSQL 12まで)
wal_keep_size = 512    ・・・ レプリケーション維持のため、保持するWAL合計サイズ(単位省略 = MB) (PostgreSQL 14以降)
max_wal_size = 1GB     ・・・ PostgreSQLが使用するWAL全体の最大サイズ
min_wal_size = 80M     ・・・ PostgreSQLが使用するWAL全体の最小サイズ
wal_level = replica    ・・・ レプリケーション用のWAL記録

sudo vi pg_hba.conf
host    replication     all             192.168.5.50/32       md5   ・・・ 192.168.5.50からのレプリケーション接続を許可
host    all             all             all                   trust ・・・ 全ての接続を許可

※ replication
レプリケーション接続に関しての設定

※ md5
パスワード認証要求
パスワードはmd5ハッシュ化される

※ trust
パスワード認証要求なし

※ 適用順序
上から順に評価され、最初に一致するルールが適用
最下部の host all all trust は上部の設定が全て無視される

★従サーバ
sudo vi postgresql.conf
max_wal_senders = 2    ・・・ WAL送信プロセス数
hot_standby = on       ・・・ 読み取り専用

※ max_wal_senders
実際はマスタサーバの設定に依存
マスタサーバ設定を推測するための記述

cd /tmp/
sudo rm -rf /var/lib/postgresql/14/main
sudo -u postgres pg_basebackup -R -h 192.168.5.45 -p 5432 -U replication -D /var/lib/postgresql/14/main/ -W
Password:

pg_basebackupオプション :
-R レプリケーション設定を自動作成
-h マスタサーバのIP指定
-p マスタサーバのポート指定
-U マスタサーバのレプリケーション専用ユーザ指定
-D スタンバイサーバのバックアップ保存先ディレクトリ

-W パスワード入力要求
※ 環境変数 PGPASSWORD を設定していない限り、パスワードなし接続を試みる

【最終適用されたWALトランザクションタイムスタンプ取得】
sudo -u postgres psql -c "SELECT pg_last_xact_replay_timestamp();" 

【同期プロセスID確認】
sudo -u orca psql -Aqntc "SELECT pid from pg_stat_wal_receiver;"

【localhost接続時の表示】
WebORCAオンプレ版 ：「ログインに失敗しました」
MONTSUQI版オンプレ：「従サーバに接続しています」

cd /tmp/
sudo -u postgres /usr/lib/postgresql/14/bin/pg_ctl promote -D /var/lib/postgresql/14/main/

pg_ctlコマンド :
PostgreSQL の管理コマンド

promoteサブコマンド :
スタンバイサーバをマスタサーバに昇格

promoteサブコマンドオプション :
-D ディレクトリ指定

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
</pre>