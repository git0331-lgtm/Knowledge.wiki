ORCA停止
```text
sudo systemctl stop jma-receipt.service
```
ORCA起動
```text
sudo systemctl start jma-receipt.service
```
ORCA再起動
```text
sudo systemctl restart jma-receipt.service
```
ORCA状態
```text
sudo systemctl status jma-receipt.service
```

<br>claim起動・停止
```text
sudo dpkg-reconfigure jma-receipt
```

<br>jma-receipt-pusher停止
```text
sudo systemctl stop jma-receipt-pusher
```
jma-receipt-pusher起動
```text
sudo systemctl start jma-receipt-pusher
```
jma-receipt-pusher再起動
```text
sudo systemctl restart jma-receipt-pusher
```
jma-receipt-pusher状態
```text
sudo systemctl status jma-receipt-weborca
```
```text
ps aux | grep pusher
```

<br>バックアップ
```text
pg_dump -O orca > XXX.back
```
```text
sudo -u orca pg_dump -Fc orca > XXX.dump
```
圧縮
```text
tar -zcf XXX.tgz XXX.back
```
DB削除
```text
dropdb orca
```
DB作成
```text
sudo jma-setup -n
```
解凍
```text
tar -zvxf XXX.tgz
```
リストア
```text
psql -e orca < XXX.back
```
```text
sudo -u orca pg_restore -x -O -d orca XXX.dump
```
```text
pg_restore: [archiver (db)] Error while PROCESSING TOC:
pg_restore: [archiver (db)] Error from TOC entry 4935; 0 0 COMMENT EXTENSION plpgsql
pg_restore: [archiver (db)] could not execute query: ERROR:  must be owner of extension plpgsql
    Command was: COMMENT ON EXTENSION plpgsql IS 'PL/pgSQL procedural language';

WARNING: errors ignored on restore: 1
```
DBセットアップ
```text
sudo jma-setup
```
スキーマチェック
```text
cd /tmp && rm -f jma-receipt-dbscmchk.tgz && rm -rf jma-receipt-dbscmchk
```
```text
wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz
```
```text
tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
```
```text
sudo bash jma-receipt-dbscmchk.sh
```

<br>主従同期
```text
/etc/jma-receipt/dbgroup.inc
```
起動・停止
```text
sudo dpkg-reconfigure jma-receipt
```
全データ同期
```text
bash /usr/lib/jma-receipt/bin/jma-dbsync.sh -v -allsync
```