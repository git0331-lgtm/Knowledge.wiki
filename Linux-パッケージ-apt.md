<pre>
apt
＝ 上位層
＝ リポジトリ、候補バージョン、依存関係、ダウンロードを管理
＝ 「何をどうインストールするか」を計画する

dpkg
＝ aptより下位の実行層
＝ .debの展開、設定、削除、インストール済み状態の記録を行う
＝ 「実際にインストール作業をする」

APTのパッケージリスト
→ リポジトリに何が存在するか

dpkgのデータベース
→ このPCに何がインストールされているか

利用者
  ↓
apt
  │
  ├─ リポジトリ情報を読む
  ├─ 利用可能なバージョンを調べる
  ├─ インストール候補を選ぶ
  ├─ 依存関係を解決する
  ├─ パッケージをダウンロードする
  └─ dpkgを呼び出す
          ↓
        dpkg
          │
          ├─ .debを展開
          ├─ 設定スクリプトを実行
          ├─ ファイルを配置
          ├─ パッケージを削除
          └─ インストール状態を記録
</pre>

<pre>
★パッケージリスト更新
apt update

登録リポジトリから利用可能なパッケージの名前・バージョン・依存関係などの情報をダウンロード
パッケージ本体の更新しない

★インストール済みパッケージ更新
apt upgrade

依存関係を満たすために必要な新規パッケージを追加
既存パッケージは削除せず、削除が必要なパッケージ更新は保留される

★インストール済みパッケージ更新
apt dist-upgrade / apt full-upgrade

依存関係を満たすために必要な新規パッケージを追加
依存関係の解決に必要であれば、既存パッケージを削除することがある
</pre>

<pre>
★インストール（メタパッケージ）
apt install @パッケージ名

★インストール（ローカルパッケージ）
apt install ./XXXXX.deb

./XXXXX.deb + リポジトリから取得できる依存パッケージ

★インストール（ローカルパッケージ）
sudo dpkg -i ./XXXXX.deb

./XXXXX.debのみ

★アンインストール
apt remove @パッケージ名

設定ファイルを一部残す

★アンインストール
apt purge @パッケージ名

パッケージ管理対象の設定ファイルも削除

★アンインストール
apt autoremove

不要になった自動導入パッケージを削除

★依存関係の修復
sudo apt --fix-broken install @パッケージ名
sudo apt -f install @パッケージ名
</pre>

<pre>
★確認（apt 候補バージョン・利用可能なバージョン・取得元 / dpkg インストール済みバージョン）
apt policy @パッケージ名

★確認（dpkgデータベース）
dpkg -s @パッケージ名

★確認（dpkg.log）
zgrep -hE ' (install|upgrade) network-manager(:amd64)? ' /var/log/dpkg.log* 2>/dev/null | sort
2024-09-11 14:20:40 install network-manager:amd64 <none> 1.36.6-0ubuntu2
2026-08-07 13:41:45 upgrade network-manager:amd64 1.36.6-0ubuntu2 1.36.6-0ubuntu2.4
</pre>

★一覧表示
apt list @パッケージ名

--installed / -i
インストール済みパッケージ

--upgradable / -u
更新可能パッケージ

--all-versions / -a
利用可能な全バージョン
複数バージョンがリポジトリに存在する場合も表示

--manual-installed / -m
ユーザーが明示的に必要としたパッケージ
依存関係として自動導入されたパッケージではない

--verbose / -v
詳細表示

--target-release / -t
APTが複数のリリース・リポジトリからパッケージを選択できる場合
どのリリースを優先対象とするかを指定

例 : apt list -v -a

orcauser@ubuntu2204:~$ sudo apt list -v -a network-manager
一覧表示... 完了
network-manager/jammy-updates,now 1.36.6-0ubuntu2.4 amd64 [インストール済み、自動]
  network management framework (daemon and userspace tools) --- ①
  
network-manager/jammy 1.36.4-2ubuntu1 amd64
  network management framework (daemon and userspace tools) --- ②

①
network-manager
→ パッケージ名

jammy-updates
→ 取得元Archive

now
→ 現在インストールされている

1.36.6-0ubuntu2.4
→ バージョン

amd64
→ CPUアーキテクチャ

[インストール済み、自動]
→ インストール済み
→ APTではauto扱い

②
Ubuntu 22.04の元のリリース時点のパッケージ
jammyの元リポジトリに1.36.4-2ubuntu1も存在する


★検索
apt search

APTが持っているパッケージ情報の中から、名前や説明に一致するパッケージを検索
リポジトリに存在する未インストールのパッケージも検索対象

LC_ALL=C apt search '^linux-generic' | grep '\[installed'

LC_ALL=C
コマンド出力を英語ロケールに固定
日本語環境でも [インストール済み] ではなく [installed] として検索
</pre>