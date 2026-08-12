<pre>
★コンポーネント（パッケージを分類したグループ）
「Open/Closed source」×「Ubuntu base packages / Community packages」 の2軸

          | フリー／OSS | Canonical標準サポート |　   保守    |  意味
Main             ○               ○               Canonical    OSS＋Ubuntu基本
Universe         ○               ×               コミュニティ  OSS＋コミュニティ
Restricted       ×               ○               Canonical    非OSS＋Ubuntu基本（主にドライバ・ファームウェア等）
Multiverse       ×               ×                            非OSS+コミュニティ+ライセンス・法的制約等を含む

mainコンポーネント
├─ Linuxカーネル
├─ OpenSSL
├─ systemd
├─ bash
├─ apt
└─ Ubuntuの基本システムを構成するパッケージ
</pre>