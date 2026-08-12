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