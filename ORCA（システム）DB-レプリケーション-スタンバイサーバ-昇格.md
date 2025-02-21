```csharp
cd /tmp/
sudo -u postgres /usr/lib/postgresql/14/bin/pg_ctl promote -D /var/lib/postgresql/14/main/

pg_ctlコマンド :
PostgreSQL の管理コマンド

promoteサブコマンド :
スタンバイサーバをマスタサーバに昇格

promoteサブコマンドオプション :
-D ディレクトリ指定