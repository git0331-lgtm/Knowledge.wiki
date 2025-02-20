```csharp
【スキーマ】
pg_dump -t -s [テーブル名] [DB名] > [ファイル.dump]
ex. pg_dump -t -s TBL_HKNNUM orca > TBL_HKNNUM_schema.dump

【スキーマ・データ】
pg_dump -t [テーブル名] [DB名] > [ファイル.dump]
ex. pg_dump -t TBL_HKNNUM orca > TBL_HKNNUM.dump

pg_dumpオプション :
-s スキーマ(テーブル構造)のみ
-t テーブル指定