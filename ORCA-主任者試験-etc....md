```text
★サーバ基本情報
ubuntu2204
orcauser
oqs1301!Medical

★マウント
df && sudo mount -t cifs //192.168.151.30/share /mnt/share/ -o 'username=hiroumi' && df
sudo umount /mnt/share && df

★空DB作成
sudo /opt/jma/weborca/app/bin/jma-setup
sudo systemctl restart jma-receipt-weborca && sudo systemctl status jma-receipt-weborca
sudo reboot

★ormasterパスワード設定
sudo systemctl restart postgresql.service && sudo systemctl restart jma-receipt-weborca.service
sudo -u orca /opt/jma/weborca/app/bin/passwd_store.sh
oqs1301!Medical

★バックアップ
mkdir ~/work
sudo systemctl stop jma-receipt-weborca
sudo -u orca pg_dump -Fc orca > XXXXX.dump

暗号化
mkdir ~/work
cp <dumpファイル名> ~/work
gpg --no-symkey-cache -c ~/work/<dumpファイル名>

複合
cp -pr ~/work /tmp
gpg --no-symkey-cache -o /tmp/<復号後ファイル名> -d /tmp/work/<gpgファイル名>

★autovacuum
sudo vi /etc/postgresql/バージョン番号/main/postgresql.conf
#autovacuum = on → autovacuum = off

★スクリーンショット（キーボード）
PrintScreenキー
保存先 : cd /home/orcauser/ピクチャ/スクリーンショット/

★スクリーンショット（コマンド）
sudo apt update
sudo apt install gnome-screenshot

5秒後に全画面
gnome-screenshot -d 5
保存先 : cd /home/orcauser/ピクチャ/

ウィンドウ（選択してTeraTerm実行）
gnome-screenshot -w
保存先 : cd /home/orcauser/ピクチャ/

★解凍
unzip <.zipファイル>
gzip -dk <.gzファイル>

★Brother-MFC3780（lp2 A5横）
sudo lpadmin -p lp2 -o PageSize=A5 -o orientation-requested-default=4
orientation-requested-default=4（横向き、90度回転）

★Canon TS7630 series
https://canon.jp/support/software/os?pr=6207

tar -zvxf cnijfilter2-6.90-1-deb.tar.gz
sudo dpkg -i ./cnijfilter2-6.90-1-deb/packages/cnijfilter2_6.90-1_amd64.deb

sudo systemctl restart cups && sudo systemctl status cups
or
sudo reboot

192.168.151.253
Canon TS7630 series Ver.6.90

Canon_TS7630_ORCA_A4
何もしない

Canon_TS7630_ORCA_A5
プロパティ → プリンターオプション → ☑を入れる（モノクロ印刷）→ 用紙サイズ: A5

lpstat -p && lpstat -v

★20auto-upgrades
sudo vi /etc/apt/apt.conf.d/20auto-upgrades
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Download-Upgradeable-Packages "0";
APT::Periodic::AutocleanInterval "0";
APT::Periodic::Unattended-Upgrade "0";

★Chromeショートカット
cp /usr/share/applications/google-chrome.desktop ~/デスクトップ
起動を許可する

★Ultra VNC
UltraVNC_1824_x64_Setup.exe
192.168.150.45
Options → Display → ☑を入れる（GNOME Remote Desttop QEMU） → Save
0000

★フォルダ作成
sudo mkdir /mnt/onshi

sudo mkdir /mnt/onshi/req
sudo mkdir /mnt/onshi/res
sudo mkdir /mnt/onshi/face
sudo mkdir /mnt/onshi/pdf
sudo mkdir /mnt/onshi/bak
sudo mkdir /mnt/onshi/ref
sudo mkdir /mnt/onshi/almex

sudo chown orca.orca /mnt/onshi/*
```