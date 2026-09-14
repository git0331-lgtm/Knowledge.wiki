ログイン<br>
```text
oqs1301!Medical
```

<br>ネットワーク（Identity）
```text
TEST
```

<br>ネットワーク（IPv4）
```text
192.168.151.45
```
```text
255.255.254.0
```
```text
192.168.150.1
```
```text
192.168.150.1
```

<br>ネットワーク（IPv6）
```text
無効
```

<br>共有
```text
リモートデスクトップ(D)
リモートデスクトップ　オン

☑を入れる（レガシーなVNCプロトコルを有効にする）
三本線 → パスワードを要求する(R)を選択

パスワード　0000
```

<br>電源管理
```text
画面のブランク　　　　　　しない
自動的に消費電力を抑える　オフ
自動サスペンド　　　　　　オフ
バッテリー残量を表示する　オン
```

<br>ディスプレイ
```text
解像度　　　1024×768(4:3)
```

<br>アップデートマネージャー
```text
アップデートの自動確認　　　　　　　　なし
セキュリティアップデートがあるとき　　すぐに表示
Ubuntuの新バージョンの通知　　　　　　なし
```

<br>パスワードなし実行
```text
sudo visudo
```
```text
oqs1301!Medical
```
```text
orcauser ALL=(ALL) NOPASSWD: ALL
orca ALL=(ALL) NOPASSWD: ALL
```

<br>端末起動時にホームディレクトリ
```text
echo "cd ~" >> ~/.bashrc
```

<br>起動画面（grub）
```text
sudo vi /etc/default/grub
```

```text
#add
GRUB_CMDLINE_LINUX_DEFAULT=""
GRUB_CMDLINE_LINUX="ipv6.disable=1"
```

```text
sudo update-grub
```

<br>マウントポイント
```text
sudo mkdir /mnt/share
```

<br>ルート権限
```text
sudo -i
```

<br>公開鍵
```text
wget https://ftp.orca.med.or.jp/pub/ubuntu/archive.key -O /etc/apt/keyrings/jma.asc && ls -l /etc/apt/keyrings/
```

<br>リポジトリ
```text
cd /etc/apt/sources.list.d/ && wget https://ftp.orca.med.or.jp/pub/ubuntu/jma-receipt-weborca-jammy10.list && ls -l ./
```

<br>aptバックグラウンド
```text
systemctl status apt-daily.service apt-daily-upgrade.service --no-pager
```

<br>更新
```text
apt -y update
```
```text
apt -y dist-upgrade
```

<br>SSH
```text
apt -y install ssh
```

<br>cifs
```text
apt -y install cifs-utils
```

<br>fstab
```text
sudo vi /etc/fstab
```
```text
#add
//192.168.151.30/share /mnt/share cifs iocharset=utf8,user=hiroumi,password=0000,uid=orcauser,gid=orcauser 0 0
#//192.168.151.30/req /mnt/onshi/req cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/res /mnt/onshi/res cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/face /mnt/onshi/face cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/pdf /mnt/onshi/pdf cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/ref /mnt/onshi/ref cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/almex /mnt/onshi/almex cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
```

<br>aptバックグラウンド
```text
systemctl status apt-daily.service apt-daily-upgrade.service --no-pager
```

<br>再起動
```text
sudo reboot
```

<br>ログイン
```text
oqs1301!Medical
```

<br>grub
```text
cat /sys/module/ipv6/parameters/disable
```

<br>WebORCA
```text
sudo apt install -y jma-receipt-weborca
```
```text
sudo weborca-install && sudo weborca-install -l
```

<br>空DB作成
```text
sudo /opt/jma/weborca/app/bin/jma-setup
```
```text
sudo systemctl restart postgresql.service && sudo systemctl status postgresql.service
```
```text
sudo systemctl restart jma-receipt-weborca && sudo systemctl status jma-receipt-weborca
```
```text
sudo reboot
```

<br>スキーマチェック
```text
cd /tmp/ && wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz && tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
```
```text
sudo bash jma-receipt-dbscmchk.sh
```
```text
sudo cp -p ./jma-receipt-dbscmchk.log /mnt/share
```

<br>既存dumpリストア
```text
sudo systemctl stop jma-receipt-weborca
```
```text
/tmp
```
```text
/opt/jma/weborca/app/bin/onpre_db_import.sh /tmp/<dumpファイル名>
```
```text
sudo /opt/jma/weborca/app/bin/jma-setup
```
```text
sudo systemctl restart postgresql.service && sudo systemctl status postgresql.service
```
```text
sudo systemctl restart jma-receipt-weborca && sudo systemctl status jma-receipt-weborca
```
```text
sudo reboot
```

