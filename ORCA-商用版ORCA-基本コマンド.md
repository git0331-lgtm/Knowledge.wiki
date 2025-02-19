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
起動・停止設定
sudo dpkg-reconfigure jma-receipt


【jma-receipt-pusher】
停止
sudo systemctl stop jma-receipt-pusher
起動
sudo systemctl start jma-receipt-pusher
再起動
sudo systemctl restart jma-receipt-pusher
起動状況確認
sudo systemctl status jma-receipt-weborca
ps aux | grep pusher


【バックアップ - dump形式】
sudo -u orca pg_dump -Fc orca > (バックアップファイル名).dump

注意１
ORCAサービスが停止していることを確認

【バックアップ - back形式】
pg_dump -O orca > XXX.back
tar -zcf XXX.tgz XXX.back

注意１
ORCAサービスが停止していることを確認


【リストア - dump形式】
既存DB削除
dropdb orca

空DB作成
sudo jma-setup --noinstall

リストア
sudo -u orca pg_restore -x -O -d orca XXX.dump

注意１
ORCAサービスが停止していることを確認

注意２
以下のエラーは無視して問題ない

pg_restore: [archiver (db)] Error while PROCESSING TOC:
pg_restore: [archiver (db)] Error from TOC entry 4935; 0 0 COMMENT EXTENSION plpgsql
pg_restore: [archiver (db)] could not execute query: ERROR:  must be owner of extension plpgsql
    Command was: COMMENT ON EXTENSION plpgsql IS 'PL/pgSQL procedural language';

WARNING: errors ignored on restore: 1

【リストア - back形式】
既存DB削除
dropdb orca

空DB作成
sudo jma-setup --noinstall

DB圧縮ファイル解凍
tar -zvxf XXX.tgz

リストア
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