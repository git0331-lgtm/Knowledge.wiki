<pre>
ファイルサイズ・日時・所有者
sudo stat -c '%n | size=%s bytes | mtime=%y | owner=%U:%G | mode=%a' /opt/jma/weborca/log/{jma-receipt-weborca.log,orca-db-install-5.2.0.log,orca-db-install-thistime.log,orca-db-patch.log,version-info.log}

重要なエラー・状態を横断検索
sudo grep -HnEi 'FATAL|ERROR|Error|failed|does not exist|connection|refused|shutting down|DBHOST|DBUSER|DATABASE|DBENCODING|DBVERSION|Server Mode|CA_CRT|SERVER_CRT|SERVER_PEM' /opt/jma/weborca/log/{jma-receipt-weborca.log,orca-db-install-5.2.0.log,orca-db-install-thistime.log,orca-db-patch.log,version-info.log}

どのプログラムが各ログ名を使用しているか検索
for f in jma-receipt-weborca.log orca-db-install-5.2.0.log orca-db-install-thistime.log orca-db-patch.log version-info.log; do printf '\n===== %s =====\n' "$f"; sudo grep -RniF "$f" /opt/jma/weborca/app /opt/jma/weborca/mw /usr/bin /usr/sbin 2>/dev/null; done
</pre>

<pre>
★WebORCA本体
/opt/jma/weborca/log/jma-receipt-weborca.log
journalctl -u jma-receipt-weborca.service

★DBパッチ
/opt/jma/weborca/log/orca-db-patch.log

★DBインストール・セットアップ
/opt/jma/weborca/log/orca-db-install-5.2.0.log
/opt/jma/weborca/log/orca-db-install-thistime.log

★バージョン
/opt/jma/weborca/log/version-info.log

★DBインポート
/tmp/jma-receipt_db_check.log
/tmp/onpre_db_import/

★push-exchanger
/var/log/push-exchanger/push-exchanger.log

★オンライン資格確認
/var/log/onshi-tools/onshi-receiver.log
/var/log/onshi-tools/onshi-shell.log

★オンライン資格確認バックアップ
/mnt/onshi/bak/req
/mnt/onshi/bak/res

★証明書
/home/orcauser/.orca_catool/log/ca.log
</pre>


<pre>
/opt/jma/weborca/log/jma-receipt-weborca.log

WebORCAサーバー本体・ミドルウェアの起動状況や実行時エラーを確認

sudo tail -f /opt/jma/weborca/log/jma-receipt-weborca.log
sudo tail -n 100 /opt/jma/weborca/log/jma-receipt-weborca.log
sudo journalctl -u jma-receipt-weborca.service -b -n 200 --no-pager -l
</pre>

<pre>
/opt/jma/weborca/log/orca-db-patch.log

WebORCA起動時に実行される、日レセDBのスキーマパッチ処理を確認

sudo tail -f /opt/jma/weborca/log/orca-db-patch.log
sudo tail -n 100 /opt/jma/weborca/log/orca-db-patch.log
</pre>

<pre>
/opt/jma/weborca/log/orca-db-install-5.2.0.log

5.2.0系DBインストール・更新処理の記録

sudo tail -n 100 /opt/jma/weborca/log/orca-db-install-5.2.0.log
sudo less /opt/jma/weborca/log/orca-db-install-5.2.0.log
sudo sed -n '1,100p' /opt/jma/weborca/log/orca-db-install-5.2.0.log
</pre>

<pre>
/opt/jma/weborca/log/orca-db-install-thistime.log

直近のDBインストール・セットアップ処理の記録

sudo cat /opt/jma/weborca/log/orca-db-install-thistime.log
sudo stat -c 'file=%n size=%s bytes mtime=%y owner=%U:%G mode=%a' /opt/jma/weborca/log/orca-db-install-thistime.log
</pre>

<pre>
/opt/jma/weborca/log/version-info.log

WebORCA・日レセの適用バージョン情報

sudo cat /opt/jma/weborca/log/version-info.log; printf '\n'
sudo weborca-install -l
readlink -f /opt/jma/weborca/app
readlink -f /opt/jma/weborca/mw
</pre>

<pre>
/tmp/jma-receipt_db_check.log

DBチェック・エンコーディング確認等のログ

tail -f /tmp/jma-receipt_db_check.log
tail -n 100 /tmp/jma-receipt_db_check.log
</pre>

<pre>
push-exchanger
/var/log/push-exchanger/push-exchanger.log

onshi-tools
/var/log/onshi-tools/onshi-receiver.log
/var/log/onshi-tools/onshi-shell.log

bak
/mnt/onshi/bak/req
/mnt/onshi/bak/res
</pre>

<pre>
orca-catool
/home/orcauser/.orca_catool/log/ca.log
</pre>