```csharp
cd /tmp/
sudo -u postgres /usr/lib/postgresql/12/bin/pg_ctl promote -D /var/lib/postgresql/12/main/

pg_ctlコマンド :
PostgreSQL の管理コマンド

promoteサブコマンド :
スタンバイサーバをマスタサーバに昇格

-D ディレクトリ指定