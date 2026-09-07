<br>★バックアップ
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

<br>★SQLダンプファイル形式
```text
pg_dump -O [DB名] > [XXX.sql]
```
```text
pg_dump -O [DB名] > [XXX.back]
```

<br>★カスタムバイナリダンプ形式
```text
pg_dump -Fc -O [DB名] > [XXX.dump]
```

<br>★指定テーブル
```text
pg_dump -O -t [テーブル名] [DB名] > [XXX.sql]
```

<br>★指定テーブル（スキーマのみ）
```text
pg_dump -O -t -s [テーブル名] [DB名] > [XXX.sql]
```

<br>★指定テーブル除外
```text
pg_dump -O -T tbl_tensu orca > dump.sql
pg_dump -O --exclude-table=tbl_tensu orca > dump.sql
```

<br>★オプション
```text
-Fc カスタムバイナリダンプ形式
-O  所有者情報を含めない
-s  スキーマ(テーブル構造)のみ
-t  テーブル指定
-T  テーブル除外
```
