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
★Ubuntuライセンスポリシー
https://www.ubuntu.com/licensing
ソフトウェアのライセンスがオープンソースとして認められる条件を満たすかどうかを基準に分類
Ubuntuの考え方はDebianのDFSGと非常に近く、DFSGはOSIのOpen Source Definitionの基礎になっている

★Ubuntuガイドライン
一部例外を除きDFSGにほぼ準拠（非フリーのドライバーやファームウェアを利用しやすくしている）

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