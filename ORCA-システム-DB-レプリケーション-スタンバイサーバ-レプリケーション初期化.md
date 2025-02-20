```csharp
cd /tmp/
sudo rm -rf /var/lib/postgresql/12/main
sudo -u postgres pg_basebackup -R -h 192.168.56.101 -p 5432 -U replication -D /var/lib/postgresql/12/main/ -W
Password:

pg_basebackupオプション :
-R レプリケーション設定を自動作成
-h マスタサーバのIP指定
-p マスタサーバのポート指定
-U マスタサーバのレプリケーション専用ユーザ指定
-D スタンバイサーバのバックアップ保存先ディレクトリ

-W パスワード入力要求
※ 環境変数 PGPASSWORD を設定していない限り、パスワードなし接続を試みる