<pre>
【指定ユーザーとしてコマンドを実行】

sudo -u orca コマンド
└─ 指定したコマンドを orca ユーザーとして実行


sudo -u orca bash -c 'コマンド'
└─ bashを orca ユーザーとして起動し、
   'コマンド' の中身をbashに解釈・実行させる
   例：>, >>, |, &&, ; などのシェル構文を含む処理

【rootとしてコマンドを実行】

sudo -i コマンド
└─ root のログイン環境で「コマンド」を実行
   └─ rootのログインシェルにコマンドを渡し、
      シェルの -c で実行する


sudo -i コマンド <引数>
└─ root のログイン環境で、
   「コマンド」に<引数>を渡して実行

   ※ <引数>を単独のコマンドとして実行する意味ではない
   ※ -u を指定していないため、実行ユーザーはroot


sudo bash -c 'コマンド'
└─ bashをrootとして起動し、
   'コマンド' の中身をbashに解釈・実行させる
   例：>, >>, |, &&, ; など
</pre>

<pre>
【指定ユーザーとしてシェルを起動】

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

【rootとしてシェルを起動】

sudo -i
└─ root のログインシェルを起動
   ├─ 実行ユーザー → root
   ├─ $HOME → /root
   ├─ 現在地 → /root
   └─ rootとして対話的に作業
</pre>

<pre>
【全体の使い分け】

■ 単発のコマンドを別ユーザーで実行
sudo -u orca コマンド


■ シェル構文を含む処理を別ユーザーで実行
sudo -u orca bash -c 'コマンド'


■ orcaユーザーとして対話的に作業
sudo -u orca -i


■ orcaとしてbashを起動するが、現在地は維持
sudo -u orca -H bash


■ rootとして対話的に作業
sudo -i


■ rootのログイン環境で単発コマンドを実行
sudo -i コマンド


■ シェル構文を含む処理をrootで実行
sudo bash -c 'コマンド'
</pre>