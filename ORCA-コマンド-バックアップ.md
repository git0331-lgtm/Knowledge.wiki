<br>★公式手順<br>
<br>バックアップ
```text
mkdir ~/work
```
```text
sudo systemctl stop jma-receipt-weborca
```
```text
sudo -u orca pg_dump -Fc orca > XXXXX.dump
```

暗号化
```text
mkdir ~/work
```
```text
cp <dumpファイル名> ~/work
```
```text
gpg --no-symkey-cache -c ~/work/<dumpファイル名>
```

複合
```text
cp -pr ~/work /tmp
```
```text
gpg --no-symkey-cache -o /tmp/<復号後ファイル名> -d /tmp/work/<gpgファイル名>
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

<br>★オプション
```text
-s  スキーマ(テーブル構造)のみ
-t  テーブル指定
-T  テーブル除外
```
