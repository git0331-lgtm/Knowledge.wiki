ホスト名追加
```text
sudo vi /etc/hosts
```
```text
#add
192.168.151.45 weborca-main
```

<br>インストール
```text
sudo apt -y update && sudo apt-get -y install orca-catool
```
```text
orca-catool
```
```text
y
```

<br>期限
```text
sudo vi ~/.orca_catool/config.yml
```
```text
:server_cert_validity: 3650
:client_cert_validity: 3650
```

<br>サーバ証明書発行
```text
cd && orca-catool issue_server_cert -i 192.168.151.45
```
```text
cd && orca-catool issue_server_cert -c weborca-main
```
```text
cd && orca-catool issue_server_cert -i 192.168.151.45 -c weborca-main
```

<br>配置
```text
cd && cd certs/
```
```text
unzip 000002__JP_orca_weborca-main.zip
```

```text
cd 000002__JP_orca_weborca-main/
```
```text
sudo cp 000002__JP_orca_weborca-main.crt /opt/jma/weborca/conf
```
```text
sudo cp 000002__JP_orca_weborca-main.pem /opt/jma/weborca/conf
```
```text
sudo cp ca.crt /opt/jma/weborca/conf
```

```text
sudo chown orca:orca /opt/jma/weborca/conf/000002__JP_orca_weborca-main.crt
```
```text
sudo chown orca:orca /opt/jma/weborca/conf/000002__JP_orca_weborca-main.pem
```
```text
sudo chown orca:orca /opt/jma/weborca/conf/ca.crt
```

```text
sudo chmod 400 /opt/jma/weborca/conf/000002__JP_orca_weborca-main.crt
```
```text
sudo chmod 400 /opt/jma/weborca/conf/000002__JP_orca_weborca-main.pem
```
```text
sudo chmod 400 /opt/jma/weborca/conf/ca.crt
```

```text
cd /opt/jma/weborca/conf && ll
```

<br>SSL有効化
```text
sudo vi /opt/jma/weborca/conf/jma-receipt.conf
```
```text
#add
SERVER_CRT=/opt/jma/weborca/conf/000002__JP_orca_weborca-main.crt
SERVER_PEM=/opt/jma/weborca/conf/000002__JP_orca_weborca-main.pem
CA_CRT=/opt/jma/weborca/conf/ca.crt
```

```text
sudo systemctl restart jma-receipt-weborca.service  
```

<br>クライアント証明書発行
```text
cd && orca-catool issue_client_cert -c client1
```
```text
cd && orca-catool issue_client_cert -c client2
```

<br>インポート
```text
cp ./certs/000003__JP_orca_client1.zip ~/デスクトップ/
```
```text
unzip ~/デスクトップ/000003__JP_orca_client1.zip -d ~/デスクトップ
```
```text
cd ~/デスクトップ/000003__JP_orca_client1/ && cat 000003__JP_orca_client1.pass && cd
```
```text
chrome://certificate-manager/clientcerts
```
```text
ユーザの証明書 → Linuxからインポートした証明書を表示する → インポート → p12<br>
ローカル証明書 → 自分でインストール → 信頼できる証明書 → インストール → ca.crt
```
```text
https://192.168.151.45:8000/?scale_mode=percent
☆ → フォルダ その他のブックマーク → フォルダ ブックマークバー → WebORCA_SSL → 完了
```

<br>オン資
```text
sudo mkdir -p /usr/local/share/onshi/certs
```
```text
sudo cp -p -r ~/デスクトップ/000003__JP_orca_client1/ /usr/local/share/onshi/certs
```
```text
cd /usr/local/share/onshi/certs && cat ./000003__JP_orca_client1/000003__JP_orca_client1.pass && cd
```

