```csharp
【最終適用されたWALトランザクションタイムスタンプ取得】
sudo -u postgres psql -c "SELECT pg_last_xact_replay_timestamp();" 

【同期プロセスID確認】
sudo -u orca psql -Aqntc "SELECT pid from pg_stat_wal_receiver;"

【localhost接続時の表示】
WebORCAオンプレ版 ：「ログインに失敗しました」
MONTSUQI版オンプレ：「従サーバに接続しています」