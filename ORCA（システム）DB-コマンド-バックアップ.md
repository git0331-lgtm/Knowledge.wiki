```csharp
【SQLダンプファイル形式】
pg_dump -O [DB名] > [XXX.back]

【カスタムバイナリダンプ形式】
pg_dump -Fc -O [DB名] > [XXX.dump]

【指定テーブル】
pg_dump -O -t [テーブル名] [DB名] > [XXX.sql]
ex. pg_dump -O -t TBL_HKNNUM orca > TBL_HKNNUM.sql

【指定テーブル（スキーマのみ）】
pg_dump -O -t -s [テーブル名] [DB名] > [XXX.sql]
ex. pg_dump -O -t -s TBL_HKNNUM orca > TBL_HKNNUM_schema.sql

【指定テーブル除外】
pg_dump -O -T tbl_tensu orca > dump.sql
pg_dump -O --exclude-table=tbl_tensu orca > dump.sql

pg_dumpオプション :
-Fc カスタムバイナリダンプ形式
-O  所有者情報を含めない
-s  スキーマ(テーブル構造)のみ
-t  テーブル指定
-T  テーブル除外