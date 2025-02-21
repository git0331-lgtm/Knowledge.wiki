```Charps
OSインストール
https://releases.ubuntu.com/22.04/

※ 不具合
GUIログイン直後フリーズ

Kernelが原因
3バージョンで発生確認
5.19.0-32-generic 5.19.0.38-generic 5.19.0.43-generic　

ログイン画面 ctrl + alt + F2 CUI画面へ移動可能
古いバージョンのkernelインストール
OS再起動

grubファイルを修正するより推奨
起動時にESCキーでメニューを出す方が楽
古いバージョンのKernelでbootすればよい

5.15.0-25-generic で 正常動作確認
※ Hyper-V が原因の可能性あり

grubのconfigを”規則に従って”修正する方法を調べるのは手間
当該VerのKernelパッケージを全部削除
結果、5.15.0-25-generic になった

どこが境目か調べれば、リリースノートみて何のモジュールが悪さしているか分かりそう、、



sudo apt install ssh net-tools

sudo passwd root

visudo
orca  ALL=(ALL) NOPASSWD: ALL

echo "cd ~" >> ~/.bashrc

sudo vi /etc/default/grub
#GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"

sudo update-grub

sudo vi /etc/default/grub
GRUB_CMDLINE_LINUX_DEFAULT="ipv6.disable=1"
GRUB_CMDLINE_LINUX="ipv6.disable=1"

※スペース区切りでも問題なし
ex. GRUB_CMDLINE_LINUX_DEFAULT="quiet splash ipv6.disable=1"

sudo update-grub

sudo gedit /etc/cups/cupsd.conf
MaxJobs 0
sudo systemctl restart cups
sudo systemctl status cups

gsettings set org.gnome.Vino require-encryption false

OS再起動

WebORCAインストール
プリンタ設定や画面のロックなど・・・