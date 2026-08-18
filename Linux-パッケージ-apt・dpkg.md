<pre>
APT
Debian系で使用されるパッケージ管理システム全体
リポジトリ、パッケージ情報、依存関係、候補バージョンなどを管理

apt
何をどこから取得し、どのように導入するかを計画・調整する
APTを人が端末から操作するための上位コマンド
対話操作向けのコマンドラインインターフェイス

dpkg
用意された.debを実際に展開・設定・削除する
.debパッケージを実際に展開・設定・削除する下位層
PCにインストールされているパッケージ状態を管理


利用者
  ↓
apt
  │
  ├─ 登録リポジトリを確認
  ├─ 利用可能なバージョンを確認
  ├─ インストール候補を選択
  ├─ 依存関係を解決
  ├─ 必要な.debをダウンロード
  └─ dpkgを呼び出す
          ↓
        dpkg
          │
          ├─ .debを展開
          ├─ ファイルを配置
          ├─ 設定スクリプトを実行
          ├─ パッケージを削除
          └─ インストール状態を記録
</pre>

<pre>
APTのパッケージリスト
登録リポジトリに何が存在するか

・利用可能なパッケージ名
・利用可能なバージョン
・依存関係
・取得元
・アーキテクチャ
など


dpkgのデータベース
このPCに何が導入されているか

・インストール済みパッケージ
・インストール済みバージョン
・設定状態
・削除状態
・パッケージが配置したファイル
など


APTの取得済みパッケージリスト
/var/lib/apt/lists/

ダウンロードした.debのキャッシュ
/var/cache/apt/archives/

dpkgのインストール状態
/var/lib/dpkg/status

dpkgのパッケージ別管理情報
/var/lib/dpkg/info/
</pre>

<pre>
★インストール（一般パッケージ・メタパッケージ）
sudo apt install <パッケージ名>


★インストール（ローカルパッケージ）
sudo apt install <.deb>

登録リポジトリから取得可能な依存パッケージをまとめて管理
</pre>

<pre>
★更新（パッケージリスト）
sudo apt update

登録リポジトリから、
利用可能なパッケージの情報をダウンロードする

・パッケージ名
・バージョン
・依存関係
・取得元
など

パッケージ本体は更新しない
インストール済みソフトウェアも更新しない


★更新（削除なし）
sudo apt upgrade

依存関係を満たすために必要な場合
新規パッケージを追加できる

更新に既存パッケージの削除が必要な場合
そのパッケージの更新は保留される（既存パッケージは削除しない）


★更新（削除あり）
sudo apt full-upgrade
sudo apt-get dist-upgrade

依存関係を満たすために必要な新規パッケージを追加できる
システム全体の依存関係を解決するために必要なら、既存パッケージを削除することがある


★更新（OS）
sudo do-release-upgrade
Ubuntu 22.04から24.04などへOSをアップグレード
</pre>

<pre>
★削除（残存あり）
sudo apt remove <パッケージ名>

パッケージ本体を削除
パッケージ管理対象の設定ファイルの一部（conf）は通常残る


★削除（基本的に残存なし）
sudo apt purge <パッケージ名>

パッケージ本体を削除
パッケージ管理対象の設定ファイルも削除
ホームディレクトリ内にさs駆使されたデータや設定まで自動的に削除するとは限らない


★削除
sudo apt autoremove

以前、依存関係として自動導入されたパッケージが対象
現在、どのmanualパッケージからも必要とされていないパッケージを削除
</pre>

<pre>
★依存関係の修復
sudo apt --fix-broken install <パッケージ名>
sudo apt -f install <パッケージ名>

未完了の依存関係を調査
不足パッケージの導入や設定完了を試行
</pre>

<pre>
★一覧表示
apt list <オプション> <パッケージ名>

--all-versions / -a
利用可能な全バージョン

--upgradable / -u
更新可能パッケージ

--installed / -i
インストール済みパッケージ

--verbose / -v
詳細表示

--manual-installed / -m
APTでmanualマークされているパッケージ


★apt list -v -a <パッケージ名>

orcauser@ubuntu2204:~$ sudo apt list -v -a network-manager
一覧表示... 完了
network-manager/jammy-updates,now 1.36.6-0ubuntu2.4 amd64 [インストール済み、自動]
  network management framework (daemon and userspace tools) 
  
