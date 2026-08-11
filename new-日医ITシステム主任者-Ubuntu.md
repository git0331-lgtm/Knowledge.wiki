<pre>
★Ubuntu
Debian ProjectのDebian GNU/LinuxをベースにしたLinuxディストリビューション
Canonical Ltd.が支援しているUbuntuコミュニティが開発

★Ubuntuライセンスポリシー
https://www.ubuntu.com/licensing

ガイドライン（Ubuntuプロジェクトが使用）
一部例外を除きDFSGにほぼ準拠（非フリーのドライバーやファームウェアを利用しやすくしている）

★フリーライセンス（Ubuntuがフリーと認めているライセンス）
GPL v2/V3
https://www.gnu.org/copyleft/gpl.html)

BSD
https://www.debian.org/misc/bsd.license)

Artistic
http://dev.perl.com/licenses/Artistic.html

MIT
https://opensource.org/licenses/MIT

★（省略）2.3 Ubuntuの特徴～2.3.1 Ubuntuのバージョンとコードネーム

★ バックポート
新しいソフトウェア、新機能または修正を、古いOS・ソフトウェアでも利用できるように適合させて提供
ex : 新しいUbuntuのカーネルを、古いLTSでも使えるように移植

★HWE(HardWare Enablement)
Ubuntu LTSを維持したまま、新しいハードウェアに対応するため、後続のUbuntuリリースで採用された、
新しいLinuxカーネルや表示・グラフィック関連パッケージを、そのLTS向けに提供する仕組み

LTSリリースでのみ有効
https://ubuntu.com/kernel/docs/reference/hwe-kernels/

★旧HWE方式
Ubuntu 12.04・14.04世代の旧方式では、ポイントリリースごとに異なるHWEスタックを提供し、
Canonicalが複数のHWEスタックを並行して保守していた

旧方式では、導入したHWEスタックはその系列に留まり、
通常のパッケージ更新だけでは後継HWEへ自動移行しない

各HWEスタックには、対象となるUbuntu LTS向けにCanonicalが定めた固有のEOLがある
HWEスタックがEOLになると、そのHWEカーネルおよびグラフィックスタックへの更新提供が終了する

HWEの正確なEOLは、バックポート元UbuntuのEOLだけでは判断せず、
Canonicalが公表するHWEライフサイクルを確認する

各HWEスタックには、Canonicalが定めたHWE固有のEOLがある
HWEがEOLになると、そのHWEカーネルとグラフィックスタックに対するセキュリティ更新・バグ修正が終了

HWEがEOLになっても、直ちにUbuntu全体の更新が止まるわけではない
EOLになったHWEカーネルとグラフィックスタックの更新が止まり、
その他UbuntuパッケージはLTSのサポート範囲内で更新は続く

ex.Ubuntu14.04の場合
手動で4.4に上げるか次のOS/LTS（16.04）にアップグレードする必要あり
上げられるHWEの範囲は、Ubuntu 14.04 LTS向けとしてCanonicalが用意したHWEスタックの範囲内

Ubuntu 14.04 LTS
├─ GAカーネル：Linux 3.13
│
└─ HWEカーネル
    ├─ Linux 3.16（14.10由来）
    ├─ Linux 3.19（15.04由来）
    ├─ Linux 4.2 （15.10由来）
    └─ Linux 4.4 （16.04 LTS由来・最終HWE）

3.13　2019年4月　　 ← リリース日 : 2014年4月
3.16　2016年8月4日
3.19　2016年8月4日
4.2 　2016年8月4日
4.4 　2019年4月　　 ← 上限・最終HWE

★Rolling HWE方式（Ubuntu 16.04.2 LTS以降）（Desktop版はHWEが既定・Server版はGAが既定）
HWE用メタパッケージを利用している環境では、新しいHWEが提供されると、
APTによる通常の更新を通じて、後続のHWEスタックへ順次移行します

そのLTSの次に登場するLTSのGAカーネルまで更新され、そこで止まる
新しいLTSのGAカーネルは、原則として一つ前のLTSの最終HWEカーネルになる
最終HWEスタックに到達した後、カーネル系列の乗り換えは止まるが、LTSの残りのサポート期間はそのスタックに留まる

