<pre>
PID　　　　　　　　通常の利用者視点でのプロセスID
PPID　　　　　　　 親プロセスのPID
TGID　　　　　　　 同じプロセスに属するスレッドの共通番号
TID = LWP = SPID　個々のスレッドID

systemd
Ubuntu 22.04で使用されるシステム・サービス管理機構
通常、PID 1で動作し、Unitを基にサービス、ソケット、マウント、タイマーなどを管理

systemd（通常はPID 1）
│
├─ Unit
│   └─ systemdが管理する対象・設定単位
│
├─ systemd Job
│   └─ Unitに対するstart・stop・restart等の一時的な処理
│
└─ Service Unit
    └─ プロセスを起動・停止・監視
        │
        ├─ Main Process
        │   ├─ Thread
        │   ├─ Thread
        │   ├─ Child Process
        │   │   ├─ Thread
        │   │   └─ Thread
        │   └─ Child Process
        │
        └─ cgroup
            └─ そのサービスに属するプロセス群を管理


Bash Job
└─ Bashが管理するプロセスまたはプロセス群
   ※systemd Jobとは別物


journalctl
└─ systemd-journaldに記録されたログを検索・表示
   ※プロセスやUnitを操作するコマンドではない
</pre>

<pre>
★プログラム
ディスク上に保存されている実行ファイル
ファイルとして存在するだけなら、まだプロセスではない

★プロセス
実行中のプログラム
プログラムを動かすための実行環境
実行に必要な資源をまとめて管理する単位

プロセス PID 1000
│
├─ 仮想メモリ空間
│   ├─ プログラムコード
│   ├─ データ
│   ├─ ヒープ
│   ├─ スタック
│   └─ 共有ライブラリ
│
├─ ファイルディスクリプタ
├─ ソケット
├─ UID・GIDなどの資格情報
├─ シグナル情報
├─ スケジューリング情報
│
├─ スレッド TID 1000
├─ スレッド TID 1001
└─ スレッド TID 1002

★スレッド
プロセス内部の実行の流れ
CPUによる実行・スケジューリングの単位
メモリ空間やファイルディスクリプタなど、多くの資源を共有

同じプロセス内のスレッド
プロセスのPID/TGIDを共有
個別のTID/LWPを持つ

プロセス PID 1000
├─ Thread TID 1000
├─ Thread TID 1001
└─ Thread TID 1002

★デーモン
バックグラウンドで継続的にサービスを提供
プロセスの用途・動作形態を表す言葉
</pre>

<pre>
★メインプロセス
systemdから見た、サービスの代表プロセス
MainPID として管理される

サービス内に存在するプロセスがメインプロセス1個だけとは限らない
複数のプロセスが同じサービスに属する場合がある

メインプロセス
子プロセス
補助プロセス

systemdはMainPIDだけでなく、
同じUnitのcgroupに属するプロセス全体も把握する

★メインスレッド
各プロセスの中で最初に作られた代表スレッド
1つのプロセスが作られたとき、最初に作られるスレッド

Linuxでは「スレッドグループリーダー」とも呼ばれる

メインスレッドのTIDはTGIDと同じ
同じプロセス内の全スレッドが同じTGIDを共有

各スレッドには個別のTIDが割り当てられる

★子プロセス
別のプロセス
別のPIDを持つ
PPIDに親プロセスのPIDが入る

サービス
│
└─ Main Process PID 100
   │
   ├─ Thread TID 100
   ├─ Thread TID 101
   │
   ├─ Child Process PID 200 / PPID 100
   │   ├─ Thread TID 200
   │   └─ Thread TID 201
   │
   └─ Child Process PID 300 / PPID 100
       ├─ Thread TID 300
       └─ Thread TID 301
</pre>

<pre>
★Unit
systemdが管理する対象・設定の単位
Unitファイルは、サービスやソケットなどをsystemdが管理するためのINI形式の設定ファイル

.service
→ systemdがプロセスなどを
  起動・停止・監視するための管理単位
　systemdによって制御・監視されるプロセスの情報を記述
　
　ssh.service
　　→ Unit・設定

　sshd
　　→ 実際に動作するプロセス

