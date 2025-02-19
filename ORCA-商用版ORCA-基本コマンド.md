```csharp
【ORCAサービス】
停止
sudo systemctl stop jma-receipt
起動
sudo systemctl start jma-receipt
再起動
sudo systemctl restart jma-receipt
起動状況確認
sudo systemctl status jma-receipt


【claimサービス】
再設定
sudo dpkg-reconfigure jma-receipt


【jma-receipt-pusher】


【バックアップ - dump形式】
sudo -u orca pg_dump -Fc orca > (バックアップファイル名).dump

【バックアップ - back形式】
pg_dump -O orca > XXX.back
tar -zcf XXX.tgz XXX.back

注意１
ORCAサービスが停止していることを確認


【リストア - dump形式】
sudo cp -p XXX.dump /tmp/
/opt/jma/weborca/app/bin/onpre_db_import.sh /tmp/(バックアップファイル名).dump

【リストア - back形式】
tar -zvxf XXX.tgz
psql -e orca < XXX.back

注意１
ORCAサービスが停止していることを確認


【データベースのセットアップ】
sudo jma-setup


【主従同期】
設定ファイル編集
/etc/jma-receipt/dbgroup.inc

同期実行
sudo dpkg-reconfigure jma-receipt
※ 通常は「はい」→「いいえ」→「いいえ」


【主従不整合】
bash /usr/lib/jma-receipt/bin/jma-dbsync.sh -v -allsync


【個別カルテやカスタマイズ帳票、ラベルプリンタプログラム】
ソース配置場所
/usr/local/site-jma-receipt/

実行モジュール配置場所
/opt/jma/weborca/site-lib/

リコンパイルコマンド
sudo -u orca /opt/jma/weborca/app/scripts/allways/site-upgrade.sh