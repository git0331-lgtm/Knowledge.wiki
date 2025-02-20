```csharp
＊＊＊主サーバ＊＊＊
・患者数確認
当日 : 
当月 : 

・バックアップ-1
pg_dump -O orca > XXX-1.back

＊＊＊従サーバ＊＊＊
・同期解除
cd /tmp/ && sudo -u postgres /usr/lib/postgresql/10/bin/pg_ctl promote -D /var/lib/postgresql/10/main/ && cd

・postgresql再起動
sudo /etc/init.d/postgresql restart
sudo systemctl restart postgresql.service
sudo service postgresql restart

・ORCA再起動
sudo systemctl restart jma-receipt.service
sudo service jma-receipt restart
sudo /etc/init.d/jma-receipt restart

＊＊＊主サーバ＊＊＊
・postgresql.confの編集
cd ~ && sudo vi /etc/postgresql/10/main/postgresql.conf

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
#max_wal_size = 1GB
#min_wal_size = 80MB
#wal_level = replica

・postgresql再起動
sudo /etc/init.d/postgresql restart
sudo systemctl restart postgresql.service
sudo service postgresql restart

・ORCA再起動
sudo systemctl restart jma-receipt.service
sudo service jma-receipt restart
sudo /etc/init.d/jma-receipt restart

・更新作業
プログラム更新
マスタ更新
プラグイン更新

・変換作業
sudo vi /etc/jma-receipt/db.conf
DBENCODING="UTF-8"

・ORCA停止
sudo systemctl stop jma-receipt.service
sudo service jma-receipt stop
sudo /etc/init.d/jma-receipt stop

・不正文字チェック
sudo -u orca psql orca -c "delete from monbatch_clog ;"
wget https://ftp.orca.med.or.jp/pub/receipt/ubuntu/misc/jma-dbconvert-20200417.tar.gz && tar zxvf jma-dbconvert-20200417.tar.gz && cd && cd jma-dbconvert-20200417/ && sudo -u orca ./jma-dbconvert.sh -t && cd

*****不正文字ありの場合***********************************************************
/tmp/jma-receipt_db_check.log を確認。
不正な文字の「前」に「〓」という文字挿入。

コマンド例 : 
DELETE FROM tbl_onshi_kaku WHERE tbl_uuid = 'd0c731f2-da39-4afc-a3a5-ef4e1f8581b2';
ALTER DATABASE orca_temp RENAME TO orca;
*******************************************************************************

・postgresql.confの編集
sudo vi /etc/postgresql/10/main/postgresql.conf
#autovacuum = on            # Enable autovacuum subprocess?  'on'
↓
autovacuum = off            # Enable autovacuum subprocess?  'on' 

・postgresql再起動
sudo /etc/init.d/postgresql restart
sudo systemctl restart postgresql.service
sudo service postgresql restart

・ORCAサービス状況確認
sudo systemctl status jma-receipt.service

・ORCADBにアクセスが無いことを確認
psql -d postgres -x -c "SELECT * FROM pg_stat_activity WHERE datname = 'orca';"

・文字コード変換
cd && cd jma-dbconvert-20200417/ && sudo -u orca ./jma-dbconvert.sh && cd
sudo jma-setup

・postgresql.confの編集
sudo vi /etc/postgresql/10/main/postgresql.conf
autovacuum = off            # Enable autovacuum subprocess?  'on'
↓
#autovacuum = on          # Enable autovacuum subprocess?  'on' 

・postgresql再起動
sudo /etc/init.d/postgresql restart
sudo systemctl restart postgresql.service
sudo service postgresql restart

・ORCA再起動
sudo systemctl restart jma-receipt.service
sudo service jma-receipt restart
sudo /etc/init.d/jma-receipt restart

・更新作業
プログラム更新
マスタ更新
プラグイン更新

・スキーマチェック
cd /tmp && rm -f jma-receipt-dbscmchk.tgz && rm -rf jma-receipt-dbscmchk && wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz && tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk && sudo bash jma-receipt-dbscmchk.sh && cd

・患者数確認
当日 : 
当月 : 

・バックアップ
pg_dump -O orca > XXX-2.back
sudo -u orca pg_dump -Fc orca > XXX.dump