```csharp
【WebORCAサービス】
停止
sudo systemctl stop jma-receipt-weborca
起動
sudo systemctl start jma-receipt-weborca
再起動
sudo systemctl restart jma-receipt-weborca
起動状況確認
sudo systemctl status jma-receipt-weborca


【claimサービス】
停止
sudo systemctl stop claim.service
起動
sudo systemctl start claim.service
再起動
sudo systemctl restart claim.service
起動状況確認
sudo systemctl status claim.service


【jma-receipt-pusher】
pusher機能はWebORCAサービスに内包(※1)
push-exchngerの接続先 : ws://サーバIP:8000/ws

注意１
WebORCAサービスが起動していれば起動しており、停止していれば停止している


【バックアップ - dump形式】
sudo -u orca pg_dump -Fc orca > (バックアップファイル名).dump

【バックアップ - back形式】
pg_dump -O orca > XXX.back
tar -zcf XXX.tgz XXX.back

注意１
WebORCAサービスが停止していることを確認

注意２
"UTF-8"のバックアップファイル作成を推奨(※1)
→ [変換作業(ORCA管理機構公式サイト)](https://www.orca.med.or.jp/receipt/use/jisx0213/encode.html)

(※1)
"EUC-JP"の文字コードでバックアップファイルを作成しても構わない
ただし、リストア前 または リストアスクリプトで変換を行う必要がある

スクリプトでは、リストア処理後に変換処理の一環として不正文字チェックが実施される
不正文字があった場合はスクリプトは中断され、修正を促されるのでスクリプトを完遂出来ない

リストアの時間が無駄になる為、事前に UTF-8 にした方が良い


【リストア】
sudo cp -p XXX.dump /tmp/
/opt/jma/weborca/app/bin/onpre_db_import.sh /tmp/(バックアップファイル名).dump

注意１
必ず/tmp/配下にバックアップファイルを配置(コピー)
/home/orca/配下ではリストア不可

注意２
WebORCAサービスが停止していることを確認

注意３
リストア対象のバックアップファイルは絶対パスで指定

注意４
"ERROR: データベース orca に接続しているアプリケーションを終了してから実行してください。"が表示された場合
↓
sudo vi /etc/postgresql/バージョン番号/main/postgresql.conf
("#autovacuum = on" を "autovacuum = off"に変更)
↓
sudo systemctl restart postgresql.service
(postgresqlを再起動)
↓
リストア再実行
↓
sudo vi /etc/postgresql/バージョン番号/main/postgresql.conf
sudo systemctl restart postgresql.service
(編集箇所を元に戻し、postgresqlを再起動)


【文字コード変換のみ】
/opt/jma/weborca/app/bin/onpre_db_convert.sh

注意１
monbatch_clogはテーブル内を全削除　
sudo -u orca psql orca -c "delete from monbatch_clog ;"


【データベースのセットアップ】
sudo /opt/jma/weborca/app/bin/jma-setup


【プログラム更新】
更新
sudo weborca-install
バージョン確認
sudo weborca-install -l

※ weborca-installをcronで定期実行
サポート回答 → 問題ない


【個別カルテやカスタマイズ帳票、ラベルプリンタプログラム】
ソース配置場所
/usr/local/site-jma-receipt/

実行モジュール配置場所
/opt/jma/weborca/site-lib/

リコンパイルコマンド
sudo -u orca /opt/jma/weborca/app/scripts/allways/site-upgrade.sh