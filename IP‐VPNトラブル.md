```charps
IP-VPNによる接続

最上位ルータ　RTX830　IPoEとPPPoEが共存している状態
LAN側　192.168.100.1　DHCPあり


症状
利用開始後しばらくでカードリーダ（Caora）画面に　接続を待っています　の表示
資格確認端末上で本番環境へのログインを確認するとログイン不可　名前解決ができない。
IPv6での通信がうまくいかないのだと想像する。


試したこと
・ルータの再起動　→　改善するケースとしないケースがある　（不明
・PPPoEとIPoE設定の共存が良くないのかもしれないのでPPPoEを消してIPoEのみとしてみたが駄目
・障害発生時に 資格確認端末にて　ipconfig /renew　することで通信ができるようになることを発見（未だ意味不明

・RTX830がTCPフォールバックに未対応、かつオン資格のDNSがedns0に対応しているという資料を発見、

　ルータに以下を設定してみる
dns server select 1 2001:a7ff:5f01::a edns=on 2001:a7ff:5f01:1::a edns=on any flets-west.jp
dns server select 10 2001:a7ff:f014:d00::53:1 edns=on 2001:a7ff:f014:d00::53:2 edns=on any base.oqs-pdl.org
dns server select 11 2001:a7ff:f014:d00::53:1 edns=on 2001:a7ff:f014:d00::53:2 edns=on any onshikaku.org
dns server select 12 2001:a7ff:f014:d00::53:1 edns=on 2001:a7ff:f014:d00::53:2 edns=on any lineauth.mnw
dns server select 13 2001:a7ff:f014:d00::53:1 edns=on 2001:a7ff:f014:d00::53:2 edns=on any managedpki.ne.jp
dns server select 14 2001:a7ff:f014:d00::53:1 edns=on 2001:a7ff:f014:d00::53:2 edns=on any cybertrust.ne.jp
dns server select 15 2001:a7ff:f014:d00::53:1 edns=on 2001:a7ff:f014:d00::53:2 edns=on any secomtrust.net
dns server select 99 pp1 any .