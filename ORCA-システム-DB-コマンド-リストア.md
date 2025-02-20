```csharp
psql -d -e [DB名] < [XXX.dump]
ex. psql -d -e orca < TBL_HKNNUM.dump

psqlオプション :
-d DB指定
-e 実行内容を標準出力