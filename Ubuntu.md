```Charps
OSインストール

$sudo apt install ssh net-tools（あとはSShで作業）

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


ipv6を無効化（下記記事を参考）
・/etc/default/grub を編集

＄ vi /etc/default/grub
以下の変数の値に、次の文言を追加する。
GRUB_CMDLINE_LINUX_DEFAULT="ipv6.disable=1"
GRUB_CMDLINE_LINUX="ipv6.disable=1"

保存してgrub を更新する
$ sudo update-grub

その後OSを再起動。

※　GRUB_CMDLINE_LINUX_DEFAULTに、既に他の値が入っている場合、スペース区切りでつなげてよい。
ex.　GRUB_CMDLINE_LINUX_DEFAULT="quiet splash ipv6.disable=1"

 
vncを利用できるようにvino serverの暗号化をオフ
$ gsettings set org.gnome.Vino require-encryption false

適宜jma-receiptの手順書通りにインストール進める

プリンタドライバを入れる
画面のロック（時間が経つとログイン画面に戻るやつ）を無効にする
設定＞プライバシー＞画面ロック

他、必要に応じて