systemd（PID 1）
   │
   │ ssh.serviceを読み込む
   │ ExecStart=を確認
   │
   ├─ ssh.service用cgroupを用意
   │
   └─ プロセスを起動
       │
       ├─ PIDを持つ
       ├─ 仮想メモリ空間を持つ
       ├─ ファイルディスクリプタを持つ
       ├─ UID/GIDなどの資格情報を持つ
       ├─ スケジューリング情報を持つ
       └─ 最初のスレッドを持つ
              ↓
         /usr/sbin/sshdを実行
              ↓
         ssh.serviceのMain Process

systemd PID 1
     │
     │ ssh.service用cgroup
     ↓
┌──────── /system.slice/ssh.service ────────┐
│                                           │
│ sshd PID 717 ← MainPID                    │
│   │                                       │
│   ├─ fork → PID 3310                      │
│   │           └─ fork → PID 3390          │
│   │                                       │
│   └─ fork → PID 3495                      │
│               └─ fork → PID 3532          │
│                                           │
└───────────────────────────────────────────┘

systemctl show ssh.service \
  -p MainPID \
  -p ControlGroup \
  -p KillMode

MainPID=717
ControlGroup=/system.slice/ssh.service
KillMode=process

.target
→ 複数Unitをまとめる同期点・グループ

.socket
→ ソケットによる起動

.timer
→ 時刻・間隔による起動

.mount
→ マウントポイント

.path
→ ファイルやディレクトリの変化を監視

★ファイル構成
一般的な.serviceファイルは、主に次の3セクションを持つ

[Unit]
Unit共通情報・依存関係・起動順序

[Service]
プロセスの起動・停止・監視方法

[Install]
enable時に作成する依存関係
[Install] セクションは通常動作時に直接評価されるのではない
systemctl enable がシンボリックリンクを作るために使用


Requires=<Service名>
 → <Service名>を強い依存関係として起動対象にする
   A requires <Service名>

After=<Service名> / Before=<Service名>
 → A start After/Before <Service名> have started

Wants=<Service名>
 → <Service名>を弱い依存関係として起動対象にする（Wants=<Service名>が失敗しても、要求元Unitを必ず失敗させない。）
   A wants <Service名> 

Conflicts=<Service名>
 → <Service名>を同時にactiveにしない（一方を起動すると、競合するもう一方は停止対象になる。）

WantedBy=<service名>
 →　systemctl enable時に、<service名>からこのUnitがWantsされる関係を作る
    A is wanted by <service名>
    
   シンボリックリンクが作られる
   /etc/systemd/system/multi-user.target.wants/

　enable,static,masked
   
Type=oneshot
 → 一度処理を行い、コマンドが終了するタイプ
   長時間常駐するデーモンではなく、設定を適用・処理を実行・準備を完了する処理に向く
　 Type=oneshot は、ExecStart= が終了するまで起動処理中として扱う

ExecStart=<処理>/ExecStop=<処理>
 → 起動・停止時に<処理>を実行

RemainAfterExit=true
 → ExecStartのプロセスが終了しても、Unitをactiveとして扱い続ける

   そのため、ifup実行中 → activating
   ifup正常終了 → active (exited)

   Type=oneshot と組み合わせる代表的な設定

TimeoutStartSec=<時間>
 → 起動処理の完了を<時間>待つ
   <時間>以内に起動処理が完了しなければ、タイムアウトとして扱われる
</pre>

<pre>
★確認
systemctl cat <Unit名>

Unit本体とdrop-inのファイルを表示

systemctl show <Unit名> -p FragmentPath -p DropInPaths

FragmentPath
→ メインのUnitファイル

DropInPaths
→ 追加・上書き設定ファイル

★確認
systemctl show <サービス名> -p MainPID,ControlGroup,KillMode,ActiveState,SubState

内部プロパティを表示

MainPID
→ メインプロセスID

ControlGroup
→ Cgroup

KillMode
→ KillMode

ActiveState
→ activeなどの大分類

SubState
→ running、exited、deadなどの詳細状態

★確認
systemctl list-units --failed
systemctl list-units --all

失敗・起動（メモリ上にロード）しているUnit表示

systemctl list-unit-files --type=<Unit種類> --state=<enabled等の状態>

指定項目で表示

★確認
ps -L -p "PID" -o pid,tgid,ppid,lwp,spid,comm

PID内のスレッド

★確認
systemctl list-dependencies <Unit名>

Unit名が何をRequires/Wantsしているか

systemctl list-dependencies --reverse <Unit名>

どのUnitがUnit名をRequires/Wantsしているか

