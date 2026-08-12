<pre>
★コンポーネント（パッケージを分類したグループ）
          | フリー／OSS | Canonical標準サポート |　   保守    |  意味
Main             ○               ○               Canonical    Ubuntuの基本部分を構成するOSS
Universe         ○               ×               コミュニティ  OSS
Restricted       ×               ○                            非OSS（Ubuntuの基本部分に必要と判断された主にドライバ・ファームウェア等）
Multiverse       ×               ×                            OSSの要件を満たさないコミュニティ側パッケージでライセンス・法的制約等を含む

mainコンポーネント
├─ Linuxカーネル
├─ OpenSSL
├─ systemd
├─ bash
├─ apt
└─ Ubuntuの基本システムを構成するパッケージ
</pre>