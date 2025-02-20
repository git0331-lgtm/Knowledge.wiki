```csharp
1. マスタサーバでWAL作成
2. スタンバイサーバが要求 
3. マスタサーバがWAL送信

※ WAL(Write-Ahead Log)
データベースの変更を記録したログ
データがディスクに書き込まれる前に変更内容を記録

※ /var/lib/postgresql/バージョン番号/main
データベースのデータ格納場所