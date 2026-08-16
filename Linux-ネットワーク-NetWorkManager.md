<pre>
★一覧表示（接続プロファイル）（※1）
nmcli connection show （@NIC名）

★一覧表示（管理状態）
nmcli device status

★詳細表示（@NIC名）
nmcli device show（@NIC名）

★接続設定（永続的）
/etc/NetworkManager/system-connections/XXXXX.nmconnection

★接続設定（一時的・実行中のみ）
/run/NetworkManager/system-connections/XXXXX.nmconnection

★接続設定（システムやパッケージが用意）
/usr/lib/NetworkManager/system-connections/XXXXX.nmconnection

（※1）
--active
現在アクティブになっている接続プロファイルだけ表示

-f
表示する項目を指定
nmcli -f connection.id,ipv4.method,ipv4.addresses,ipv4.gateway,ipv4.dns connection show "有線接続 1"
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

---

files・mDNS・DNSなどの検索順を定義するファイル
/etc/nsswitch.conf

以下の方法で名前解決の結果を確認できる

getent ahostsv4 ubuntu.tokyo.macarne.com
getent ahostsv6 ubuntu.tokyo.macarne.com

/etc/hosts に書いた設定が通常の名前解決で有効か
getent hosts ubuntu.tokyo.macarne.com
</pre>

![NetworkManager conf](https://github.com/user-attachments/assets/84975e39-6ddb-4ffc-b570-8660ed920695)
![有線接続 1 nmconnection](https://github.com/user-attachments/assets/90882406-ae6d-4efd-96b7-3996076c2b23)