<br>スキーマチェック
```text
cd /tmp/ && wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz && tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
```
```text
sudo bash jma-receipt-dbscmchk.sh
```
```text
sudo cp -p ./jma-receipt-dbscmchk.log /mnt/share
```

<br>cups
```text
sudo vi /etc/cups/cupsd.conf
```
```text
#add
MaxJobs 0
```

```text
sudo reboot
```

<br>プリンタ（Brother-MFC3780）
```text
https://support.brother.co.jp/j/b/downloadtop.aspx?c=jp&lang=ja&prod=mfcl3780cdw
```

```text
ls -ld /var/spool/lpd/mfcl3780cdw
```
```text
sudo mkdir -p /var/spool/lpd && sudo dpkg -i ~/ダウンロード/mfcl3780cdwpdrv-3.5.1-1.i386.deb
```

```text
sudo reboot
```

<br>A4
```text
192.168.151.252
```
```text
Brother MFCL3780CDW CUPS
```
```text
Brother_MFC-L3780CDW_ORCA_A4
```
```text
プロパティ → プリンターオプション → A4 Tray1 color → ジョブオプション → color
```
```text
テスト印刷
```

<br>A5
```text
192.168.151.252
```
```text
Brother MFCL3780CDW CUPS
```
```text
Brother_MFC-L3780CDW_ORCA_A5
```
```text
プロパティ → プリンターオプション → A5 MP Tray color → ジョブオプション → color
```
```text
テスト印刷
```

<br>日本語入力環境<br>
```text
sudo apt -y update && sudo apt -y install fcitx-mozc fcitx-dbus-status fcitx5-frontend-gtk4
```
```text
im-config -m && im-config -n fcitx && echo "----------" && im-config -m
```

<br>再起動<br>
```text
sudo reboot
```

<br>日本語入力環境
```text
fcitx-configtool
```
```text
キーボード-英語（US）→ - → + → ☑を外す（現在の言語のみ表示） → キーボード-日本語 → ^ → ×
```

<br>再起動<br>
```text
sudo reboot
```

<br>Chrome・拡張OSネイティブモジュール<br>
```text
https://www.google.com/intl/ja_jp/chrome/
```
```text
https://www.orcamo.co.jp/products/extensions.html
```
```text
sudo dpkg -i ~/ダウンロード/google-chrome-stable_current_amd64.deb
```
```text
sudo dpkg -i ~/ダウンロード/orcamo-cloud-extension_1.0.8_amd64.deb
```

<br>Chromeショートカット
```text
D="$(xdg-user-dir DESKTOP)"; A="$HOME/.local/share/applications/google-chrome-x11.desktop"; mkdir -p "$HOME/.local/share/applications" "$D" && cp /usr/share/applications/google-chrome.desktop "$A" && sed -i -e 's#^Exec=/usr/bin/google-chrome-stable %U$#Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11 %U#' -e 's#^Exec=/usr/bin/google-chrome-stable$#Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11#' -e 's#^Exec=/usr/bin/google-chrome-stable --incognito$#Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11 --incognito#' "$A" && cp "$A" "$D/google-chrome-x11.desktop" && chmod +x "$A" "$D/google-chrome-x11.desktop" && { gio set "$D/google-chrome-x11.desktop" metadata::trusted true 2>/dev/null || true; }
python3 -c 'import ast,subprocess; s="org.gnome.shell"; k="favorite-apps"; a="google-chrome-x11.desktop"; x=ast.literal_eval(subprocess.check_output(["gsettings","get",s,k],text=True)); x=x if a in x else x+[a]; subprocess.run(["gsettings","set",s,k,str(x)],check=True)'
```

```text
D="$(xdg-user-dir DESKTOP)"; A="$HOME/.local/share/applications/WebORCA.desktop"; mkdir -p "$HOME/.local/share/applications" "$D" && printf '%s\n' '[Desktop Entry]' 'Version=1.0' 'Name=WebORCA' 'Comment=WebORCA オンプレ版' 'Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11 --new-window "http://192.168.151.45:8000/?scale_mode=percent"' 'Terminal=false' 'Type=Application' 'Icon=google-chrome' 'Categories=Network;WebBrowser;' 'StartupNotify=true' > "$A" && cp "$A" "$D/WebORCA.desktop" && chmod +x "$A" "$D/WebORCA.desktop" && { gio set "$D/WebORCA.desktop" metadata::trusted true 2>/dev/null || true; }
python3 -c 'import ast,subprocess; s="org.gnome.shell"; k="favorite-apps"; a="WebORCA.desktop"; x=ast.literal_eval(subprocess.check_output(["gsettings","get",s,k],text=True)); x=x if a in x else x+[a]; subprocess.run(["gsettings","set",s,k,str(x)],check=True)'
```

