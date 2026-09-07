---
基本コマンド  
---

直近100行を表示
```text
sudo tail -n 100 <ログファイル>
```

リアルタイム監視
```text
sudo tail -f <ログファイル>
```

全体をスクロールして閲覧
```text
sudo less <ログファイル>
```

エラーを検索
```text
sudo grep -niE 'FATAL|ERROR|failed' <ログファイル>
```

ファイルサイズ・更新日時・所有者・権限を確認
```text
sudo stat -c '%n | size=%s bytes | mtime=%y | owner=%U:%G | mode=%a' <ファイル>
```

```text
tail -n 100
→ 直近100行を表示

tail -f
→ 新しく追記された内容をリアルタイム表示
→ 終了：Ctrl+C

less
→ 全体をスクロールして閲覧
→ /ERROR ：検索
→ n      ：次の検索結果
→ q      ：終了

grep -n
→ 行番号を表示

grep -i
→ 大文字・小文字を区別しない

grep -E
→ | などの拡張正規表現を使用
```

---
複数ログの横断確認  
---

ファイルサイズ・更新日時・所有者・権限
```text
sudo stat -c '%n | size=%s bytes | mtime=%y | owner=%U:%G | mode=%a' /opt/jma/weborca/log/{jma-receipt-weborca.log,orca-db-install-5.2.0.log,orca-db-install-thistime.log,orca-db-patch.log,version-info.log}
```

重要なエラー・状態を横断検索
```text
sudo grep -HnEi 'FATAL|ERROR|failed|does not exist|connection|refused|shutting down|DBHOST|DBUSER|DATABASE|DBENCODING|DBVERSION|Server Mode|CA_CRT|SERVER_CRT|SERVER_PEM' /opt/jma/weborca/log/{jma-receipt-weborca.log,orca-db-install-5.2.0.log,orca-db-install-thistime.log,orca-db-patch.log,version-info.log}
```

どのプログラムが各ログ名を使用しているか検索
```text
for f in jma-receipt-weborca.log orca-db-install-5.2.0.log orca-db-install-thistime.log orca-db-patch.log version-info.log; do printf '\n===== %s =====\n' "$f"; sudo grep -RniF "$f" /opt/jma/weborca/app /opt/jma/weborca/mw /usr/bin /usr/sbin 2>/dev/null; done
```

---
障害時の確認順  
---

WebORCAが起動しない・ログインできない

```text
systemctl status / journalctl
↓
jma-receipt-weborca.log
↓
orca-db-patch.log
↓
orca-db-install-*.log
```

オンライン資格確認が「資格確認中」のまま

```text
WebORCA
↓
push-exchanger.log
↓
/mnt/onshi/bak/req
↓
オンライン資格確認
↓
/mnt/onshi/bak/res
↓
onshi-receiver.log
↓
WebORCAへ結果取込
```

---
WebORCA本体  
---

WebORCA本体の起動、PostgreSQL接続、HTTP/HTTPS、SSL/TLS、実行時エラーなどを確認

```text
/opt/jma/weborca/log/jma-receipt-weborca.log
```

直近100行
```text
sudo tail -n 100 /opt/jma/weborca/log/jma-receipt-weborca.log
```

全体閲覧
```text
sudo less /opt/jma/weborca/log/jma-receipt-weborca.log
```

リアルタイム監視
```text
sudo tail -f /opt/jma/weborca/log/jma-receipt-weborca.log
```

エラー検索
```text
sudo grep -niE 'FATAL|ERROR|failed|connection|refused|does not exist|shutting down' /opt/jma/weborca/log/jma-receipt-weborca.log
```

---
WebORCAのsystemdログ  
---

systemdから見たWebORCAサービスの起動、停止、異常終了、exit-codeなどを確認

状態確認
```text
sudo systemctl status jma-receipt-weborca.service
```

今回のOS起動以降・直近200行
```text
sudo journalctl -u jma-receipt-weborca.service -b -n 200 --no-pager -l
```

今回のOS起動以降を全体閲覧
```text
sudo journalctl -u jma-receipt-weborca.service -b -l
```

リアルタイム監視
```text
sudo journalctl -u jma-receipt-weborca.service -f -l
```

```text
journalctl
→ systemdから見たサービスの起動・停止・異常終了

jma-receipt-weborca.log
→ WebORCA内部の処理・エラー
```

---
DBスキーマ・パッチ  
---

DB構造変更、スキーマパッチ、SQL実行エラーなどを確認

```text
/opt/jma/weborca/log/orca-db-patch.log
```

直近100行
```text
sudo tail -n 100 /opt/jma/weborca/log/orca-db-patch.log
```

全体閲覧
```text
sudo less /opt/jma/weborca/log/orca-db-patch.log
```

リアルタイム監視
```text
sudo tail -f /opt/jma/weborca/log/orca-db-patch.log
```

エラー検索
```text
sudo grep -niE 'FATAL|ERROR|failed|does not exist|duplicate|syntax error' /opt/jma/weborca/log/orca-db-patch.log
```

---
直近のDBインストール・セットアップ  
---

直近に実行したDB作成、DBインストール、セットアップ処理を確認

```text
/opt/jma/weborca/log/orca-db-install-thistime.log
```

全体閲覧
```text
sudo cat /opt/jma/weborca/log/orca-db-install-thistime.log
```

長い場合
```text
sudo less /opt/jma/weborca/log/orca-db-install-thistime.log
```

リアルタイム監視
```text
sudo tail -f /opt/jma/weborca/log/orca-db-install-thistime.log
```

