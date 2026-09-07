★サーバ基本情報
```text
ubuntu2204
orcauser
oqs1301!Medical
```

<br>★マウント
```text
df && sudo mount -t cifs //192.168.151.30/share /mnt/share/ -o 'username=hiroumi' && df
```
```text
sudo umount /mnt/share && df
```

<br>★空DB作成
```text
sudo /opt/jma/weborca/app/bin/jma-setup
```
```text
sudo systemctl restart jma-receipt-weborca && sudo systemctl status jma-receipt-weborca
```
```text
sudo reboot
```

<br>★ormasterパスワード設定
```text
sudo systemctl restart postgresql.service && sudo systemctl restart jma-receipt-weborca.service
```
```text
sudo -u orca /opt/jma/weborca/app/bin/passwd_store.sh
```
```text
oqs1301!Medical
```

<br>★バックアップ
```text
mkdir ~/work
```
```text
sudo systemctl stop jma-receipt-weborca
```
```text
sudo -u orca pg_dump -Fc orca > XXXXX.dump
```

暗号化
```text
mkdir ~/work
```
```text
cp <dumpファイル名> ~/work
```
```text
gpg --no-symkey-cache -c ~/work/<dumpファイル名>
```

複合
```text
cp -pr ~/work /tmp
```
```text
gpg --no-symkey-cache -o /tmp/<復号後ファイル名> -d /tmp/work/<gpgファイル名>
```

<br>★autovacuum
```text
sudo vi /etc/postgresql/バージョン番号/main/postgresql.conf
```
```text
#autovacuum = on → autovacuum = off
```

<br>★スクリーンショット（キーボード）
```text
PrintScreenキー<br>
```
```text
保存先 : cd /home/orcauser/ピクチャ/スクリーンショット/
```

<br>★スクリーンショット（コマンド）<br>
<br>インストール
```text
sudo apt update
```
```text
sudo apt install gnome-screenshot
```

<br>5秒後に全画面
```text
gnome-screenshot -d 5
```
```text
保存先 : cd /home/orcauser/ピクチャ/
```

<br>ウィンドウ（選択してTeraTerm実行）
```text
gnome-screenshot -w
```
```text
保存先 : cd /home/orcauser/ピクチャ/
```

<br>★圧縮
```text
zip 圧縮ファイル名　対象ファイル
-j ファイルのみ圧縮（パス不要）
-r フォルダごと圧縮
```
```
tar -zcf 圧縮ファイル名　対象ファイル
```

<br>★解凍
```text
unzip -l <.zipファイル>
```
```text
gzip -dk <.gzファイル>
```
```text
tar -xvzf <.tgzファイル>
```

<br>★Brother-MFC3780（lp2 A5横）
```text
sudo lpadmin -p lp2 -o PageSize=A5 -o orientation-requested-default=4
```
```text
orientation-requested-default=4 → 横向き、90度回転
```

<br>★Canon TS7630 series
```text
https://canon.jp/support/software/os?pr=6207
```

```text
tar -zvxf cnijfilter2-6.90-1-deb.tar.gz
```
```text
sudo dpkg -i ./cnijfilter2-6.90-1-deb/packages/cnijfilter2_6.90-1_amd64.deb
```
```text
sudo reboot
```

```text
192.168.151.253
```
```text
Canon TS7630 series Ver.6.90
```
```text
Canon_TS7630_ORCA_A4
```
```text
何もしない
```
```text
Canon_TS7630_ORCA_A5
```
```text
プロパティ → プリンターオプション → ☑を入れる（モノクロ印刷）→ 用紙サイズ: A5
```

```text
lpstat -p && lpstat -v
```

<br>★20auto-upgrades
```text
sudo vi /etc/apt/apt.conf.d/20auto-upgrades
```
```text
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Download-Upgradeable-Packages "0";
APT::Periodic::AutocleanInterval "0";
APT::Periodic::Unattended-Upgrade "0";
```

<br>★Chromeショートカット
```text
cp /usr/share/applications/google-chrome.desktop ~/デスクトップ
```
```text
起動を許可する
```

<br>★Ultra VNC
```text
Options → Display → ☑を入れる（GNOME Remote Desttop QEMU） → Save
```

<br>★フォルダ作成
```text
sudo mkdir /mnt/onshi
```

```text
sudo mkdir /mnt/onshi/req
```
```text
sudo mkdir /mnt/onshi/res
```
```text
sudo mkdir /mnt/onshi/face
```
```text
sudo mkdir /mnt/onshi/pdf
```
```text
sudo mkdir /mnt/onshi/bak
```
```text
sudo mkdir /mnt/onshi/ref
```
```text
sudo mkdir /mnt/onshi/almex
```

```text
sudo chown orca.orca /mnt/onshi/*
```