```text
D="$(xdg-user-dir DESKTOP)"; A="$HOME/.local/share/applications/WebORCA-elepre.desktop"; mkdir -p "$HOME/.local/share/applications" "$D" && printf '%s\n' '[Desktop Entry]' 'Version=1.0' 'Name=処方入力画面' 'Comment=WebORCA 処方入力画面' 'Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11 --new-window "http://192.168.151.45:8000/elepre/?scale_mode=percent"' 'Terminal=false' 'Type=Application' 'Icon=google-chrome' 'Categories=Network;WebBrowser;' 'StartupNotify=true' > "$A" && cp "$A" "$D/WebORCA-elepre.desktop" && chmod +x "$A" "$D/WebORCA-elepre.desktop" && { gio set "$D/WebORCA-elepre.desktop" metadata::trusted true 2>/dev/null || true; } && python3 -c 'import ast,subprocess; s="org.gnome.shell"; k="favorite-apps"; a="WebORCA-elepre.desktop"; x=ast.literal_eval(subprocess.check_output(["gsettings","get",s,k],text=True).removeprefix("@as ")); x=x if a in x else x+[a]; subprocess.run(["gsettings","set",s,k,str(x)],check=True)'
```

```text
grep '^Exec=' "$HOME/.local/share/applications/google-chrome-x11.desktop" "$HOME/.local/share/applications/WebORCA.desktop"
```

<br>chrome起動<br><br>

設定
```text
http://192.168.151.45:8000/?scale_mode=percent
☆ → フォルダ その他のブックマーク → フォルダ ブックマークバー → 完了
保護されていない通信 → サイトの設定 → 安全でないコンテンツ → 許可する
```

<br>拡張機能追加
```text
https://chrome.google.com/webstore/detail/orcamo%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E6%8B%A1%E5%BC%B5/glokdofbfejoahcgamdejipijoecnlgf?hl=ja
```

<br>その他設定
```text
chrome://settings/content/pdfDocuments
```
```text
chrome://settings/downloads
```

```text
chrome://settings/content/automaticDownloads
```
```text
chrome://settings/content/popups
```
```text
192.168.151.45:8000
```

```text
chrome://settings/fonts
```
```text
Takaoゴシック
```
<br>chrome閉じる<br>
<br>chrome起動<br><br>

```text
歯車マーク
→ lp1 A4 → lp2 A5
→ デバックログ表示 オン
→ オンプレ オン（192.168.151.45）→ 完了 → 許可する
```

<br>レセ電ビューア
```text
mkdir ~/dbfile && sudo -i
```
```text
apt-get -y update && apt-get -y install jma-receview && exit
```

<br>Dock追加<br>
```text
お気に入り追加
```

<br>接続方法
```text
API + DBFile
DBFile
☑を入れる（起動時にサーバからDBFileを取得）
選択ボタン → /home/orcauser/dbfile
接続テスト
```

<br>chrome起動<br>

<br>ログイン<br>
```text
ormaster
```
```text
oqs1301!Medical
```
```text
chrome://password-manager/checkup
```

<br>91マスタ登録
```text
1001
```
```text
9999045
```
```text
JPN604219999045
```

<br>再ログイン<br>

<br>92マスタ更新
```text
キー取得
```

<br>再ログイン<br>

<br>92マスタ更新
```text
更新
```

医事業務
```text
プラグイン
```

<br>再ログイン<br>

<br>91マスタ登録
```text
1031
```
```text
lp1　指定帳票を割り当て
lp2　指定帳票を割り当て
```

<br>91マスタ登録
```text
2005
```
```text
レセプト・基本（１）
社保のOCR記載区分　　 → 0 OCR（入院外のみ）
国保のOCR記載区分　　 → 1 OCR（入院外のみ）
広域連合のOCR記載区分 → 1 OCR（入院外のみ）

レセ電
レセ電出力区分
社保　　 → 1 入院外のみ
国保　　 → 1 入院外のみ
広域連合 → 1 入院外のみ

ファイル出力先設定 → 5 クライアント保存
```

<br>91マスタ登録
```text
1010
```
0 マスター
```text
0001
クライアント保存可否　1 保存可
クライアント印刷　　　1 する
```

1 医師
```text
0001
00000000 ～ 99999999
doctor doctor doctor
12345678
ドクター
ドクター

専門家コード　　　　　選択
業務処理権限　　　　　全部に☑を入れる
簡易者権限　　　　　　管理者である
クライアント保存可否　1 保存可
クライアント印刷　　　する
```

<br>再ログイン<br>

<br>患者氏名変更
```text
ヒロウミ　ショウ
```
```text
廣海　将
```