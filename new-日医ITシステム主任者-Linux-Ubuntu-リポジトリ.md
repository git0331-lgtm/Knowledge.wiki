<pre>
★コンポーネント（パッケージを分類したグループ）
主に「Open/Closed source」×「Ubuntu base packages / Community packages」 の2軸で分類

          | フリー／OSS | Canonical標準サポート |　   保守     |  意味
Main             ○               ○               Canonical     OSS＋Ubuntu基本
Universe         ○               ×               コミュニティ   OSS＋コミュニティ
Restricted       ×               ○               Canonical     非OSS＋Ubuntu基本（主にドライバ・ファームウェア等）
Multiverse       ×               ×               コミュニティ   非OSS+コミュニティ+ライセンス・法的制約等を含む

★Main

├─ Linuxカーネル
├─ OpenSSL
├─ systemd
├─ bash
├─ apt
└─ Ubuntuの基本システムを構成するパッケージ

★Universe
標準サポートではUniverse/Multiverseは公式サポート対象外
Ubuntu Proによる追加保でサポート対象になる

★Restricted
Canonicalがサポート・保守するclosed source packages
主にproprietary device driversなど

★Multiverse
標準サポートではUniverse/Multiverseは公式サポート対象外
Ubuntu Proによる追加保でサポート対象になる

</pre>