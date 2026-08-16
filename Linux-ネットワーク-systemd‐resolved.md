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

1.アプリケーションがgetent、ping、sshを実行し、glibcの公開関数でNSSを呼び出し
2.NSSは/etc/nsswitch.confを基に、どの情報源・　NSSサービス名（プラグインの識別名・登録名）へ処理を渡すか決定

ex.
/etc/nsswitch.conに書くNSSサービス名 resolve
モジュールの実体である共有ライブラリ   libnss_resolve.so.2

lib
→ ライブラリ

.so
→ Shared Object、共有ライブラリ

.2
→ NSSモジュールのインターフェース／ABIバージョン

★nss-dns
/etc/nsswitch.conf

hosts:          files mdns4_minimal [NOTFOUND=return] dns

files           　　　　　　　　　　  → /etc/hosts
mdns4_minimal [NOTFOUND=return]     → mDNS（※1） + 結果状態がNOTFOUNDなら検索終了（※2）
dns                                 → libnss_dns.so.2 → /etc/resolv.conf → 127.0.0.53 → systemd-resolved
resolve                             → libnss_resolve.so.2 → AF_UNIXソケット（/run/systemd/resolve/io.systemd.Resolve）→ systemd-resolved

（※1）
mDNS（Multicast DNS）

通常のユニキャストDNSサーバーを使わず、同一リンク内へマルチキャストで問い合わせる名前解決方式
実際のmDNS通信やキャッシュには通常 avahi-daemon が利用
一般的な対象 → host.local

（※2）
SUCCESS  → 見つかった
NOTFOUND → 情報源は利用できたが、該当項目が見つからなかった
UNAVAIL  → 情報源・サービスが利用できない
TRYAGAIN → 一時的に利用できない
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