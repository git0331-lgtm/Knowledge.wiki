<pre>
sudo -u orca コマンド
└─ 指定したコマンドを orca ユーザーとして実行


sudo -u orca bash -c 'コマンド'
└─ bashを orca ユーザーとして起動し、
   'コマンド' の中身をbashに解釈・実行させる
   例：>, >>, |, &&, ; などのシェル構文を含む処理


sudo -u orca -i
└─ orca のログインシェルを起動
   ├─ 実行ユーザー → orca
   ├─ $HOME → orca のホーム
   ├─ 現在地 → orca のホームへ移動
   └─ orca として対話的に作業


sudo -u orca -H bash
└─ orca としてbashを起動
   ├─ 実行ユーザー → orca
   ├─ $HOME → orca のホーム
   └─ 現在地 → 元の現在地を維持

   ※ Ubuntu 22.04の標準的なsudo設定では、
      -Hなしでも $HOME がorca側になるため、
      -Hを付けても結果が同じになることが多い


sudo -i orca
└─ root のログイン環境で「orca」というコマンドを実行

   ※ orcaユーザーになる意味ではない
   ※ 今回はGNOME Orcaスクリーンリーダーが実行された


sudo -i orca コマンド
└─ root のログイン環境で
   「orca」というコマンドに「コマンド」という引数を渡して実行

   ※ orcaユーザーとして「コマンド」を実行する意味ではない


sudo bash -c 'コマンド'
└─ bashをrootとして起動し、
   'コマンド' の中身をbashに解釈・実行させる
   例：>, >>, |, &&, ; など
</pre>