更新日時・サイズ等を確認
```text
sudo stat -c '%n | size=%s bytes | mtime=%y | owner=%U:%G | mode=%a' /opt/jma/weborca/log/orca-db-install-thistime.log
```

---
5.2.0系DBインストール・更新  
---

日レセ5.2.0系DBのインストール・更新処理の詳細を確認

```text
/opt/jma/weborca/log/orca-db-install-5.2.0.log
```

直近100行
```text
sudo tail -n 100 /opt/jma/weborca/log/orca-db-install-5.2.0.log
```

全体閲覧
```text
sudo less /opt/jma/weborca/log/orca-db-install-5.2.0.log
```

先頭100行
```text
sudo sed -n '1,100p' /opt/jma/weborca/log/orca-db-install-5.2.0.log
```

リアルタイム監視
```text
sudo tail -f /opt/jma/weborca/log/orca-db-install-5.2.0.log
```

エラー検索
```text
sudo grep -niE 'FATAL|ERROR|failed|does not exist|connection|refused' /opt/jma/weborca/log/orca-db-install-5.2.0.log
```

---
バージョン情報  
---

WebORCA・日レセの適用バージョンを確認

エラー監視用ではなく、現在のバージョン確認用

```text
/opt/jma/weborca/log/version-info.log
```

内容確認
```text
sudo cat /opt/jma/weborca/log/version-info.log; printf '\n'
```

WebORCAインストール情報
```text
sudo weborca-install -l
```

現在使用中のapp
```text
readlink -f /opt/jma/weborca/app
```

現在使用中のmw
```text
readlink -f /opt/jma/weborca/mw
```

---
DBインポート・DBチェック  
---

DBチェック、dump、pg_restore、エンコーディング確認などを確認

```text
/tmp/jma-receipt_db_check.log
```

直近100行
```text
tail -n 100 /tmp/jma-receipt_db_check.log
```

全体閲覧
```text
less /tmp/jma-receipt_db_check.log
```

リアルタイム監視
```text
tail -f /tmp/jma-receipt_db_check.log
```

エラー・状態検索
```text
grep -niE 'ERROR|failed|encoding|pg_restore|database|dump' /tmp/jma-receipt_db_check.log
```

```text
/tmp 配下
→ 一時ファイル
→ 恒久保存用ログではない
```

---
push-exchanger  
---

WebORCAからオンライン資格確認処理へのPUSH連携を確認

患者登録後に「資格確認中」のまま進まない場合などに最初に確認

```text
/var/log/push-exchanger/push-exchanger.log
```

直近100行
```text
sudo tail -n 100 /var/log/push-exchanger/push-exchanger.log
```

全体閲覧
```text
sudo less /var/log/push-exchanger/push-exchanger.log
```

リアルタイム監視
```text
sudo tail -f /var/log/push-exchanger/push-exchanger.log
```

エラー検索
```text
sudo grep -niE 'ERROR|failed|connection|refused|disconnect' /var/log/push-exchanger/push-exchanger.log
```

---
onshi-shell  
---

onshi-toolsのシェル・補助処理を確認

```text
/var/log/onshi-tools/onshi-shell.log
```

直近100行
```text
sudo tail -n 100 /var/log/onshi-tools/onshi-shell.log
```

全体閲覧
```text
sudo less /var/log/onshi-tools/onshi-shell.log
```

リアルタイム監視
```text
sudo tail -f /var/log/onshi-tools/onshi-shell.log
```

エラー検索
```text
sudo grep -niE 'ERROR|failed|exception' /var/log/onshi-tools/onshi-shell.log
```

---
onshi-receiver  
---

オンライン資格確認から返却された資格確認結果ファイルの受信、処理、WebORCAへの取込を確認

```text
/var/log/onshi-tools/onshi-receiver.log
```

直近100行
```text
sudo tail -n 100 /var/log/onshi-tools/onshi-receiver.log
```

全体閲覧
```text
sudo less /var/log/onshi-tools/onshi-receiver.log
```

リアルタイム監視
```text
sudo tail -f /var/log/onshi-tools/onshi-receiver.log
```

エラー検索
```text
sudo grep -niE 'ERROR|failed|exception|API|XML|PDF' /var/log/onshi-tools/onshi-receiver.log
```

---
オンライン資格確認の要求・応答ファイル  
---

ログではなく、オンライン資格確認で処理された要求・応答ファイルの退避先

```text
/mnt/onshi/bak/req
/mnt/onshi/bak/res
```

```text
req
→ 資格確認要求ファイル

res
→ 資格確認応答ファイル
```

reqを新しい順に確認
```text
ls -lht /mnt/onshi/bak/req | head -n 20
```

resを新しい順に確認
```text
ls -lht /mnt/onshi/bak/res | head -n 20
```

reqをリアルタイム監視
```text
watch -n 1 'ls -lht /mnt/onshi/bak/req | head -n 20'
```

resをリアルタイム監視
```text
watch -n 1 'ls -lht /mnt/onshi/bak/res | head -n 20'
```

XMLを閲覧
```text
less /mnt/onshi/bak/res/<ファイル名.xml>
```

---
orca-catool  
---

orca-catoolによるCA、サーバ証明書、クライアント証明書などの処理を確認

```text
/home/orcauser/.orca_catool/log/ca.log
```

直近100行
```text
tail -n 100 /home/orcauser/.orca_catool/log/ca.log
```

全体閲覧
```text
less /home/orcauser/.orca_catool/log/ca.log
```

リアルタイム監視
```text
tail -f /home/orcauser/.orca_catool/log/ca.log
```