```csharp
【医療機関テナント】
証明書 : client
ID : u0000
パスワード : 

【患者数確認】
当日 : 
当月 : 

【更新作業】
プログラム更新・マスタ更新・プラグイン更新

【ORCAサービス停止】
sudo systemctl stop jma-receipt-weborca.service
sudo systemctl stop jma-receipt.service
sudo /etc/init.d/jma-receipt stop
sudo service jma-receipt stopp

【ORCAサービス状況確認】
sudo systemctl status jma-receipt-weborca.service
sudo systemctl status jma-receipt.service

【バックアップ-1】
sudo -u orca pg_dump -Fc orca > XXX-1.dump

【ORCAサービス起動】
sudo systemctl start jma-receipt.service
sudo /etc/init.d/jma-receipt start
sudo service jma-receipt start

【ORCAプラグイン削除】
組込み済みプラグイン削除

【ミドルウェア更新】
sudo apt-get update
sudo apt-get dist-upgrade

【不要テーブル削除】
wget http://ftp.orca.med.or.jp/pub/data/ginbee/fix_db_20170922.tgz
tar xvzf fix_db_20170922.tgz
sudo -u orca psql orca < fix_db_20170922.sql

※該当テーブルが存在しない旨のメッセージが表示されるが問題なし

【スキーマチェック】
cd /tmp && rm -f jma-receipt-dbscmchk.tgz && rm -rf jma-receipt-dbscmchk
wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz
tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
sudo bash jma-receipt-dbscmchk.sh

※ エラー時問い合わせ先 : weborca-support@orcamo.jp

【ORCAサービス停止】
sudo systemctl stop jma-receipt-weborca.service
sudo systemctl stop jma-receipt.service
sudo /etc/init.d/jma-receipt stop
sudo service jma-receipt stopp

【ORCAサービス状況確認】
sudo systemctl status jma-receipt-weborca.service
sudo systemctl status jma-receipt.service

【バックアップ-2】
sudo -u orca pg_dump -Fc orca > XXX-2.dump

【リストア】
管理サイトログイン
XXX-2.dump をリストア