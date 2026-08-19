<pre>
★インストール（ローカルパッケージ）
sudo dpkg -i <.deb>

指定した.debをdpkgが直接展開・設定
不足している依存パッケージをリポジトリから自動取得しない

★展開（ローカルパッケージ）
sudo dpkg -x <.deb> <展開先>
</pre>

<pre>
★debconf再設定（インストール済みパッケージ）
sudo dpkg-reconfigure <パッケージ名>

初回インストール時と同様の設定質問を再実行

★設定完了（展開済み・未設定パッケージ）
sudo dpkg --configure -a <パッケージ名>

未設定のまま残っているパッケージの設定をまとめて行う
</pre>

<pre>
★確認（パッケージ状態）
dpkg -s <パッケージ名> or <検索パターン>

dpkgデータベースに登録されている指定パッケージの詳細な状態を表示
Status: install ok installed（インストール対象として選択されている・重大な異常状態ではない・展開・設定が完了している）

★確認
apkg -l <パッケージ名>

パッケージの簡易状態を一覧形式で表示
パッケージ名・バージョン・アーキテクチャ・説明
ii（インストールを希望・現在も正常にインストール済み）

★確認（パッケージ配置ファイル）
dpkg -L <パッケージ名>

★確認（ファイルが属するパッケージ）
dpkg -S <ファイルパス> or <検索パターン>
</pre>

<pre>
★ログ
/var/log/dpkg.log

APTから操作した場合でも、最後にdpkgが実行した個々のパッケージ処理のログ

★時系列
zgrep -hE ' (install|upgrade) network-manager(:amd64)? ' /var/log/dpkg.log* 2>/dev/null | sort

2024-09-11 14:20:40 install network-manager:amd64 <none> 1.36.6-0ubuntu2
2026-08-07 13:41:45 upgrade network-manager:amd64 1.36.6-0ubuntu2 1.36.6-0ubuntu2.4

1行名
未インストール状態から1.36.6-0ubuntu2をインストール
none → install

2行名
バージョンアップ
2.0 → 2.4
</pre>