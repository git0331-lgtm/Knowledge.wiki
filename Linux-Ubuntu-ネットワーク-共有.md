<pre>
Samba
│
├─ 設定ファイル
│   /etc/samba/smb.conf
│
│   ├─ [global]
│   │   ├─ Samba全体の設定
│   │   └─ usershare機能の設定
│   │
│   └─ 通常共有
│       │
│       └─ [tmp]
│           ├─ path = /tmp
│           ├─ browseable = yes
│           ├─ read only = no
│           └─ guest ok = yes
│
└─ usershare
    │
    └─ /var/lib/samba/usershares/
        │
        └─ tmp
            ├─ sharename=tmp
            ├─ path=/tmp
            ├─ usershare_acl=Everyone:F,
            └─ guest_ok=y
</pre>

<pre>

sudo vi /etc/samba/smb.conf

[tmp]                  ← Windowsから見える共有名
    path = /tmp         ← Ubuntu上の実体パス
    browseable = yes    ← 共有一覧に表示
    read only = no      ← 書き込み許可
    guest ok = yes      ← ゲスト接続許可


net usershare add sharename path [comment] [acl] [guest_ok=y|n]
ex. net usershare add tmp /tmp "Temporary directory" Everyone:F guest_ok=y

path=/tmp
comment=Temporary directory
usershare_acl=Everyone:F,
guest_ok=y
sharename=tmp

Everyone:F
全員読み書き

Everyone:R
全員読み取りのみ

orcauser:F
orcauser だけ読み書き。

orcauser:F,user1:R
orcauser は読み書き、user1 は読み取りのみ。

orcauser:F,user1:D
orcauser は読み書き、user1 は明示的に拒否。
</pre>

<pre>
★確認
sudo testparm -s

/etc/samba/smb.confの共有を確認

★確認
net usershare list --long

GUIなどから設定した共有を確認

★確認
findmnt <対象パス>

マウントポイントの先の実態を確認
</pre>