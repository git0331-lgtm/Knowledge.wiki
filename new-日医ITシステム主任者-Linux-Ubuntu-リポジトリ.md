<pre>
★コンポーネント（パッケージを分類したグループ）
主に「Open/Closed source」×「Ubuntu base packages / Community packages」 の2軸で分類

             |  OSS | Ubuntu base |　   保守     |  意味
Main             ○         ○         Canonical     OSS＋Ubuntu base
Universe         ○         ×         Community     OSS＋community
Restricted       ×         ○         Canonical     非OSS＋Ubuntu base（主にドライバ・ファームウェア等）
Multiverse       ×         ×         Community     非OSS+community+proprietary（ライセンス・法的制約等があるものを含む）

★Main
Ubuntu base packages
├─ Linuxカーネル
├─ OpenSSL
├─ systemd
├─ bash
├─ apt
└─ etc...

★Universe
Ubuntuの基本部分に含まれない、OSSの要件を満たすCommunity packages
標準サポートではUniverse/MultiverseはCanonical保守対象外

★Restricted
Ubuntuの基本部分に含まれる、OSSの要件を満たさないUbuntu base packages
主にproprietary device driversなど

★Multiverse
Ubuntuの基本部分に必要ない、OSSの要件を満たさないCommunity packages（proprietary ライセンス・法的制約等があるものを含む）
標準サポートではUniverse/MultiverseはCanonical保守対象外
</pre>