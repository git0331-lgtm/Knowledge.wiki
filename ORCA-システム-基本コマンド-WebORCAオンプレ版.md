```csharp
【WebORCAサービス】
停止
sudo systemctl stop jma-receipt-weborca.service
起動
sudo systemctl start jma-receipt-weborca.service
再起動
sudo systemctl restart jma-receipt-weborca.service
起動状況確認
sudo systemctl status jma-receipt-weborca.service


【claimサービス】
停止
sudo systemctl stop claim.service
起動
sudo systemctl start claim.service
再起動
sudo systemctl restart claim.service
起動状況確認
sudo systemctl status claim.service

※ポート番号を変更
/etc/jma-receipt/jma-receipt.env
CLAIM_PORT=XXX


【jma-receipt-pusher】
pusher機能はWebORCAサービスに内包
push-exchngerの接続先 : ws://サーバIP:8000/ws


【バックアップ - dump形式】
sudo -u orca pg_dump -Fc orca > XXX.dump


【リストア】
sudo cp -p XXX.dump /tmp/
/opt/jma/weborca/app/bin/onpre_db_import.sh /tmp/XXX.dump

※ "ERROR: データベース orca に接続しているアプリケーションを終了してから実行してください。"が表示された場合
sudo vi /etc/postgresql/バージョン番号/main/postgresql.conf
("#autovacuum = on" を "autovacuum = off"に変更)


【文字コード変換のみ】
/opt/jma/weborca/app/bin/onpre_db_convert.sh

※ monbatch_clogは全削除　
sudo -u orca psql orca -c "delete from monbatch_clog ;"


【DBセットアップ】
sudo /opt/jma/weborca/app/bin/jma-setup


【スキーマチェック】
cd /tmp && rm -f jma-receipt-dbscmchk.tgz && rm -rf jma-receipt-dbscmchk
wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz
tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
sudo bash jma-receipt-dbscmchk.sh


【プログラム更新】
sudo weborca-install

※ weborca-installをcronで定期実行 
サポート回答 → 問題ない


【バージョン確認】
sudo weborca-install -l