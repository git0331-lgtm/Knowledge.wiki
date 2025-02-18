```Charps
OSインストール
https://releases.ubuntu.com/22.04/

Hyper-V環境でのインストール　
インストール後再起動してGUIログイン直後にいきなりフリーズする

Kernelの不具合の様子 
3バージョンでの発生を確認
kernel : 5.19.0-32-generic | 5.19.0.38-generic　| 5.19.0.43-generic　

ログイン画面になったらctrl + alt + F2 でCUI画面へ移動することは可能
古いバージョンのkernelを入れ、OS再起動

grubファイルを修正するよりは起動時にESCキーでメニューを出す方が楽なので推奨　
ちょっと古いバージョンのKernelでbootすればよい。

5.15.0-25-generic で正常動作を確認
※Kernelの不具合ではなくなにか増えた機能とHyper-Vとの問題の可能性もあり

grubのconfigを”規則に従って”修正する方法を調べるのは手間
当該VerのKernelパッケージを全部削除
結果、5.15.0-25-generic になった

どこが境目か調べれば、リリースノートみて何のモジュールが悪さしているか分かりそう、、



$sudo apt install ssh net-tools
(あとはsshで作業）

rootユーザにパスワード設定
sudo passwd root

visudo
orca  ALL=(ALL) NOPASSWD: ALL

ログイン後のディレクトリがホームディレクトリになるように設定
$ echo "cd ~" >> ~/.bashrc

起動画面を表示するように変更
$ sudo vi /etc/default/grub

以下の行をコメントアウト。
#GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"

保存してgrub を更新する
$ sudo update-grub

ipv6を無効化
・/etc/default/grub を編集

＄ vi /etc/default/grub
GRUB_CMDLINE_LINUX_DEFAULT="ipv6.disable=1"
GRUB_CMDLINE_LINUX="ipv6.disable=1"

※スペース区切りでつなげても良い
ex. GRUB_CMDLINE_LINUX_DEFAULT="quiet splash ipv6.disable=1"

保存してgrub を更新する
$ sudo update-grub

OS再起動

vncを利用できるようにvino serverの暗号化をオフ
$ gsettings set org.gnome.Vino require-encryption false

あとは、jma-receiptの手順書通りにインストール進める
プリンタ設定や画面のロック等、適宜必要に応じて