・主にUnitとして設定された固定依存関係を確認する
・実行時のすべての起動契機を完全に表すものではない
・udevが実行時にsystemctl startした場合などは
  固定依存関係として表示されないことがある
</pre>

<pre>
sudo systemctl enable <Unit名>
sudo systemctl disable <Unit名>

sudo systemctl enable --now <Unit名>
sudo systemctl disable --now <Unit名>

sudo systemctl mask <Unit名>
sudo systemctl unmask <Unit名>

sudo systemctl reset-failed <Unit名>
sudo systemctl reset-failed

sudo systemctl daemon-reload
systemctl reload <Unit名>

systemctl list-jobs
sudo systemctl cancel <Job ID>
</pre>

<pre>
★終了
exit_group()
同じスレッドグループ内の全スレッドを終了

★終了
pthread_exit()
呼び出したスレッドだけを終了

★終了
基本的にはプロセスそのものが終了すれば、そのプロセスに所属するすべてのスレッドも終了

★KillMode
Unit停止時に、どのプロセスを終了対象にするか

control-group  cgroup内の残存プロセス全体
mixed	　　　　最初のSIGTERMはMainPID、最終SIGKILLはcgroup全体
process	　　　　MainPIDだけ
none	　　　　systemdはプロセスをkillしない
</pre>

<pre>
★ps

BSD形式
→ -を付けない

UNIX形式
→ -を付ける

GNU長形式
→ --を付ける

---

# BSD形式

| オプション | 意味 |
|---|---|
| `a` | 他ユーザーを含め、TTYを持つプロセスを表示対象にする |
| `u` | USER・CPU・メモリ等を含むユーザー指向表示 |
| `x` | 制御端末を持たないプロセスも表示対象にする |
| `f` | 親子関係をASCIIツリー表示 |
| `H` | スレッドをプロセスのように表示 |
| `r` | Running状態だけを表示 |
| `c` | コマンドラインではなく実行ファイル本来の名前を表示 |
| `l` | BSD long format |

f
→ ツリー表示

-f
→ full-format

---

# UNIX形式

-A, -e	全プロセス
-f	full-format
-l	long format
-L	スレッド表示。LWP・NLWP等
-T	スレッド表示。SPID等
-p PID	PIDで選択
-C NAME	実行ファイル名で選択
-u USER	実効ユーザーで選択
-H	プロセスの親子階層を表示
-o 項目	表示列を指定
-c	-lのスケジューラ情報を別形式で表示

---

# GNU形式

--forest
→ 親子関係をASCIIツリー表示
</pre>

<pre>
ps aux
全体をCPU・メモリ込みで表示

ps -ef
全プロセスをPID・PPID込みで表示

全プロセス・全スレッド
ps -eLf

UID	プロセスを実行しているユーザー
PID	プロセスID・スレッドグループID
PPID	親プロセスのPID
LWP	スレッドID
C	CPU利用に関係する整数値
NLWP	そのプロセスが持つスレッド数
STIME	プロセス開始時刻
TTY	関連付けられた制御端末
TIME	使用したCPU時間の累計
CMD	実行コマンド

親子関係を表示
ps -ef --forest
ps auxf

特定プロセスのスレッド
ps -T -p <PID>

特定PIDを詳細表示
ps -p <PID> -f

実行ファイル名で選択（grep自身が混ざらず、列名も表示）
ps -C sshd -f

実効ユーザーで選択
ps -u root

long format
ps -el

F	プロセスのフラグ
S	プロセス状態
UID	実効ユーザーID
PID	プロセスID
PPID	親プロセスID
C	CPU使用度を整数化した値
PRI	スケジューリング優先度
NI	nice値
ADDR	メモリアドレス関連情報
SZ	プロセスの仮想メモリサイズに関係する値
WCHAN	スリープ中に待機しているカーネル関数
TTY	制御端末
TIME	累積CPU時間
CMD	実行ファイル名

表示列を自分で指定
ps -eo pid,ppid,lwp,nlwp,user,stat,comm

grepを使い、ヘッダーも残す
ps aux | grep -E '(^USER|[s]sh)'

awkを使い、本当の1行目を残す
ps aux | awk 'NR==1 || /[s]sh/'

ps自身の選択機能
ps -C sshd -f

CPU使用率上位10プロセス
ps aux --sort=-%cpu | head -n 11

メモリ使用率上位10プロセス
ps aux --sort=-%mem | head -n 11



</pre>
