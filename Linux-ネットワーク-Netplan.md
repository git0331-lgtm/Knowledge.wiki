<pre>
ネットワーク設定の抽象化レンダラー
Netplanは専用フロントエンドではない
NetworkManager or systemd-networkdを共通のYAML形式で設定するための抽象化・変換レイヤー
</pre>

<pre>
★レンダラー指定（※1）
/etc/netplan/01-network-manager-all.yaml

（※1）
Netplanが「実際のネットワーク設定をどのバックエンドに任せるか」を指定するもの
render は「描画する」「具体的な形にする」という意味
実際に使えるバックエンド向け設定へ変換・反映
</pre>
[01-network-manager-all.yaml](https://github.com/user-attachments/files/31115124/01-network-manager-all.yaml)
