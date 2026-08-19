<pre>
★APT
Debian系で使用されるパッケージ管理システム全体
リポジトリ、パッケージ情報、依存関係、候補バージョンなどを管理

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
★apt
対話操作向け
apt-getとapt-cacheの主要機能を統合

何をどこから取得し、どのように導入するかを計画・調整する
APTを人が端末から操作するための上位コマンド
対話操作向けのコマンドラインインターフェイス

★apt-get
後方互換性を重視
スクリプト・自動処理向け
情報検索はapt-cacheと組み合わせる

★aptitude
高度な検索・依存関係処理が可能
コマンドラインと文字画面UI

★dpkg
.debパッケージを実際に展開・設定・削除する下位層
PCにインストールされているパッケージ状態を管理
</pre>

<pre>
★APTのパッケージリスト
登録リポジトリに何が存在するか

・利用可能なパッケージ名
・利用可能なバージョン
・依存関係
・取得元
・アーキテクチャ
など

★dpkgのデータベース
このPCに何が導入されているか

・インストール済みパッケージ
・インストール済みバージョン
・設定状態
・削除状態
・パッケージが配置したファイル
など

★APTの取得済みパッケージリスト
/var/lib/apt/lists/

ダウンロードした.debのキャッシュ
/var/cache/apt/archives/

dpkgのインストール状態
/var/lib/dpkg/status

dpkgのパッケージ別管理情報
/var/lib/dpkg/info/
</pre>

<pre>
★インストール
sudo apt install <パッケージ名>

★インストール
sudo apt install <.deb>

ローカルパッケージをインストール
登録リポジトリから取得可能な依存パッケージをまとめて管理
</pre>

<pre>
★更新
sudo apt update

パッケージリスト更新
登録リポジトリから、利用可能なパッケージの情報をダウンロードする

・パッケージ名
・バージョン
・依存関係
・取得元
など

パッケージ本体は更新しない
インストール済みソフトウェアも更新しない

★更新
sudo apt upgrade

依存関係を満たすために必要な場合
新規パッケージを追加できる

更新に既存パッケージの削除が必要な場合
そのパッケージの更新は保留される（既存パッケージは削除しない）

★更新
sudo apt full-upgrade
sudo apt-get dist-upgrade

依存関係を満たすために必要な新規パッケージを追加できる
システム全体の依存関係を解決するために必要なら、既存パッケージを削除することがある

★シミュレーション
-s

★更新
sudo do-release-upgrade
Ubuntu 22.04から24.04などへOSをアップグレード

★apt・apt-get・aptitude
sudo apt upgrade
新規依存パッケージを追加可能
既存パッケージは削除しない

sudo apt-get upgrade
標準では新規パッケージを追加しない
既存パッケージも削除しない

sudo aptitude safe-upgrade
新規依存パッケージを追加可能
原則、既存パッケージを削除しない

sudo apt full-upgrade
sudo apt-get dist-upgrade
sudo aptitude full-upgrade
必要ならパッケージの追加・削除を伴って更新
</pre>

<pre>
★削除
sudo apt remove <パッケージ名>

パッケージ本体を削除
パッケージ管理対象の設定ファイルの一部（conf）は通常残る

★削除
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
★確認
apt depends <パッケージ名>
apt-cache depends <パッケージ名>

指定したパッケージが 「依存している」 パッケージを確認

--important / -i
先行依存・依存のみ表示

先行依存
→ 対象パッケージを展開する前の段階で満たしておく必要がある依存関係

依存
→ 対象パッケージを正しく設定・利用するために必要な依存関係

★確認
deborphan <パッケージ名>
apt-cache rdepends <パッケージ名>

指定したパッケージが 「依存されている」 パッケージを確認

依存されていない「孤立パッケージ候補」を表示
表示されたパッケージが実際に不要であるとは限らない
利用者が直接使用しているパッケージや独自プログラムから必要とされているパッケージも候補になる可能性がある

★修復
sudo apt --fix-broken install <パッケージ名>
sudo apt -f install <パッケージ名>

未完了の依存関係を調査
依存関係の修復のため、不足パッケージの導入や設定完了を試行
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
apt search <検索パターン>

使用場面 : 関連パッケージ名・不特定パッケージなどを検索したい時
検索対象 : インストール済みパッケージ・未インストールパッケージ

--names-only
主にパッケージ名を検索対象にする

★apt serach --names-only '^network-manager$'
★apt search '^linux-generic' | grep '\[installed'
</pre>

<pre>
★検索
apt policy <パッケージ名>
apt-cache policy <パッケージ名>

使用場面 : 特定パッケージの「現在・候補・利用可能バージョン・取得元・優先度」など検索したい時
検索対象 : 指定したパッケージ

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
★検索
apt show <パッケージ名>

使用場面 : 特定パッケージの「パッケージの説明（機能）・依存関係・サイズ」など検索したい時
検索対象 : 指定パッケージ
</pre>

<pre>
★英語ロケール
LC_ALL=C 

コマンド出力を英語ロケールに固定
日本語環境でも [インストール済み] ではなく [installed] として検索
</pre>

<pre>
★ファイル
/etc/apt/sources.list

主要取得元

★ディレクトリ
/etc/apt/sources.list.d/

取得元を個別ファイルへ分けて追加

★*.list形式
従来の1行形式

deb [signed-by=path] URI DISTRIBUTION(SUITE) [COMPONENT]...

・deb
・deb-srv
インストール用のバイナリパッケージ
ソースコードを取得するためのソースパッケージ

・[signed-by=path] 
署名確認に使う鍵を限定

・URL
https
http
ftp
など

・DISTRIBUTION(SUITE)
ディストリビューションのコードネームや更新区分

jammy
jammy-updates
jammy-security
jammy-backports

・COMPONENT
リポジトリ内のパッケージ分類

main
restricted
universe
multiverse

★*.sources形式
deb822形式
</pre>

<pre>
★信頼鍵（旧）
apt-key

APTがリポジトリの署名確認に使用する信頼鍵を管理する旧コマンド
登録鍵が広い範囲のリポジトリで信頼され得るため非推奨
信頼鍵を登録・削除・一覧表示する

APT / apt-secure

登録された鍵を使って
リポジトリのInReleaseやRelease署名を検証する

★信頼鍵（新）
/etc/apt/keyrings/

保存先に鍵を保存
source設定で signed-by= を指定
</pre>

<pre>
★登録
apt-cdrom

CD-ROM・DVD・USBメディアなどをリポジトリに追加

メディアの構造を調査
パッケージ索引を検査・取り込み
cdrom:形式の取得元をsource listへ追加

APTからメディア内パッケージを利用可能にする
ネットワークに接続できない環境でパッケージメディアをAPTへ登録するための仕組み

apt-cdrom ident
/var/lib/apt/cdroms.list

現在挿入されているメディアの識別情報を表示
</pre>