```csharp
【WebORCA構築手順書URL】- 必要に応じて参照
https://ftp.orca.med.or.jp/pub/data/weborca/weborca-setup-20231012.pdf

【医療機関テナント】
証明書 : client
ID : u0000
パスワード : 

【バックアップ-1】
sudo -u orca pg_dump -Fc orca > XXX-1.dump

【ORCAプラグイン削除】
組込み済みプラグイン削除

【ミドルウェア更新】
sudo apt-get update
sudo apt-get dist-upgrade

【ORCAプログラム・マスタ更新】
プログラム更新
マスタ更新

【不要テーブル削除】
wget http://ftp.orca.med.or.jp/pub/data/ginbee/fix_db_20170922.tgz
tar xvzf fix_db_20170922.tgz
sudo -u orca psql orca < fix_db_20170922.sql
※不要なテーブル削除時に、該当テーブルが存在しない旨のメッセージが表示されるが、無視して問題なし

【スキーマチェック】
cd /tmp
rm -f jma-receipt-dbscmchk.tgz
rm -rf jma-receipt-dbscmchk
wget http://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz
tar xvzf jma-receipt-dbscmchk.tgz
cd jma-receipt-dbscmchk
sudo bash jma-receipt-dbscmchk.sh

【バックアップ-2】
sudo systemctl stop jma-receipt
sudo -u orca pg_dump -Fc orca > XXX-2.dump

【リストア】
管理サイトログイン
【バックアップ-2】で作成したデータをリストア