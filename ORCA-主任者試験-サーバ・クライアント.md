<pre>
★Ubuntu
ログイン
oqs1301!Medical

設定（GUI）
ネットワーク（Identity）
TEST

ネットワーク（IPv4）
192.168.151.45
255.255.254.0
192.168.150.1
192.168.150.1

ネットワーク（IPv6）
無効

共有
リモートデスクトップ(D)
リモートデスクトップ　　　　　　　　　 オン
☑を入れる（レガシーなVNCプロトコルを有効にする）+ 三本線 → パスワードを要求する(R)を選択
パスワード　0000

電源管理
画面のブランク　　　　　　しない
自動的に消費電力を抑える　オフ
自動サスペンド　　　　　　オフ
バッテリー残量を表示する　オン

ディスプレイ
解像度　　　1024×768(4:3)

アップデートマネージャー
アップデートの自動確認　　　　　　　　なし
セキュリティアップデートがあるとき　　すぐに表示
Ubuntuの新バージョンの通知　　　　　　なし

★Ubuntu
パスワードなし実行
sudo visudo
orcauser  ALL=(ALL) NOPASSWD: ALL
orca  ALL=(ALL) NOPASSWD: ALL

端末起動時にホームディレクトリ
echo "cd ~" >> ~/.bashrc

起動画面（grub）
sudo vi /etc/default/grub

#add
GRUB_CMDLINE_LINUX_DEFAULT=""
GRUB_CMDLINE_LINUX="ipv6.disable=1"

sudo update-grub

マウントポイント
sudo mkdir /mnt/share

★WebORCAサーバ
ルート権限
sudo -i

公開鍵
wget https://ftp.orca.med.or.jp/pub/ubuntu/archive.key -O /etc/apt/keyrings/jma.asc && ls -l /etc/apt/keyrings/

リポジトリ
cd /etc/apt/sources.list.d/ && wget https://ftp.orca.med.or.jp/pub/ubuntu/jma-receipt-weborca-jammy10.list && ls -l ./

aptバックグラウンド
systemctl status apt-daily.service apt-daily-upgrade.service --no-pager

更新
apt -y update
apt -y dist-upgrade

★Ubuntu
SSH
apt -y install ssh

cifs
apt -y install cifs-utils

fstab
vi /etc/fstab
#add
//192.168.151.30/share /mnt/share cifs iocharset=utf8,user=hiroumi,password=0000,uid=orcauser,gid=orcauser 0 0
#//192.168.151.30/req /mnt/onshi/req cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/res /mnt/onshi/res cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/face /mnt/onshi/face cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/pdf /mnt/onshi/pdf cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/ref /mnt/onshi/ref cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/almex /mnt/onshi/almex cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0

aptバックグラウンド
systemctl status apt-daily.service apt-daily-upgrade.service --no-pager

再起動
reboot

★Ubuntu
ログイン
oqs1301!Medical

grub
cat /sys/module/ipv6/parameters/disable

★WebORCAサーバ
インストール
sudo apt install -y jma-receipt-weborca
sudo weborca-install && sudo weborca-install -l

空DB作成
sudo /opt/jma/weborca/app/bin/jma-setup
sudo systemctl restart postgresql.service && sudo systemctl status postgresql.service
sudo systemctl restart jma-receipt-weborca && sudo systemctl status jma-receipt-weborca
sudo reboot

スキーマチェック
cd /tmp/ && wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz && tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
sudo bash jma-receipt-dbscmchk.sh
sudo cp -p ./jma-receipt-dbscmchk.log /mnt/share

既存dumpリストア
sudo systemctl stop jma-receipt-weborca
mkdir /tmp/work

TeraTermコピー
/tmp/work

/opt/jma/weborca/app/bin/onpre_db_import.sh /tmp/work/<dumpファイル名>

sudo /opt/jma/weborca/app/bin/jma-setup
sudo systemctl restart postgresql.service && sudo systemctl status postgresql.service
sudo systemctl restart jma-receipt-weborca && sudo systemctl status jma-receipt-weborca
sudo reboot

スキーマチェック
cd /tmp/ && wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz && tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk
sudo bash jma-receipt-dbscmchk.sh
sudo cp -p ./jma-receipt-dbscmchk.log /mnt/share

cups
sudo vi /etc/cups/cupsd.conf
#add
MaxJobs 0

sudo reboot

★プリンタ
Brother-MFC3780
https://support.brother.co.jp/j/b/downloadtop.aspx?c=jp&lang=ja&prod=mfcl3780cdw

ls -ld /var/spool/lpd/mfcl3780cdw
sudo mkdir -p /var/spool/lpd && sudo dpkg -i ~/ダウンロード/mfcl3780cdwpdrv-3.5.1-1.i386.deb

sudo reboot

192.168.151.252
Brother MFCL3780CDW CUPS
Brother_MFC-L3780CDW_ORCA_A4
プロパティ → プリンターオプション → A4 Tray1 color → ジョブオプション → color

テスト印刷

192.168.151.252
Brother MFCL3780CDW CUPS
Brother_MFC-L3780CDW_ORCA_A5
プロパティ → プリンターオプション → A5 MP Tray mono → ジョブオプション → monochrome

テスト印刷

★WebORCAクライアント
sudo apt -y update && sudo apt -y install fcitx-mozc fcitx-dbus-status fcitx5-frontend-gtk4
im-config -m && im-config -n fcitx && echo "----------" && im-config -m
sudo reboot

