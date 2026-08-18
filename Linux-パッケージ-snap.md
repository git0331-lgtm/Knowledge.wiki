<pre>
Snap
Canonicalが開発・運用するパッケージ形式・配布・実行管理の仕組み

snap
コマンド名
パッケージ形式の呼称

snapd
snap管理用の常駐デーモン

snap package
配布・インストールされるパッケージ

Snap Store
Snapパッケージのリポジトリ
</pre>

<pre>
deb
→ システム全体の共有ライブラリや
  他のdebパッケージとの依存関係を利用

Snap
→ アプリケーション固有の実行環境を
  パッケージにまとめるのが基本

Snapアプリは、通常、システムへ自由にアクセスできるわけではない
実行環境を制限

AppArmor
Seccomp
Namespaces
Cgroups
</pre>

<pre>
★一覧（インストール済みSnap）
snap list

★検索
snap find <検索語>

★詳細情報
snap info <Snap名>

★インストール
sudo snap install <Snap名>

★更新
sudo snap refresh

★更新（特定Snap）
sudo snap refresh <Snap名>

★削除
sudo snap remove <Snap名>
</pre>