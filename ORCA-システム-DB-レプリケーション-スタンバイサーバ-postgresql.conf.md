```csharp
max_wal_senders = 2    ・・・ WAL送信プロセス数
hot_standby = on       ・・・ 読み取り専用

※ max_wal_senders
実際はマスタサーバの設定に依存
マスタサーバ側設定を推測するための設定