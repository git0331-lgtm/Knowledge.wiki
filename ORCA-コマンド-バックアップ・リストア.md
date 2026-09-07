★バックアップ～リストア<br>
<br>バックアップ
```text
sudo systemctl stop jma-receipt-weborca
```
```text
sudo -u orca pg_dump -Fc orca > /tmp/<dumpファイル名>
```

暗号化
```text
gpg --no-symkey-cache -c ~/tmp/<dumpファイル名>
```

複合
```text
gpg --no-symkey-cache -o /tmp/<復号後ファイル名> -d /tmp/<gpgファイル名>
```

リストア
```text
sudo systemctl stop jma-receipt-weborca
```
```text
/opt/jma/weborca/app/bin/onpre_db_import.sh /tmp/<dumpファイル名>
```
```text
sudo /opt/jma/weborca/app/bin/jma-setup
```
```text
sudo systemctl restart postgresql.service && sudo systemctl status postgresql.service
```
```text
sudo systemctl restart jma-receipt-weborca && sudo systemctl status jma-receipt-weborca
```
```text
sudo reboot
```

<br>★カスタムバイナリダンプ形式<br>
<br>バックアップ
```text
pg_dump -Fc -O [DB名] > [XXX.dump]
```
<br>リストア
```text
pg_restore -e -d [DB名] < [XXX.dump]
```
<br>オプション
```text
-Fc カスタムバイナリダンプ形式
-O  所有者情報を含めない
```

<br>★SQLダンプファイル形式<br>
<br>バックアップ
```text
pg_dump -O [DB名] > [XXX.sql]
```
```text
pg_dump -O [DB名] > [XXX.back]
```

<br>リストア
```text
psql -e -d [DB名] < [XXX.sql]
```
```text
psql -e -d [DB名] < [XXX.back]
```
<br>オプション
```text
-e 実行内容を標準出力
-d DB指定
```

<br>★テーブル
```text
pg_dump -O -t [テーブル名] [DB名] > [XXX.sql]
```

<br>★スキーマ
```text
pg_dump -O -t -s [テーブル名] [DB名] > [XXX.sql]
```

<br>★除外
```text
pg_dump -O -T tbl_tensu orca > dump.sql
pg_dump -O --exclude-table=tbl_tensu orca > dump.sql
```

<br>オプション
```text
-s  スキーマ(テーブル構造)のみ
-t  テーブル指定
-T  テーブル除外
```
