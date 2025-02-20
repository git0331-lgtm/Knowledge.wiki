```csharp
psql -d -e [DB名] < [ファイル.sql]
ex. psql -d -e orca < TBL_HKNNUM.sql

psqlオプション :
-d DB指定
-e 実行内容を標準出力