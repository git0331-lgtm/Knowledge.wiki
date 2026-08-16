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
名前解決を「どの情報源に聞くか」振り分ける案内係
NSSモジュールへ処理を振り分ける仕組み

Linux上のアプリケーションがの情報源をどの順番で調べるか決定
ホスト名・ユーザー名・グループ名・サービス名・ネットワーク名など

常駐デーモンではない
DNS専用ではない

1.アプリケーションがglibcの公開関数でNSSを呼び出し
2.NSSは/etc/nsswitch.confを基に、どの情報源・　NSSサービス名（プラグインの識別名・登録名）へ処理を渡すか決定

ex.
設定上の指定名     　　　　　　　resolve
プラグインの識別名・登録名       nss-resolve
実際のファイル     　　　　　　　libnss_resolve.so.2

lib
→ ライブラリ

nss_resolve
→ NSSのresolve用実装

.so
→ Shared Object、共有ライブラリ

.2
→ NSSモジュールのインターフェース／ABIバージョン

★nss-dns
/etc/nsswitch.conf

hosts:          files mdns4_minimal [NOTFOUND=return] dns

files             → /etc/hosts を見る
mdns4_minimal     → mDNSを使う（※1）
[NOTFOUND=return] → 条件によってここで検索を打ち切る
dns               → nss-dns → libnss_dns.so.2 → /etc/resolv.conf → 127.0.0.53 → systemd-resolved
resolve           → nss-resolve → libnss_resolve.so.2 → 127.0.0.53 → systemd-resolved

（※1）
mDNS（Multicast DNS）
通常のDNSサーバを使わず、同一LAN内の端末同士で名前解決する仕組み
</pre>

<pre>
★DNSスタブ
スタブ（stub）とは、本体そのものではなく、窓口・代理役として最低限の機能を持つもの
DNSスタブ = アプリケーションからDNS問い合わせを受け付けて、本当のDNSサーバへ取り次ぐ窓口

★Link DNS・Global DNS
google.comが特定のrouting domainに一致しない場合（※1）
enp0s3がDefaultRoute=yesなら両方が問い合わせ対象

192.168.150.1  ← Link DNS
8.8.8.8        ← Global DNS

（※1）
優先度は一致度で決まる
最も長く一致するrouting domainを持つリンクを優先してDNS問い合わせをルーティング
</pre>