fcitx-configtool
キーボード-英語（US）→ - → + → ☑を外す（現在の言語のみ表示） → キーボード-日本語 → ^ → ×

reboot

Chrome 64ビット.deb（Debian/Ubuntu用）
https://www.google.com/intl/ja_jp/chrome/

拡張OSネイティブモジュール
https://www.orcamo.co.jp/products/extensions.html

sudo dpkg -i ~/ダウンロード/google-chrome-stable_current_amd64.deb
sudo dpkg -i ~/ダウンロード/orcamo-cloud-extension_1.0.8_amd64.deb

Chromeショートカット
D="$(xdg-user-dir DESKTOP)"; A="$HOME/.local/share/applications/google-chrome-x11.desktop"; mkdir -p "$HOME/.local/share/applications" "$D" && cp /usr/share/applications/google-chrome.desktop "$A" && sed -i -e 's#^Exec=/usr/bin/google-chrome-stable %U$#Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11 %U#' -e 's#^Exec=/usr/bin/google-chrome-stable$#Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11#' -e 's#^Exec=/usr/bin/google-chrome-stable --incognito$#Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11 --incognito#' "$A" && cp "$A" "$D/google-chrome-x11.desktop" && chmod +x "$A" "$D/google-chrome-x11.desktop" && { gio set "$D/google-chrome-x11.desktop" metadata::trusted true 2>/dev/null || true; }
python3 -c 'import ast,subprocess; s="org.gnome.shell"; k="favorite-apps"; a="google-chrome-x11.desktop"; x=ast.literal_eval(subprocess.check_output(["gsettings","get",s,k],text=True)); x=x if a in x else x+[a]; subprocess.run(["gsettings","set",s,k,str(x)],check=True)'

D="$(xdg-user-dir DESKTOP)"; A="$HOME/.local/share/applications/WebORCA.desktop"; mkdir -p "$HOME/.local/share/applications" "$D" && printf '%s\n' '[Desktop Entry]' 'Version=1.0' 'Name=WebORCA' 'Comment=WebORCA オンプレ版' 'Exec=env GTK_IM_MODULE=fcitx /usr/bin/google-chrome-stable --ozone-platform=x11 --new-window "http://192.168.151.45:8000/?scale_mode=percent"' 'Terminal=false' 'Type=Application' 'Icon=google-chrome' 'Categories=Network;WebBrowser;' 'StartupNotify=true' > "$A" && cp "$A" "$D/WebORCA.desktop" && chmod +x "$A" "$D/WebORCA.desktop" && { gio set "$D/WebORCA.desktop" metadata::trusted true 2>/dev/null || true; }
python3 -c 'import ast,subprocess; s="org.gnome.shell"; k="favorite-apps"; a="WebORCA.desktop"; x=ast.literal_eval(subprocess.check_output(["gsettings","get",s,k],text=True)); x=x if a in x else x+[a]; subprocess.run(["gsettings","set",s,k,str(x)],check=True)'

grep '^Exec=' "$HOME/.local/share/applications/google-chrome-x11.desktop" "$HOME/.local/share/applications/WebORCA.desktop"

chrome起動
http://192.168.151.45:8000/?scale_mode=percent
☆ → フォルダ その他のブックマーク → フォルダ ブックマークバー → 完了
保護されていない通信 → サイトの設定 → 安全でないコンテンツ → 許可する

拡張機能追加
https://chrome.google.com/webstore/detail/orcamo%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E6%8B%A1%E5%BC%B5/glokdofbfejoahcgamdejipijoecnlgf?hl=ja

その他設定
chrome://settings/content/pdfDocuments
chrome://settings/downloads

chrome://settings/content/automaticDownloads
chrome://settings/content/popups
192.168.151.45:8000

chrome://settings/fonts
Takaoゴシック

歯車マーク
→ lp1 A4 → lp2 A5 
→ デバックログ表示 オン
→ オンプレ オン（192.168.151.45）→ 完了 → 許可する

Chrome閉じる

★レセ電ビューア
mkdir ~/dbfile && sudo -i
apt-get -y update && apt-get -y install jma-receview && exit

Dock追加
お気に入り追加

接続方法
API + DBFile

DBFile
☑を入れる（起動時にサーバからDBFileを取得）
選択ボタン → /home/orcauser/dbfile
接続テスト

レセ電ビューア閉じる

★WebORCAクライアント
Chrome起動

ormaster
oqs1301!Medical
ログイン → 保存

91マスタ登録
1001
9999045
JPN604219999045

再ログイン

92マスタ更新
キー取得

再ログイン

92マスタ更新
更新

プラグイン
プラグイン組み込み

再ログイン

91マスタ登録
1031
lp1　指定帳票を割り当て
lp2　指定帳票を割り当て

91マスタ登録
2005
レセプト・基本（１）
社保のOCR記載区分　　　　　 → 0 OCR（入院外のみ）
国保・広域連合のOCR記載区分 → 1 OCR（入院外のみ）

レセ電
レセ電出力区分 社保・国保・広域連合 → 1 入院外のみ
ファイル出力先設定 → 5 クライアント保存

91マスタ登録
1010
0 マスター
0001
クライアント保存可否　1 保存可
クライアント印刷　　　1 する

■1 医師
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
■

再ログイン

患者氏名変更
ヒロウミ　ショウ
廣海　将

21診療行為
登録 → 印刷
</pre>