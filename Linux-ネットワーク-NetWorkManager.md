<pre>
Linux のネットワーク接続を管理するためのサービス（デーモン）
NICのIPアドレス、ゲートウェイ、DNS、接続状態などを管理するネットワーク管理サービス
</pre>

<pre>
★一覧表示（接続プロファイル）（※1）
nmcli connection show （@NIC名）

★一覧表示（管理状態）
nmcli device status

★詳細表示（@NIC名）
nmcli device show（@NIC名）

（※1）
--active
現在アクティブになっている接続プロファイルだけ表示

-f
表示する項目を指定
nmcli -f connection.id,ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.dns connection show "有線接続 1"
</pre>

<pre>
★基本設定ファイル
/etc/NetworkManager/NetworkManager.conf

★接続プロファイル（永続的）
/etc/NetworkManager/system-connections/XXXXX.nmconnection

★接続プロファイル（一時的・実行中のみ）
/run/NetworkManager/system-connections/XXXXX.nmconnection

★接続プロファイル（システムやパッケージが用意）
/usr/lib/NetworkManager/system-connections/XXXXX.nmconnection
</pre>

<pre>
★Internet到達性確認（※1）
nmcli networking connectivity

（※1）
NetworkManagerが見たネットワーク／Internet到達性の状態を5段階で表示するコマンド
grep -R -n "^\s*\(uri\|enabled\|interval\|response\)"/etc/NetworkManager /usr/lib/NetworkManager 2>/dev/null

unknown = 判定不能・未判定

none    = ネットワーク自体に接続していない

portal  = キャプティブポータル等に捕まっている
         （ホテルWi-Fiのログイン画面、認証画面、利用規約画面など）

limited = LAN等には接続している
          portalとは判定されていない
          しかしInternet到達性を確認できない

full    = Internet到達性を確認できた

---

IPv4 / IPv6ごとの結果表示はない
NetWorkManagerは設定を別設定として保持している
これは、このプロファイルで使用する設定情報である

ipv4.method
ipv4.addresses
ipv4.gateway
ipv4.dns

ipv6.method
ipv6.addresses
ipv6.gateway
ipv6.dns

---

以下の方法で区別して確認できる

ping -4 google.com
ping -6 google.com

curl -4 https://example.com
curl -6 https://example.com
</pre>