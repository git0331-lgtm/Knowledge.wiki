<pre>
実際にDNS問い合わせ・キャッシュ・リンク別振り分けを行うサービス
Link DNSはNetwrokManager・systemd-networkdから渡される
</pre>

<pre>
★状態確認
resolvectl status （@NIC名）

NetworkManager・systemd-networkd・ifupdownなどから渡されたLink DNS
それらがsystemd-resolved側へ渡ったか確認

NetworkManager・systemd-networkdなどから渡されたLink DNS
/etc/systemd/resolved.conf のGlobal DNS
resolvectlで一時的に設定されたDNS
Fallback DNS

★参照元確認
systemd-resolve -status | head -n 3

※DHCPの場合
※dhclientコマンドを利用する場合
※DHCPサーバから受信したDNS参照するようになるため、この限りではない

★名前解決
resolvectl query google.com

※nss不使用
※ReadEtcHosts=yesになっているので、/etc/hostsを参照

★名前解決
getent ahostsv4 google.com
getent ahostsv6 google.com
getent hosts google.com

※nssを使用
※/etc/systemd/resolved.confを参照
</pre>

<pre>
★Global DNS
/etc/systemd/resolved.conf

systemd-resolved自身のGlobal DNS設定

★FallbackDNS
/etc/systemd/resolved.conf

systemd-resolved自身のFallbackDNS設定
DNS情報が一切ない場合の最終手段

最後に追加で問い合わせる「予備DNS」ではない
設定済みDNSで名前解決に失敗したときには使用しない
</pre>

<pre>
★NSS（Name Service Switch）
名前サービス情報を「どの情報源から、どの順番で取得するか」振り分けるglibcの仕組み
NSSサービス／NSSモジュールへ処理を振り分ける案内係

対象となる情報の例：
・ホスト名とIPアドレス
・ユーザー名とUID
・グループ名とGID
・ネットワークサービス名とポート番号
  例：ssh → 22/tcp
・ネットワーク名
など

※ systemdの常駐デーモンではない
※ DNS専用の仕組みではない
※ NSSを利用しないアプリケーションも存在する

★処理の流れ
1. ユーザーがgetent・ping・sshなどのプログラムを実行
2. プログラムがホスト名解決を必要とした場合、getaddrinfo()などのglibc公開関数を呼び出す
3. glibc内部のNSS機構が/etc/nsswitch.confを確認
4. /etc/nsswitch.confから今回の問い合わせに合致するデータべース名の行から指定された順番でNSSサービスを呼び出す

機能・manページ上の名称
→ nss-resolve

/etc/nsswitch.confに書くNSSサービス名
→ resolve

モジュールの実体である共有ライブラリ
→ libnss_resolve.so.2

lib
→ ライブラリ

.so
→ Shared Object・共有ライブラリ

.2
→ 共有ライブラリのABIメジャー番号・SONAMEに含まれる互換性の世代番号

★設定例（hosts）
/etc/nsswitch.conf

hosts:          files mdns4_minimal [NOTFOUND=return] dns

hosts:
→ データべース名

files
→ /etc/hosts

mdns4_minimal [NOTFOUND=return]
→ mDNS（※1）+ 結果状態がNOTFOUNDなら検索終了（※2）

dns
→ dns（NSSサービス名）→ libnss_dns.so.2 → /etc/resolv.conf → 127.0.0.53 → systemd-resolved

resolve
→ resolve（NSSサービス名）→ libnss_resolve.so.2 → AF_UNIXソケット（/run/systemd/resolve/io.systemd.Resolve）→ systemd-resolved

（※1）
mDNS（Multicast DNS）

通常のユニキャストDNSサーバーを使わず、同一リンク内へマルチキャストで問い合わせる名前解決方式
実際のmDNS通信やキャッシュには通常 avahi-daemon が利用
一般的な対象 → host.local

（※2）
SUCCESS
→ 該当情報が見つかった

NOTFOUND
→ 情報源は利用できたが、該当項目が見つからなかった

UNAVAIL
→ 情報源またはNSSサービスを利用できなかった

TRYAGAIN
→ 一時的な問題のため、現在は結果を取得できなかった

★設定例（その他）
passwdデータベース ＋ files
→ /etc/passwd

groupデータベース ＋ files
→ /etc/group

hostsデータベース ＋ files
→ /etc/hosts

servicesデータベース ＋ files
→ /etc/services

libnss_files.so.2
├─ hosts用の検索機能
├─ passwd用の検索機能
├─ group用の検索機能
├─ services用の検索機能
└─ その他

モジュール内関数の命名規則
_nss_サービス名_処理名
</pre>

<pre>
★Link DNS・Global DNS

前提：

Link enp0s3
・DNS Server: 192.168.150.1
・DefaultRoute: yes

Global
・DNS Server: 8.8.8.8


google.comが、
リンク単位・グローバルのどの検索／routing domainにも
一致しない場合：

192.168.150.1
→ enp0s3のLink DNS

8.8.8.8
→ Global DNS

両方のDNSスコープが問い合わせ対象となり、
この例では両DNSへ並行して問い合わせる。


（※1）DNSルーティングの選択

問い合わせ名が検索／routing domainに一致する場合、
一致するものの中から、ドメインラベル数が最も多い
最長サフィックス一致を選択する。

例：

問い合わせ名：
mail.google.com

routing domain：
~com
~google.com
~mail.google.com

最長一致：
~mail.google.com


同じ最長一致ドメインを複数リンクまたはGlobal設定が
持つ場合、それらのDNSスコープへ並行して問い合わせる。


どの検索／routing domainにも一致しない場合：

・DefaultRoute=yesのリンクDNS
・Global DNS

が問い合わせ対象となる。


注意：

~. はすべてのDNS名に一致するrouting-only domain。

~.が設定されている場合は、
「どのrouting domainにも一致しない場合」には該当せず、
~.に関連付けられたDNSが問い合わせ対象となる。
</pre>

<pre>
★DNSスタブ
アプリケーションからDNS問い合わせを受け付けて、本当のDNSサーバへ取り次ぐ窓口
スタブ（stub）とは、本体そのものではなく、窓口・代理役として最低限の機能を持つもの
</pre>