network-manager/jammy 1.36.4-2ubuntu1 amd64
  network management framework (daemon and userspace tools) 

1行目
network-manager
→ パッケージ名

jammy-updates
→ 取得元（提供元）Archiveを示し、 22.04公開後の推奨更新

now
→ 現在、同じバージョンがインストールされている

1.36.6-0ubuntu2.4
→ パッケージバージョン

amd64
→ パッケージのCPUアーキテクチャ

[インストール済み、自動]
→ 現在インストール済み
→ APT上はautomaticマーク

2行目
Ubuntu 22.04の元リリース用Archiveであるjammyに
1.36.4-2ubuntu1が存在する
</pre>

<pre>
★検索
apt search  <検索文字列>

使用場面 : 関連パッケージ名・不特定パッケージなど
検索範囲 : 主にAPTが持っているパッケージ情報のパッケージ名や説明分
検索対象 : インストール済みパッケージ・未インストールパッケージ
備考　　 : 正規表現を使用可

--names-only
主にパッケージ名を検索対象にする

★apt serach --names-only '^network-manager$'
★apt search '^linux-generic' | grep '\[installed'
</pre>

<pre>
★確認
apt policy <パッケージ名>
apt-cache policy <パッケージ名>

使用場面 : パッケージ名が分かっている時 - 「現在・候補・利用可能バージョン・取得元・優先度」など
検索範囲 : 主にAPTが持っているパッケージ情報のパッケージ名や説明分
検索対象 : インストール済みパッケージ・未インストールパッケージ
備考　　 : 正規表現、使用可

Installed
→ 現在このPCにインストールされているバージョン

Candidate
→ 今apt installやapt upgradeを行った場合に
  APTが選択する候補バージョン

Version table
→ APTが認識している利用可能な各バージョン

取得元
→ どのリポジトリ・Archiveから提供されるか

APT優先度
→ どのバージョンを候補として選ぶかの判断材料

★apt policy network-manager

network-manager:
  Installed: 1.36.6-0ubuntu2.4
  Candidate: 1.36.6-0ubuntu2.4
  Version table:
 *** 1.36.6-0ubuntu2.4 500
        500 http://jp.archive.ubuntu.com/ubuntu jammy-updates/main amd64 Packages
        100 /var/lib/dpkg/status
     1.36.4-2ubuntu1 500
        500 http://jp.archive.ubuntu.com/ubuntu jammy/main amd64 Packages

Installed: 1.36.6-0ubuntu2.4
→ 現在インストール済み

Candidate: 1.36.6-0ubuntu2.4
→ APTが現在選ぶ候補も同じ
→ 現時点では、この候補への更新は不要

jammy-updates
→ 更新用Archiveに1.36.6-0ubuntu2.4が存在

jammy
→ Ubuntu 22.04の元リリースArchiveに
  1.36.4-2ubuntu1が存在
</pre>

<pre>
★英語ロケール
LC_ALL=C 

コマンド出力を英語ロケールに固定
日本語環境でも [インストール済み] ではなく [installed] として検索
</pre>

<pre>
★インストール（ローカルパッケージ）
sudo dpkg -i ./XXXXX.deb

指定した.debをdpkgが直接展開・設定
不足している依存パッケージをリポジトリから自動取得しない

★展開済み・未設定パッケージの設定
sudo dpkg --configure -a

★確認（パッケージ状態）
dpkg -s <パッケージ名>

・Status
・Version
・Architecture
・Depends
・Description
など

★確認（パッケージ配置ファイル）
dpkg -L <パッケージ名>

★確認（ファイルが属するパッケージ）
dpkg -S <ファイルパス>

★dpkg.log
/var/log/dpkg.log

APTから操作した場合でも、最後にdpkgが実行した個々のパッケージ処理は dpkg.log に記録
・install
・upgrade
・configure
・remove
・purge
など

★時系列
zgrep -hE ' (install|upgrade) network-manager(:amd64)? ' /var/log/dpkg.log* 2>/dev/null | sort

2024-09-11 14:20:40 install network-manager:amd64 <none> 1.36.6-0ubuntu2
2026-08-07 13:41:45 upgrade network-manager:amd64 1.36.6-0ubuntu2 1.36.6-0ubuntu2.4

1行名
未インストール状態から1.36.6-0ubuntu2をインストール
<none> → <install>

2行名
バージョンアップ
2.0 → 2.4
</pre>