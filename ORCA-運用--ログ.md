ファイルサイズ・日時・所有者
```text
sudo stat -c '%n | size=%s bytes | mtime=%y | owner=%U:%G | mode=%a' /opt/jma/weborca/log/{jma-receipt-weborca.log,orca-db-install-5.2.0.log,orca-db-install-thistime.log,orca-db-patch.log,version-info.log}
```

重要なエラー・状態を横断検索
```text
sudo grep -HnEi 'FATAL|ERROR|Error|failed|does not exist|connection|refused|shutting down|DBHOST|DBUSER|DATABASE|DBENCODING|DBVERSION|Server Mode|CA_CRT|SERVER_CRT|SERVER_PEM' /opt/jma/weborca/log/{jma-receipt-weborca.log,orca-db-install-5.2.0.log,orca-db-install-thistime.log,orca-db-patch.log,version-info.log}
```

どのプログラムが各ログ名を使用しているか検索
```text
for f in jma-receipt-weborca.log orca-db-install-5.2.0.log orca-db-install-thistime.log orca-db-patch.log version-info.log; do printf '\n===== %s =====\n' "$f"; sudo grep -RniF "$f" /opt/jma/weborca/app /opt/jma/weborca/mw /usr/bin /usr/sbin 2>/dev/null; done
```

<br>WebORCAサーバー本体・ミドルウェアの起動状況や実行時エラーを確認<br>
/opt/jma/weborca/log/jma-receipt-weborca.log

```text
sudo tail -f /opt/jma/weborca/log/jma-receipt-weborca.log
```
```text
sudo tail -n 100 /opt/jma/weborca/log/jma-receipt-weborca.log
```
```text
sudo journalctl -u jma-receipt-weborca.service -b -n 200 --no-pager -l
```

<br>WebORCA起動時に実行される、日レセDBのスキーマパッチ処理を確認<br>
/opt/jma/weborca/log/orca-db-patch.log
```text
sudo tail -f /opt/jma/weborca/log/orca-db-patch.log
```
```text
sudo tail -n 100 /opt/jma/weborca/log/orca-db-patch.log
```

<br>5.2.0系DBインストール・更新処理の記録<br>
/opt/jma/weborca/log/orca-db-install-5.2.0.log
```text
sudo tail -n 100 /opt/jma/weborca/log/orca-db-install-5.2.0.log
```
```text
sudo less /opt/jma/weborca/log/orca-db-install-5.2.0.log
```
```text
sudo sed -n '1,100p' /opt/jma/weborca/log/orca-db-install-5.2.0.log
```

<br>直近のDBインストール・セットアップ処理の記録<br>
/opt/jma/weborca/log/orca-db-install-thistime.log
```text
sudo cat /opt/jma/weborca/log/orca-db-install-thistime.log
```
```text
sudo stat -c 'file=%n size=%s bytes mtime=%y owner=%U:%G mode=%a' /opt/jma/weborca/log/orca-db-install-thistime.log
```

<br>WebORCA・日レセの適用バージョン情報<br>
/opt/jma/weborca/log/version-info.log
```text
sudo cat /opt/jma/weborca/log/version-info.log; printf '\n'
```
```text
sudo weborca-install -l
```
```text
readlink -f /opt/jma/weborca/app
```
```text
readlink -f /opt/jma/weborca/mw
```

<br>DBチェック・エンコーディング確認等のログ<br>
/tmp/jma-receipt_db_check.log
```text
tail -f /tmp/jma-receipt_db_check.log
```
```text
tail -n 100 /tmp/jma-receipt_db_check.log
```

<br>push-exchanger<br>
/var/log/push-exchanger/push-exchanger.log

<br>onshi-tools<br>
/var/log/onshi-tools/onshi-receiver.log
/var/log/onshi-tools/onshi-shell.log

<br>bak<br>
/mnt/onshi/bak/req
/mnt/onshi/bak/res

<br>orca-catool<br>
/home/orcauser/.orca_catool/log/ca.log