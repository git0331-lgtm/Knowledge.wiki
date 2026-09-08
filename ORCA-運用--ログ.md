ログ一覧
---

<details open>
<summary>WebORCA｜サービス・本体</summary>

サービスの起動・停止・異常終了・終了コード。journalctlで確認
```text
jma-receipt-weborca.service
```

WebORCA本体の起動処理・DB接続・HTTP/HTTPS・証明書・実行時エラー
```text
/opt/jma/weborca/log/jma-receipt-weborca.log
```

</details>

<details>
<summary>DB｜構築・更新・インポート</summary>

今回のDBインストール・セットアップ処理
```text
/opt/jma/weborca/log/orca-db-install-thistime.log
```

5.2.0系DBのインストール・更新処理
```text
/opt/jma/weborca/log/orca-db-install-5.2.0.log
```

DBスキーマ変更・パッチ適用・SQLエラー
```text
/opt/jma/weborca/log/orca-db-patch.log
```

DBインポート・DBチェック時の確認先
```text
/tmp/jma-receipt_db_check.log
```

/tmp配下のファイルは、調査後に必要なものを別の場所へ保存する。

</details>

<details>
<summary>バージョン情報</summary>

WebORCA・日レセのバージョン情報。エラー監視用ではなく、内容を確認するファイル
```text
/opt/jma/weborca/log/version-info.log
```

</details>

<details>
<summary>オンライン資格確認｜PUSH・取込・退避ファイル</summary>

push-exchanger：WebORCAからのPUSH通知・連携処理
```text
/var/log/push-exchanger/push-exchanger.log
```

onshi-shell：onshi-toolsのシェル・補助処理
```text
/var/log/onshi-tools/onshi-shell.log
```

onshi-receiver：返却された資格確認結果ファイルの処理・WebORCAへの取込
```text
/var/log/onshi-tools/onshi-receiver.log
```

要求ファイルの退避先。ログファイルではなくディレクトリ
```text
/mnt/onshi/bak/req
```

応答ファイルの退避先。ログファイルではなくディレクトリ
```text
/mnt/onshi/bak/res
```

</details>

<details>
<summary>証明書｜orca-catool</summary>

CA・サーバ証明書・クライアント証明書等の作成・操作
```text
/home/orcauser/.orca_catool/log/ca.log
```

</details>

コマンド
---

`<ログファイル>`・`<サービス名>`・`<ディレクトリ>` は、上の一覧の値に置き換える。`< >` は残さない。

<details open>
<summary>閲覧・監視</summary>

直近100行
```text
sudo tail -n 100 <ログファイル>
```

先頭100行
```text
sudo sed -n '1,100p' <ログファイル>
```

全体をスクロールして閲覧
```text
sudo less <ログファイル>
```

短いファイルを一括表示
```text
sudo cat <ログファイル>
```

リアルタイム監視
```text
sudo tail -f <ログファイル>
```

監視の終了は Ctrl+C。lessの終了は q。

</details>

<details>
<summary>検索・ファイル情報</summary>

エラー検索
```text
sudo grep -HniE 'FATAL|ERROR|failed|exception' <ログファイル>
```

任意の文字列を検索
```text
sudo grep -HniE '<検索文字>' <ログファイル>
```

DB接続・証明書設定などを含めて検索
```text
sudo grep -HniE 'FATAL|ERROR|failed|does not exist|connection|refused|shutting down|DBHOST|DBUSER|DATABASE|DBENCODING|DBVERSION|Server Mode|CA_CRT|SERVER_CRT|SERVER_PEM' <ログファイル>
```

ファイルサイズ・更新日時・所有者・権限
```text
sudo stat -c '%n | size=%s bytes | mtime=%y | owner=%U:%G | mode=%a' <ログファイル>
```

</details>

<details>
<summary>複数ログの横断確認</summary>

サイズ・更新日時等をまとめて確認
```text
sudo stat -c '%n | size=%s bytes | mtime=%y | owner=%U:%G | mode=%a' <ログファイル1> <ログファイル2>
```

エラーをまとめて検索
```text
sudo grep -HniE 'FATAL|ERROR|failed|exception' <ログファイル1> <ログファイル2>
```

対象を増やす場合は、ファイルのパスを半角スペースで続ける。

</details>

<details>
<summary>ログの作成元・参照元を調べる</summary>

`<ログファイル名>` は、パスを除いた名前に置き換える。例：orca-db-patch.log

プログラム・スクリプト内でログ名を検索
```text
sudo grep -RniF '<ログファイル名>' /opt/jma/weborca/app /opt/jma/weborca/mw /usr/bin /usr/sbin 2>/dev/null
```

</details>

<details>
<summary>systemd｜状態・ログ</summary>

WebORCAの場合、`<サービス名>` は `jma-receipt-weborca.service` に置き換える。

サービス状態
```text
sudo systemctl status <サービス名>
```

今回のOS起動以降・直近200行
```text
sudo journalctl -u <サービス名> -b -n 200 --no-pager -l
```

今回のOS起動以降を全体閲覧
```text
sudo journalctl -u <サービス名> -b -l
```

リアルタイム監視
```text
sudo journalctl -u <サービス名> -f -l
```

</details>

<details>
<summary>バージョン・配置先の確認</summary>

version-info.logの内容は「閲覧・監視」のcatで確認する。

WebORCAインストール情報
```text
sudo weborca-install -l
```

現在のappのリンク先
```text
readlink -f /opt/jma/weborca/app
```

現在のmwのリンク先
```text
readlink -f /opt/jma/weborca/mw
```

</details>

<details>
<summary>要求・応答ファイルの確認</summary>

`<ディレクトリ>` は `/mnt/onshi/bak/req` または `/mnt/onshi/bak/res` に置き換える。

更新日時の新しい順に表示
```text
ls -lht <ディレクトリ>
```

先頭20行だけ表示
```text
ls -lht <ディレクトリ> | head -n 20
```

1秒ごとに一覧を更新
```text
watch -n 1 'ls -lht <ディレクトリ> | head -n 20'
```

個別のXMLファイルは「閲覧・監視」のlessで確認する。

</details>

<details>
<summary>操作・オプション早見表</summary>

| 操作 | キー |
|---|---|
| tail -f・journalctl -f・watchを終了 | Ctrl+C |
| lessで検索 | /ERROR |
| lessで次の検索結果へ | n |
| lessを終了 | q |

| grepの指定 | 意味 |
|---|---|
| -H | ファイル名を表示 |
| -n | 行番号を表示 |
| -i | 大文字・小文字を区別しない |
| -E | 拡張正規表現を使用 |
| -F | 検索文字列を正規表現ではなく、そのままの文字列として扱う |
| -R | ディレクトリ配下を再帰的に検索 |

</details>