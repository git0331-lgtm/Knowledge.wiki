<pre>
実際にDNS問い合わせ・キャッシュ・リンク別振り分けを行うサービス
リンク単位のDNSサーバー情報はNetwrokManager・systemd-networkdから渡される
</pre>

<pre>
★状態確認
resolvectl status （@NIC名）

NetworkManager・systemd-networkd・ifupdownなどから渡されたリンク単位のDNS
それらがsystemd-resolved側へ渡ったか確認

NetworkManager・systemd-networkdなどから渡されたリンク単位のDNS
/etc/systemd/resolved.conf のGlobal DNS
resolvectlで一時的に設定されたDNS
Fallback DNS

★名前解決
resolvectl query google.com

※nss不使用だが、/etc/hostsを読む
※ReadEtcHosts=yesになっているため

★名前解決
getent ahostsv4 google.com
getent ahostsv6 google.com
getent hosts google.com

※nssを使用

</pre>

<pre>
★Global DNS
/etc/systemd/resolved.conf

systemd-resolved自身のGlobal DNS設定

★FallbackDNS
/etc/systemd/resolved.conf

systemd-resolved自身のFallbackDNS設定
DNS情報が一切ない場合の最終手段

設定済みDNSで名前解決に失敗したときに、
最後に追加で問い合わせる「予備DNS」ではない
</pre>

<pre>
★NSS（Name Service Switch）
名前解決を「どの情報源に聞くか」振り分ける案内係
NSSモジュールへ処理を振り分ける仕組み

Linux上のアプリケーションがの情報源をどの順番で調べるか決定
ホスト名・ユーザー名・グループ名・サービス名・ネットワーク名など

NSSは常駐デーモンではない
glibc内の名前情報検索フレームワークで、その配下に files・dns・resolve などの機能を提供するプラグインモジュールがあり

NSSはDNS専用ではない

★DNS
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

★リンク単位DNS・Global DNS
www.google.comが特定のrouting domainに一致しない場合
enp0s3がDefaultRoute=yesなら両方が問い合わせ対象（※1）

192.168.150.1  ← Link DNS
8.8.8.8        ← Global DNS

routing domainの一致度で優先度は決まる
最も長く一致するrouting domainを持つリンクを優先してDNS問い合わせをルーティング

routing domainに一致しない問い合わせ
DefaultRouteが有効なリンクのDNSとGlobal DNSの両方へ送る
</pre>