<br>設定ファイル
```text
sudo vi /etc/push-exchanger/push-exchanger.yml
```
```text
---
:ws_server:      wss://192.168.151.45:8000/ws
:api_user:       ormaster
:api_key:        oqs1301!Medical
:api_server:     192.168.151.45
:api_port:       8000
:use_ssl:        true
:ca_cert:        /usr/local/share/onshi/certs/000003__JP_orca_client1/ca.crt
:cert:           /usr/local/share/onshi/certs/000003__JP_orca_client1/000003__JP_orca_client1.crt
:cert_key:       /usr/local/share/onshi/certs/000003__JP_orca_client1/000003__JP_orca_client1.pem
:passphrase:     DLVLLuWtAgLbdREM
:use_weborca:    true
:log_file:       /var/log/push-exchanger/push-exchanger.log
:log_level:      debug
:plugin_load_path:
  - /usr/lib/push-exchanger/plugin
  - /usr/local/lib/push-exchanger/plugin
```
```text
sudo vi /etc/push-exchanger/claim.yml
```
```text
---
#:xml_log_dir:   /var/tmp/claim_xml
#:xml_log_limit: 100
#:servers:
#  - :name: karte1
#    :host: localhost
#    :port: 11111
#    :encoding: UTF-8
#    :event: [accept,account]
```
```text
sudo vi /etc/onshi-shell/onshi-shell.yml
```
```text
---
:api_user:        ormaster
:api_key:         oqs1301!Medical
:api_server:      192.168.151.45
:api_port:        8000
:use_ssl:        true
:ca_cert:        /usr/local/share/onshi/certs/000003__JP_orca_client1/ca.crt
:cert:           /usr/local/share/onshi/certs/000003__JP_orca_client1/000003__JP_orca_client1.crt
:cert_key:       /usr/local/share/onshi/certs/000003__JP_orca_client1/000003__JP_orca_client1.pem
:passphrase:     DLVLLuWtAgLbdREM
:log_file:        /var/log/onshi-tools/onshi-shell.log
:log_level:       debug
:req_dir:         /mnt/onshi/req
:req_password:
:xml_log_dir:     /mnt/onshi/bak

:use_weborca:     true

#照会番号一括登録 → 手動
:ref_dir:         /mnt/onshi/ref 

#照会番号一括登録 → 自動（記述無し）
#:ref_dir:
```
```text
sudo vi /etc/onshi-receiver/onshi-receiver.yml
```
```text
---
:api_user:       ormaster
:api_key:        oqs1301!Medical
:api_server:     192.168.151.45
:api_port:       8000
:use_ssl:        true
:ca_cert:        /usr/local/share/onshi/certs/000003__JP_orca_client1/ca.crt
:cert:           /usr/local/share/onshi/certs/000003__JP_orca_client1/000003__JP_orca_client1.crt
:cert_key:       /usr/local/share/onshi/certs/000003__JP_orca_client1/000003__JP_orca_client1.pem
:passphrase:     DLVLLuWtAgLbdREM
:log_file:        /var/log/onshi-tools/onshi-receiver.log
:log_level:       debug
:onshi_shell_dir: /usr/lib/onshi-shell
:face_dir:        /mnt/onshi/face
:req_dir:         /mnt/onshi/req
:res_dir:         /mnt/onshi/res
:req_password:
:pdf_dir:         /mnt/onshi/pdf
:pdf_day_limit:   5
:xml_log_dir:     /mnt/onshi/bak
:res_day_limit:   3
:req_day_limit:   2
:retry_limit:     5
:temp_dir:        /tmp/onshi-work
:use_weborca:     true
:ruby:            /opt/onshi-tools/bin/ruby
:alm_dir:         
```

<br>確認
```text
df && echo "---------------------------------------------" && sudo mount -a && df
```
```text
sudo systemctl restart push-exchanger.service && sudo systemctl status push-exchanger.service
```
```text
sudo systemctl restart onshi-receiver.service && sudo systemctl status onshi-receiver.service
```
```text
sudo reboot
```


