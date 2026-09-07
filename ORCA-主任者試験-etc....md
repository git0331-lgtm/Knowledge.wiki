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

<br>★旧ORCA（～Ubuntu20.04）
ORCA停止
```text
sudo systemctl stop jma-receipt.service
```
ORCA起動
```text
sudo systemctl start jma-receipt.service
```
ORCA再起動
```text
sudo systemctl restart jma-receipt.service
```
ORCA状態
```text
sudo systemctl status jma-receipt.service
```

<br>claim起動・停止
```text
sudo dpkg-reconfigure jma-receipt
```

<br>jma-receipt-pusher停止
```text
sudo systemctl stop jma-receipt-pusher
```
jma-receipt-pusher起動
```text
sudo systemctl start jma-receipt-pusher
```
jma-receipt-pusher再起動
```text
sudo systemctl restart jma-receipt-pusher
```
jma-receipt-pusher状態
```text
sudo systemctl status jma-receipt-weborca
```
```text
ps aux | grep pusher
```

<br>バックアップ
```text
pg_dump -O orca > XXX.back
```
```text
sudo -u orca pg_dump -Fc orca > XXX.dump
```
圧縮
```text
tar -zcf XXX.tgz XXX.back
```
DB削除
```text
dropdb orca
```
DB作成
```text
sudo jma-setup -n
```
解凍
```text
tar -zvxf XXX.tgz
```
リストア
```text
psql -e orca < XXX.back
```
```text
sudo -u orca pg_restore -x -O -d orca XXX.dump
```
```text
pg_restore: [archiver (db)] Error while PROCESSING TOC:
pg_restore: [archiver (db)] Error from TOC entry 4935; 0 0 COMMENT EXTENSION plpgsql
pg_restore: [archiver (db)] could not execute query: ERROR:  must be owner of extension plpgsql
    Command was: COMMENT ON EXTENSION plpgsql IS 'PL/pgSQL procedural language';

WARNING: errors ignored on restore: 1
```
DBセットアップ
```text
sudo jma-setup
```
スキーマチェック
```text
cd /tmp && rm -f jma-receipt-dbscmchk.tgz && rm -rf jma-receipt-dbscmchk
```
```text
wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz
```
```text
tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
```
```text
sudo bash jma-receipt-dbscmchk.sh
```

<br>主従同期
```text
/etc/jma-receipt/dbgroup.inc
```
起動・停止
```text
sudo dpkg-reconfigure jma-receipt
```
全データ同期
```text
bash /usr/lib/jma-receipt/bin/jma-dbsync.sh -v -allsync
```