ex. Ubuntu 22.04のHWE
22.10 → 23.04 → 23.10 → 24.04 LTSで終了

★メタパッケージ（例 : 目録・買い物リスト）
実体のプログラムをほとんど含まない、必要なパッケージをまとめてインストール・管理するためのパッケージ
他のパッケージへの依存関係をまとめたパッケージ

★GAスタック （Ubuntu18.04まで）
★HWEスタック（Ubuntu20.04からDesktop版のデフォルトがHWEスタック・Server版のデフォルトがGAスタック）

★スタック
一緒に動作する複数の関連ソフトウェアをまとめた一式

ex.HWEスタック
├─ HWEカーネル
│   ├─ カーネルイメージ
│   ├─ カーネルモジュール
│   └─ カーネルヘッダー
│
└─ 表示・グラフィック関連
    ├─ X.Org／X11関連
    ├─ グラフィックドライバー
    └─ 関連ライブラリ

★Ubuntuサポート（Canonical Ltd.が無償・有償サポートを提供）
 オフィシャルドキュメント
https://help.ubuntu.com/

LaunchPadへの問い合わせ（※1）
https://answers.launchpad.net/ubuntu（英語のみ）

セキュリティアップデートパッケージとUSNによる情報提供（※2）
https://www.ubuntu.com/usn

コミュニティへの問い合わせ(IRC, Webフォーラム, メーリングリスト）

（※1）LaunchPad
Canonical社が開発・運用する、Ubuntuのフリーソフトウェア開発を支援するWebサービス（開発プラットフォーム）
ソースコードホスティング・バグトラッキング・翻訳・PPA（Personal Package Archive）
https://launchpad.net/

（※2）USN（Ubuntu Security Notice）
Ubuntuのセキュリティ警告文書（USN-1234-1）
どのソフトに問題があり、どのような影響を受け、どう更新すれば良いか記載されている
https://usn.ubuntu.com/usn

★Ubuntu Pro（旧: Ubuntu Advantage）
無料版（Personal）　- 個人利用の場合は最大5台まで無料
有償版　　　　　　　- 法人・商用利用や無料枠を超える利用向け

★ESM（Extended Security Maintenance）（Ubuntu Proに含まれるサービス）
標準サポート終了後も【5年間】セキュリティアップデートを提供
対象リポジトリ ：【Main】および【Universe】のパッケージ

esm-infra　Mainの基本システム・インフラ系パッケージ
esm-apps 　Universeのアプリケーション系パッケージ

★Legacy add-on
Ubuntu Proの10年間が終了した後、さらに5年間セキュリティ保守を延長する有料の追加契約
2025年11月の発表までは2年間の延長

★Livepatch（Ubuntu Proに含まれるサービス）
カーネルの一部セキュリティ更新を再起動なしで適用

★コンポーネント（パッケージを分類したグループ）
コンポーネント　　フリーソフト	Canonicalサポート
Main　　　　　　　　　○　　　　　　　○　　　　　 ※Canonical公式サポート
Universe　　　　　　　○　　　　　　　✕　　　　　 ※コミュニティサポート
Restricted　　　　　　✕　　　　　　　○　　　　　 ※Ubuntuを動かすために必要（Canonical公式サポート）
Multiverse　　　　　　✕　　　　　　　✕　　　　　 ※Ubuntuに必須ではない（Restrictedで代替可能）

mainコンポーネント
├─ Linuxカーネル
├─ OpenSSL
├─ systemd
├─ bash
├─ apt
└─ Ubuntuの基本システムを構成するパッケージ

★2.3.5 8.04 (Hardy Heron)から18.04 (Bionic Beaver)の差異

20.04 LTS (Focal Fossa)
・Linux 5.4（GAカーネル）
・GNOME 3.36
・Python 2系を廃止（Python 3が標準）
・ZFSをルートファイルシステムとして実験的にサポート
・WireGuard VPNを標準カーネルでサポート

22.04 LTS (Jammy Jellyfish)
・Linux 5.15（GAカーネル）
・GNOME 42
・OpenSSL 3.0採用
・plocate が mlocate の後継として標準採用
・nftables が標準ファイアウォールバックエンドに変更
</pre>