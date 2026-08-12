<pre>
★コンポーネント（パッケージを分類したグループ）
主に「Open/Closed source」×「Ubuntu base packages / Community packages」 の2軸で分類

          | フリー／OSS | Canonical標準サポート |　   保守     |  意味
Main             ○               ○               Canonical     OSS＋Ubuntu基本
Universe         ○               ×               コミュニティ   OSS＋コミュニティ
Restricted       ×               ○               Canonical     非OSS＋Ubuntu基本（主にドライバ・ファームウェア等）
Multiverse       ×               ×               コミュニティ   非OSS+コミュニティ+ライセンス・法的制約等があるものを含む

★Main

├─ Linuxカーネル
├─ OpenSSL
├─ systemd
├─ bash
├─ apt
└─ Ubuntuの基本システムを構成するパッケージ

★Universe
Ubuntuの基本部分に必要ない、OSSの要件を満たすコミュニティ側パッケージ

※標準サポートではUniverse/Multiverseは公式サポート・保守の対象外
※Ubuntu Proによる追加保でサポート・保守の対象になる

★Restricted
Ubuntuの基本部分に必要ある、OSSの要件を満たさないコミュニティ側パッケージ
主にproprietary device driversなど

★Multiverse
Ubuntuの基本部分に必要ない、OSSの要件を満たさないコミュニティ側パッケージ
ライセンス・法的制約等があるものを含む

※標準サポートではUniverse/Multiverseは公式サポート・保守の対象外
※Ubuntu Proによる追加保でサポート・保守の対象になる

</pre>