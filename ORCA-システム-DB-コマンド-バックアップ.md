```csharp
【スキーマ】
pg_dump -t -s [テーブル名] [DB名] > [ファイル.sql]
ex. pg_dump -t -s TBL_HKNNUM orca > TBL_HKNNUM_schema.sql

pg_dumpオプション :
-s スキーマ(テーブル構造)のみ

【スキーマ・データ】
pg_dump -t [テーブル名] [DB名] > [ファイル.sql]
ex. pg_dump -t TBL_HKNNUM orca > TBL_HKNNUM.sql

pg_dumpオプション :
-t テーブル指定