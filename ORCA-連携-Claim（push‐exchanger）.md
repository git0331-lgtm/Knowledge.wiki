【プログラム】
```text
push-exchanger(Ver 0.0.27)
```

<br>【config.yml】<br>
```text
https://ftp.orca.med.or.jp/pub/data/weborca/weborca-pushexchangersettingsample-20220309.pdf
```

```text
push-exchanger を起動し、"command":"subscribed" が表示されることを確認
api_key: にはWebORCA APIキーを入力
設定ファイルには日本語を含まない
パスは " / " で区切る
```

<br>【claim.yml】<br>
```text
claimデータ送信先情報 を記述
ORCA(9000) で 「1 する」と設定
患者登録等で XMLファイル が作成され、指定した端末にclaimデータを送信
```

   各項目の設定事項 :
```text
   --- 
   :xml_log_dir:  【XML保存ディレクトリ】 
   :xml_log_limit:【XML保存上限数】
   :servers: 
     - :name:【端末名】 
       :host:【IPアドレス】 
       :port:【ポート番号】
       :encoding:【文字エンコード】 
       :event: [accept,account] → この部分は編集しない
```

```text
   ---
   :xml_log_dir: "C:/Program Files (x86)/push-exchanger/tmp/claim_xml"
   :xml_log_limit: 100
   :servers:
    - :name: ubuntu18vm
      :host: 192.168.1.145
      :port: 9999
      :encoding: UTF-8
      :event: [accept,account]
```

<br>【検証】<br>
```text
XMLファイルが作成されたとしても、指定端末にclaimデータ未送信の場合あり
送信有無の確認はポート監視をする
```

```text
sudo tcpdump -nn -i eth0(NIC名) host IPアドレス(push-exchangerインストール端末) and tcp port 9999 
```
```text
sudo nc -lp 9999
```

```text
ファイアウォール有効の場合
ポート開放 or ファイアウォールOFF
```