<br><br>README
Ubuntu 22.04／現行WebORCA向け整理版
```text
======================================================================
0. このREADMEについて
======================================================================

orca-catool は、ORCAで利用する認証局（CA）を運用するためのツールです。

元のREADMEには古いバージョンを前提とした catool.rb、ruby catool.rb、
./catool.rb、catool.rb list_certs など、現在のWebORCAオンプレ版とは
異なる実行方法・コマンド名が記載されています。

この資料では元READMEの内容を残し、誤植を修正したうえで、Ubuntu 22.04／
現行WebORCAとの差異を「現行注記」として記載します。

【現行WebORCAで特に重要な点】

対象OS            ：Ubuntu 22.04以降
パッケージ         ：orca-catool
実行コマンド       ：orca-catool
設定ファイル       ：$HOME/.orca_catool/config.yml
証明書出力先       ：$HOME/certs/
主なサブコマンド   ：issue_server_cert
                     issue_client_cert
                     export_cert
                     revoke_cert
                     issue_crl
                     list_cert

元README中の catool.rb は、orca-catool の旧来の実装・実行形態として
読みます。

======================================================================
1. 概要
======================================================================

orca-catoolは、クラウド版ORCAで利用する認証局を運用するためのツールです。

機能：
・各種証明書の発行
・発行済証明書の取得
・証明書の破棄（失効）
・CRLの発行
・発行済証明書のリスト表示

【現行注記】
現在はWebORCAオンプレ版のSSLクライアント認証でも使用されます。認証局の
作成、サーバ／クライアント証明書の発行、証明書の取得・失効、CRL発行を
行う認証局管理ツールと理解すると分かりやすくなります。

======================================================================
2. 動作環境
======================================================================

元README：
・Ubuntu（Linux全般）
・Ruby 1.9.3以降

【現行注記】
「Ruby 1.9.3以降」は旧実装の要件です。現在のWebORCAオンプレ版では、
Ubuntu 22.04以降で公式パッケージを導入します。

sudo apt update
sudo apt-get install orca-catool

実行：
orca-catool

旧形式 ruby catool.rb ... を通常の操作方法として覚える必要はありません。

======================================================================
3. 設定および設定ファイル
======================================================================

元READMEでは、catool.rbのディレクトリにあるYAML形式の config.yml を
編集すると説明されています。

3.1 設定ファイルの内容
----------------------------------------------------------------------

---
:ca_conf:
  :cert_validity: 36500
  :crl_extensions:
  - - authorityKeyIdentifier
    - keyid:always
  :password: ca_key_password
  :cert_extensions:
  - - basicConstraints
    - critical, CA:TRUE, pathlen:0
  - - subjectKeyIdentifier
    - hash
  - - authorityKeyIdentifier
    - ''
  - - keyUsage
    - critical, keyCertSign, cRLSign
  - - extendedKeyUsage
    - ''
  - - certificatePolicies
    - ''
  - - subjectAltName
    - ''
  - - issuerAltName
    - ''
  - - crlDistributionPoints
    - ''
  - - authorityInfoAccess
    - ''
  - - nsComment
    - ''
  - - nsCertType
    - ''
  :crl_validity: 365
  :key_length: 4096
  :subject:
  - - C
    - JP
  - - O
    - orca
  - - CN
    - ca
  :name: orca_ca
  :digest_algorithm: SHA256
  :key_algorithm: RSA
:client_cert_validity: 3650
:server_cert_validity: 3650

3.2 設定すべき項目
----------------------------------------------------------------------

:ca_conf => :subject
  CAのSubject。例は C=JP、O=orca、CN=ca。

:ca_conf => :crl_validity
  CRLの有効期限日数。例は365日。

:client_cert_validity
  クライアント証明書の有効期限日数。例は3650日。

:server_cert_validity
  サーバ証明書の有効期限日数。例は3650日。

:ca_conf => :cert_validity
  CA証明書の有効期限日数。設定項目はありますが、旧実装ではコマンド中で
  2037年12月31日までの日数が自動設定されると説明されています。

【現行注記】
現行公式手順では、サーバ／クライアント証明書の初期有効期間は3650日
（約10年）です。変更先は $HOME/.orca_catool/config.yml です。

:server_cert_validity: 3650
:client_cert_validity: 3650

macOSへインポートする場合は、公式資料の注意書きに従い、両方を365日
（1年）に変更します。

3.3 現行の設定ファイルの場所
----------------------------------------------------------------------

元README       ：catool.rbのディレクトリ/config.yml
現行WebORCA    ：$HOME/.orca_catool/config.yml
ユーザーorca例 ：/home/orca/.orca_catool/config.yml

初回表示例：
config file(/home/$USER/.orca_catool/config.yml) does not exist.

initialize ca?
y or n>

======================================================================
4. 発行する証明書
======================================================================

元READMEでは以下の7種類を発行すると説明しています。

1）サーバ証明書（Webサーバ、DBサーバ）
   /C=JP/O=orca/CN=<FQDN>

2）ベンダー証明書
   /C=JP/O=vendor<VendorID>/CN=<LoginName=email address>

3）システム管理者証明書
   /C=JP/O=admin/CN=<email address>

4）日レセクライアント証明書
   /C=JP/O=tenant<TenantID>/CN=client<SerialNo>

5）日レセAPI証明書
   /C=JP/O=tenant<TenantID>/CN=client<SerialNo>

6）DBクライアント証明書
   /C=JP/O=tenant<TenantID>/CN=db<SerialNo>

7）DBバックアップ証明書
   /C=JP/O=tenant<TenantID>/CN=backup<SerialNo>

【現行注記】
WebORCAオンプレ版のSSLクライアント認証手順で主に説明されるのは、
サーバ証明書とクライアント証明書です。上記7分類は旧READMEの内容として
残します。

======================================================================
5. コマンドの実行／初回処理
======================================================================

元README：
$ catool.rb <サブコマンド> <コマンドパラメータ...>

$ ./catool.rb
specify subcommand

issue_server_cert
issue_client_cert
export_cert
revoke_cert
issue_crl
list_cert

現行：
orca-catool <サブコマンド> <コマンドパラメータ...>

初回実行時にCA証明書の発行と証明書ストアの作成を行います。元READMEでは
certsディレクトリに、CA証明書、CA秘密鍵、クライアント証明書、クライアント
秘密鍵、内部証明書破棄リスト、その他の認証局運用情報が保存されます。
証明書ストア以下をバックアップしておけばCAの再開が可能です。

【現行注記】
初回の initialize ca? に y と答えて初期化します。発行されたzipファイルは
$HOME/certs/ に出力されます。CA秘密鍵等は継続運用に不可欠なため、認証局
データのバックアップは現在も重要です。

======================================================================
6. サーバ証明書の発行
======================================================================

使用コマンド：issue_server_cert

元READMEの実行例：
$ ruby catool.rb issue_server_cert
specify cn

Usage: catool [options]
    -c, --cn=VAL                     common name
    -i, --ipaddr                     ip address
    -o, --outdir=VAL                 output dir

$ ruby catool.rb issue_server_cert -c test.example.com -o /tmp/certs
exported to /tmp/certs

$ ruby catool.rb issue_server_cert -i 192.168.1.1 -c test.example.com -o /tmp/certs
exported to /tmp/certs

発行した証明書ごとに、証明書、秘密鍵、CA証明書等をまとめたzipファイルを
-oで指定したディレクトリに出力します。

ファイル名：(serial)_(subject).zip

zip内：
(serial)_(subject)/(serial)_(subject).crt      証明書
(serial)_(subject)/(serial)_(subject).enc.pem  暗号化した秘密鍵
(serial)_(subject)/(serial)_(subject).p12      PKCS#12ファイル
(serial)_(subject)/(serial)_(subject).pass     暗号化秘密鍵、PKCS#12のパスフレーズ
(serial)_(subject)/(serial)_(subject).pem      暗号化していない秘密鍵
(serial)_(subject)/ca.crt                      CA証明書

現行例：
orca-catool issue_server_cert -c weborca-server
orca-catool issue_server_cert -i 192.168.1.100
orca-catool issue_server_cert -i 192.168.1.100 -c weborca-server

出力例：
$HOME/certs/000002__JP_orca_192.168.1.100.zip

展開例：
000002__JP_orca_192.168.1.100/
├─ 000002__JP_orca_192.168.1.100.crt
├─ 000002__JP_orca_192.168.1.100.enc.pem
├─ 000002__JP_orca_192.168.1.100.p12
├─ 000002__JP_orca_192.168.1.100.pass
├─ 000002__JP_orca_192.168.1.100.pem
└─ ca.crt

======================================================================
7. クライアント用証明書の発行
======================================================================

$ ruby catool.rb issue_client_cert
specify id

Usage: catool [options]
    -c, --cn=VAL                     common name
    -d, --description=VAL            description
    -o, --outdir=VAL                 output dir

$ ruby catool.rb issue_client_cert -c client1 -d test -o /tmp/certs
exported to /tmp/certs

サーバ証明書と同様に証明書関連をまとめたzipファイルを出力します。

【表記上の注意】
旧READMEの出力は specify id ですが、オプションは -c, --cn=VAL であり、
idとcnが不統一です。実行結果の文字列として内容を残しています。

現行例：
orca-catool issue_client_cert -c user1

-cには利用者を識別できる英数字のCommon Nameを指定します。WebORCAの
ログインユーザー名そのものを意味するわけではありません。
出力例：$HOME/certs/000003__JP_orca_user1.zip

======================================================================
8. 発行済証明書の取得
======================================================================

$ ruby catool.rb export_cert
specify serial

Usage: catool [options]
    -s, --serial=VAL                 serial no string 1,2,3-7
    -o, --outdir=VAL                 output dir

$ ruby catool.rb export_cert -s 1,2,3-7 -o /tmp/certs
exported to /tmp/certs

【誤植修正】
旧：「-sオプションでシリアルナンバーを文字列を指定します。」
正：「-sオプションでシリアルナンバーを文字列で指定します。」

コンマで複数（1,2,3）、ハイフンで範囲（3-7）、両方（1,2,3-7）を指定
できます。証明書は同じ形式のzipファイルとして-oの出力先に出力されます。

現行表記：
orca-catool export_cert -s 1,2,3-7 -o /tmp/certs

======================================================================
9. 証明書の破棄（失効）
======================================================================

revokeはPKI用語では「証明書の失効」です。

$ ruby catool.rb revoke_cert
specify serial

Usage: catool [options]
    -s, --serial=VAL                 serial no

-sに対象のシリアル番号を指定します。yで失効、y以外でキャンセルします。

$ ./catool.rb revoke_cert -s 2
serial: 2
subject: /C=JP/O=test1/CN=hoge1
not_before: 2016-01-13 01:05:33 UTC
not_after: 2017-01-12 01:05:33 UTC
profile: ssl-client
revoked: false
revoked_at:
description: desc

really revoke?(y or n):y
revoked

現行表記：orca-catool revoke_cert -s 2

======================================================================
10. CRLの発行
======================================================================

CRL（Certificate Revocation List）は証明書失効リストです。旧READMEでは
証明書破棄リストと表現されています。

$ ruby catool.rb issue_crl
specify filename

Usage: catool [options]
    -f, --filename=VAL               output filename

$ ruby catool.rb issue_crl -f /tmp/crl.pem
issued and exported to /tmp/crl.pem

-fで指定したファイル名でPEM形式のCRLを作成します。
現行表記：orca-catool issue_crl -f /tmp/crl.pem

======================================================================
11. 発行済証明書のリスト表示
======================================================================

【重要な表記不一致】
README前半：list_cert（単数）
README後半：list_certs（複数）
現行公式   ：list_cert（単数）

現行コマンド名は list_cert を基準にします。以下は内容保持のため旧READMEの
list_certs表記を残します。

基本形式：
$ catool.rb list_certs <subcommand> <subcommand_args...>

11.1 すべての発行済証明書
----------------------------------------------------------------------

引数なしですべてをCSV表示します。

【誤植修正後の形式】
<serial>,<subject>,<not_before(有効期間開始日時)>,<not_after(有効期間終了日時)>,<破棄フラグ true=破棄, false=有効>,<破棄日時>,<プロファイル>,<説明>

$ catool.rb list_certs
2,/C=JP/O=test1/CN=hoge1,2016-01-13 01:05:33 UTC,2017-01-12 01:05:33 UTC,true,2016-01-13 16:53:38 +0900,ssl-client,desc
3,/C=JP/O=test1/CN=hoge2,2016-01-13 01:05:33 UTC,2017-01-12 01:05:33 UTC,false,,ssl-client,desc
4,/C=JP/O=test2/CN=moge1,2016-01-13 01:05:36 UTC,2017-01-12 01:05:36 UTC,false,,ssl-client,desc
5,/C=JP/O=test2/CN=moge2,2016-01-13 01:05:37 UTC,2017-01-12 01:05:37 UTC,false,,ssl-client,desc
6,/C=JP/O=test3/CN=mage1,2016-01-13 01:05:38 UTC,2017-01-12 01:05:38 UTC,false,,ssl-client,desc
7,/C=JP/O=test3/CN=mage2,2016-01-13 01:05:39 UTC,2017-01-12 01:05:39 UTC,false,,ssl-client,desc

11.2 有効な証明書
----------------------------------------------------------------------
有効期限切れ・失効済みを除いて表示します。
$ catool.rb list_certs enable

11.3 期限切れ証明書
----------------------------------------------------------------------
現在有効・失効済みを除き、期限切れを表示します。
$ catool.rb list_certs expired

11.4 破棄（失効）済み証明書
----------------------------------------------------------------------
$ catool.rb list_certs revoked

11.5 指定期間に有効期限を迎える証明書
----------------------------------------------------------------------
$ catool.rb list_certs will_expire "2016-01-01 00:00:00 +9:00" "2016-12-31 23:59:59 +9:00"
$ catool.rb list_certs will_expire now "2016-12-31 23:59:59 +9:00"

11.6 Subjectに指定文字列を含む証明書
----------------------------------------------------------------------
$ catool.rb list_certs subject "/C=JP/O=org/CN=name"
$ catool.rb list_certs subject "O=org"

11.7 指定シリアル番号の証明書
----------------------------------------------------------------------
$ catool.rb list_certs serial 1,2,3-10

11.8 descriptionに指定文字列を含む証明書
----------------------------------------------------------------------
$ catool.rb list_certs description テスト医院

======================================================================
12. ログファイル
======================================================================

元READMEでは log/ca.log にRubyのLoggerクラスでログを作成し、月ごとに
ローテートすると説明されています。

# Logfile created on 2016-01-13 10:05:13 +0900 by logger.rb/31641
I, [2016-01-13T10:05:32.940974 #25649]  INFO -- : == issue_certs
I, [2016-01-13T10:05:33.276352 #25649]  INFO -- : issue_cert: {:subject=>"/C=JP/O=test1/CN=hoge1"
, :profile=>"ssl-client", :description=>"desc", :revoked=>"false", :revoked_at=>"", :domain=>"hog
e1", :serial=>"2", :not_before=>"2016-01-13 01:05:33 UTC", :not_after=>"2017-01-12 01:05:33 UTC"}

I, [2016-01-13T10:05:33.691527 #25649]  INFO -- : issue_cert: {:subject=>"/C=JP/O=test1/CN=hoge2"
, :profile=>"ssl-client", :description=>"desc", :revoked=>"false", :revoked_at=>"", :domain=>"hog
e2", :serial=>"3", :not_before=>"2016-01-13 01:05:33 UTC", :not_after=>"2017-01-12 01:05:33 UTC"}

I, [2016-01-13T10:05:36.332698 #25649]  INFO -- : issue_cert: {:subject=>"/C=JP/O=test2/CN=moge1"
, :profile=>"ssl-client", :description=>"desc", :revoked=>"false", :revoked_at=>"", :domain=>"mog
e1", :serial=>"4", :not_before=>"2016-01-13 01:05:36 UTC", :not_after=>"2017-01-12 01:05:36 UTC"}

I, [2016-01-13T10:05:37.306986 #25649]  INFO -- : issue_cert: {:subject=>"/C=JP/O=test2/CN=moge2"
, :profile=>"ssl-client", :description=>"desc", :revoked=>"false", :revoked_at=>"", :domain=>"mog
e2", :serial=>"5", :not_before=>"2016-01-13 01:05:37 UTC", :not_after=>"2017-01-12 01:05:37 UTC"}

I, [2016-01-13T10:05:38.863545 #25649]  INFO -- : issue_cert: {:subject=>"/C=JP/O=test3/CN=mage1"
, :profile=>"ssl-client", :description=>"desc", :revoked=>"false", :revoked_at=>"", :domain=>"mag
e1", :serial=>"6", :not_before=>"2016-01-13 01:05:38 UTC", :not_after=>"2017-01-12 01:05:38 UTC"}

I, [2016-01-13T10:05:39.045420 #25649]  INFO -- : issue_cert: {:subject=>"/C=JP/O=test3/CN=mage2"
, :profile=>"ssl-client", :description=>"desc", :revoked=>"false", :revoked_at=>"", :domain=>"mag
e2", :serial=>"7", :not_before=>"2016-01-13 01:05:39 UTC", :not_after=>"2017-01-12 01:05:39 UTC"}

I, [2016-01-13T10:05:39.400205 #25649]  INFO -- : exported to /home/orca/work/orca-ca/orca-ca/out
I, [2016-01-13T10:33:25.016023 #25807]  INFO -- : == list_certs []

【ログの注意】
domainの hog＋改行＋e1 等は元READMEの表示上の折り返しです。本来は
hoge1、hoge2、moge1、moge2、mage1、mage2 と読むのが自然です。掲載内容を
失わないよう、ログ本体では元の改行状態を残しています。

======================================================================
13. 現行Ubuntu 22.04／WebORCAオンプレ版の基本的な流れ
======================================================================

1）orca-catoolをインストール
2）orca-catoolを初回起動
3）認証局（CA）を初期化
4）サーバ証明書を発行
5）クライアント証明書を発行
6）WebORCAサーバへ証明書を設定
7）クライアントへ証明書を設定
8）HTTPS＋クライアント証明書認証で接続

インストール：
sudo apt update
sudo apt-get install orca-catool

初回起動：
orca-catool

設定ファイル：
$HOME/.orca_catool/config.yml

サーバ証明書：
orca-catool issue_server_cert -c weborca-server
orca-catool issue_server_cert -i 192.168.1.100
orca-catool issue_server_cert -i 192.168.1.100 -c weborca-server

クライアント証明書：
orca-catool issue_client_cert -c user1

出力先：
$HOME/certs/

======================================================================
14. 旧READMEから現行仕様への読み替え表
======================================================================

旧README                              現行の基本
----------------------------------------------------------------------
catool.rb／ruby catool.rb             orca-catool
catool.rbのディレクトリ/config.yml    $HOME/.orca_catool/config.yml
list_certs                            list_cert（現行公式表示）
証明書の破棄                         証明書の失効
zipfile                               zipファイル
Ruby 1.9.3以降                        旧実装の記述

======================================================================
15. まとめ
======================================================================

現行環境でまず覚える内容：

コマンド       ：orca-catool
設定ファイル   ：$HOME/.orca_catool/config.yml
証明書出力先   ：$HOME/certs/

issue_server_cert   サーバ証明書の発行
issue_client_cert   クライアント証明書の発行
export_cert         発行済証明書の取得
revoke_cert         証明書の失効
issue_crl           CRLの発行
list_cert           発行済証明書の確認

旧READMEの詳細情報は保持しつつ、実際のUbuntu 22.04／現行WebORCAでは、
orca-catool、$HOME/.orca_catool/config.yml、list_cert（単数形）を基準に
読み替えます。

======================================================================
公式情報
======================================================================

ORCA Project：SSLクライアント認証の利用（WebORCAオンプレ版）
https://www.orca.med.or.jp/receipt/users/use/glserver_ssl_client_verification4.html

ORCA Project：日医標準レセプトソフト パッケージ一覧
https://www.orca.med.or.jp/receipt/users/download/packages_list.html

注：現行情報は2026年8月時点の公式資料を基準にしています。
```