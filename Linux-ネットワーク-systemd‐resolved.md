<pre>
実際にDNS問い合わせ・キャッシュ・リンク別振り分けを行うサービス
Link DNSはNetwrokManager・systemd-networkdから渡される
</pre>

<pre>
★Link DNS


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
★確認
resolvectl status <NIC名>

NetworkManager・systemd-networkd・ifupdownなどから渡されたLink DNS
それらがsystemd-resolved側へ渡ったか確認

NetworkManager・systemd-networkdなどから渡されたLink DNS
/etc/systemd/resolved.conf のGlobal DNS
resolvectlで一時的に設定されたDNS
Fallback DNS

★名前解決
resolvectl query google.com

IPv4とIPv6を同時に実施

resolvectl -4 query ubuntu.tokyo.macarne.com
resolvectl -6 query ubuntu.tokyo.macarne.com

IPv4とIPv6を分けて実施

resolvectl query --cache=no ubuntu.tokyo.macarne.com

キャッシュ不使用

sudo resolvectl flush-caches

キャッシュ削除

★名前解決
getent hosts google.com

NSSの hosts: 行に従って名前解決できるか確認
参照 : /etc/systemd/resolved.conf

★名前解決
getent ahostsv4 google.com
getent ahostsv6 google.com

IPv4とIPv6を分けて実施

NSSの hosts: 行に従って名前解決できるか確認
参照 : /etc/systemd/resolved.conf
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
★DNS問い合わせ先スコープ選択
最長サフィックス一致（一つ）
問い合わせ対象 : 最長サフィックス一致を選択する

最長サフィックス一致（複数）
問い合わせ対象 : それらのDNSスコープ（並行問い合わせ）

一致なし
問い合わせ対象 : Link DNS（DefaultRoute=yes）・Global DNS

※routing-only domain（~.）
すべてのDNS名に一致する
</pre>

<pre>
★dns-priority
NetworkManagerの設定

ipv4.dns-priority
ipv6.dns-priority

接続プロファイル由来のDNS設定全体の優先度
DNSサーバー1台ごとの優先度ではない

数値が小さい
→ 高優先度

数値が大きい
→ 低優先度

0
→ NetworkManagerの既定値を使用（VPN 50 / その他 100）


同じrouting domainを複数プロファイルが担当する場合
→ dns-priorityが小さいプロファイルを優先

異なるrouting domainの場合
→ routing domainの最長一致が先
→ dns-priorityだけで全ドメインの問い合わせ先を決めない

負のdns-priorityが存在する場合
→ 最も小さい負の値を持つ接続由来DNSだけを使用
→ それより大きな値の接続由来DNSを除外可能

dns-priorityが同じ場合
VPN → 最も低いroute-metricのデフォルトルート接続 → その他

★同一プロファイル内の複数DNS

例：

ipv4.dns:
192.168.150.1
8.8.8.8

ipv4.dns-priority:
100

→ 2台とも同じプロファイルのDNS設定
→ 2台ともdns-priority=100として扱う
→ DNSごとに別のdns-priorityは設定しない

2台の候補順は記載順で表す

systemd-resolvedはCurrent DNS Serverを保持
毎回、必ず先頭DNSから開始するとは限らない
</pre>

<pre>
★route-metric
IPパケットをどの経路・NICへ流すかの優先度
</pre>

<pre>
★DNSスタブ
アプリケーションからDNS問い合わせを受け付けて、本当のDNSサーバへ取り次ぐ窓口
スタブ（stub）とは、本体そのものではなく、窓口・代理役として最低限の機能を持つもの
</pre>