<pre>
★コンポーネント（パッケージを分類したグループ）
主に「Open/Closed source」×「Ubuntu base packages / Community packages」 の2軸で分類

              | OSS | Ubuntu base |　   保守     |  意味
Main             ○         ○         Canonical     OSS＋Ubuntu base
Universe         ○         ×         Community     OSS＋community
Restricted       ×         ○         Canonical     非OSS＋Ubuntu base
Multiverse       ×         ×         Community     非OSS+community

★Main
Linuxカーネル
OpenSSL・systemd・bash・aptなど

★Universe
標準サポートではUniverse/MultiverseはCanonical保守対象外

★Restricted
proprietary device drivers
ファームウェアなど

★Multiverse
ライセンス・再配布・法的制約などを含むことがある
標準サポートではUniverse/MultiverseはCanonical保守対象外
</pre>

<pre>
★OSI（Open Source Initiative）
オープンソースを推進する非営利団体
OSDを管理・維持し、ライセンスがOSDに適合するかを審査・承認する組織

★OSD（Open Source Definition）
オープンソースと呼べるライセンスの条件を示す基準
OSDに適合するライセンスの条件で提供されるソフトウェア = オープンソースソフトウェア

OSDの基礎はDFSG（Debian Free Software Guidelines）
OSIはDFSGからDebian固有の部分などを修正してOSDを作成

★OSS License（Open Source Software Licence）
OSDの条件を満たすライセンス

★Ubuntuライセンスポリシー
https://www.ubuntu.com/licensing
Ubuntuがソフトウェアを採用・配布するときのライセンスに関する方針
OSSかどうかについては、Open Source Initiative（OSI）のOpen Source Definition（OSD）に適合するかを重要な基準としている。
ただし、firmwareやproprietary driverなど、OSDに適合しないものでもCanonicalが配布可能なものをRestricted等として提供する場合がある。

★Ubuntuガイドライン
OSDに適合するライセンスを原則とし、driver/firmware等に例外を認めている

★フリーライセンス
GNU/GPL v2/V3
https://www.gnu.org/copyleft/gpl.html

BSD Style License
https://www.debian.org/misc/bsd.license)

Artistic
http://dev.perl.com/licenses/Artistic.html

MIT
https://opensource.org/licenses/MIT
</pre>