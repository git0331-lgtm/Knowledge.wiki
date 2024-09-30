1 068 396 334
https://11.gigafile.nu/1006-c2b15ed7db9ba633c3e358a83afa18af1

スクショ
@echo off
start /WAIT "Snipping Tool" "C:\Windows\System32\SnippingTool.exe" /clip
start mspaint.exe

SSH
@echo off
"C:\Program Files (x86)\teraterm\ttermpro.exe" 10.0.139.0 /auth=publickey /user=or-mainte /passwd=orca /keyfile="C:\MNW\id_rsa"

cron
cd /etc/cron.d/
sudo vi program-update && sudo chmod 644 program-update

10 1 * * * orca bash /home/orca/auto-program-update.sh
(毎日、深夜1時10分に実行)

その他
powershell -windowstyle hidden -command start cmd -verb runas

mnworca@gmail.com

▲重要：注意
・Chrome拡張更新時に「ORCAMOクラウド拡張が無効になりました再度有効にするには次の新しい権限を許可してください」
が表示される場合がありますので「権限を許可」をクリックしてください。

「権限を許可」をおこなわなかった場合、拡張機能が無効となり、
日本語入力自動ON/OFFやダイレクト印刷が正しく動作しなくなります。

拡張機能が有効になっているかどうかはChrome右上にある設定メニューより
「その他のツール」−「拡張機能」より確認が可能です。

■アップデート方法
・Chrome拡張については、順次自動で更新されます。
手動で更新したい場合は、Chromeのアドレスバーに chrome://extensions を入力し、
デベロッパーモードをONにして「更新」ボタンをクリックしていただくと更新が可能です。

社内AnyDesk
アドレス：7520465
パスワード：mnw20210818

アドレス：436059964
パスワード：Fukuoka6020

scp file.txt orca@192.168.5.45:/home/orca

SELECT datname, pg_size_pretty(pg_database_size(datname)) FROM pg_database;

・レセ電ビューア文字化け
C:/Users/user/AppData/Roaming/.receview/receview.conf

・OS情報
cat /etc/lsb-release
arch

・SHA
certutil -hashfile "C:\Users\user\Desktop\id_rsa.pub"

・dump
pg_dump -O --exclude-table=除外するテーブル名

【パール/医療機関向けポータルサイト】
info@pearl-skin.jp
pearlskin

【dumpファイル】
sudo -u orca pg_dump -Fc orca > MNW.dump
sudo -u orca pg_restore -x -O -d orca MNW.dump


【Ubuntu20.04】
$sudo vi /etc/default/grub
#GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"

$ echo "cd ~" >> ~/.bashrc

#includedir /etc/sudoers.d
orca ALL=(ALL) NOPASSWD: ALL


【Ubuntu16.04ネットワーク設定】
/etc/hosts
/etc/network/interfaces
/etc/postgresql/9.5/main/pg_hba.conf

scp ./MNW.tgz orca@192.168.1.188:/home/orca

【Ubuntu18.04 DNS】
/etc/resolv.conf -> ../run/systemd/resolve/stub-resolv.conf
→ namserver 127.0.0.53（systemd-resolve サービスが127.0.0.53の53番ポートで待ち受け）

/run/systemd/resolve/resolv.conf（サービスが参照するDNSサーバーのIPアドレス）
ここに記載されるIPアドレスは、DHCPサーバーから取得したものや、デスクトップ版ならGUIで設定したもの、
サーバー版なら「/etc/netplan/」以下のYAMLファイルに記述したもの、そして「/etc/systemd/resolved.conf」で設定したもの

systemd-resolve --status（systemd-resolveが問い合わせるネームサーバーのIPアドレスの確認）


【UTF8のDB作成】
sudo vi /etc/jma-receipt/db.conf
DBENCODING="UTF-8"

sudo jma-setup --noinstall
sudo jma-setup


【ORCAVer5.1バージョンアップ作業】
sudo dpkg-reconfigure jma-receipt
wget --user=ijibu --password=JuAjxeXJPD ftp://medicalnetwork.co.jp/P_nagano/Orca51Update.tgz
wget --user=ijibu --password=JuAjxeXJPD ftp://medicalnetwork.co.jp/P_ito/new_install-fukuoka.sh
tar -zvxf /home/orca/Orca51Update.tgz
bash Orca51Update/AllInOne.sh
bash /usr/lib/jma-receipt/bin/jma-dbsync.sh -v -allsync

【tcpポート】
sudo tcpdump -nn -i eth0 host 192.168.1.157 and tcp port 7777

【ポート受信データ】
nc -lp 7777

【VM圧縮】
sudo vmware-toolbox-cmd disk shrink /


【カスタマイズ帳票】
CBLファイルを「/usr/local/site-jma-receipt/cobol」
INCファイルを「/usr/local/site-jma-receipt/cobol/copy」
redファイルを「/usr/local/site-jma-receipt/form/」


【ゲストOS容量拡大】ex./dev/sda2

1.VMware Workstation 16 Playerにて30GB拡張

2.$ sudo parted /dev/sda

3.(parted) resizepart 2 → y 100%
※拡張した30GBがsda2のパーティションに空き容量として表示されていたのでresizepart 2を実行しました。

4.$ sudo resize2fs /dev/sda2
※作業前に(parted) p freeにてファイルシステムがext3だったのと、ファイルシステムを拡張したくて上記を実行しました。

$ df -h
※/dev/sda2のサイズが140Gから169Gに増えている事を確認しました。


【jma-receipt-pusher稼働状況確認・自動起動・再起動や停止】
orca@ubuntu16:~$ sudo supervisorctl status pusher
pusher                           RUNNING   pid 4120, uptime 0:00:25

orca@ubuntu16:~$ ps aux | grep pusher
orca       4120  0.0  0.2 344948  8816 ?        Sl   20:00   0:00 /usr/lib/jma-receipt-pusher/sbin/pusher -host=0.0.0.0 -port=9400 -auth=false -config-path=/etc/jma-receipt/pusher.yml
orca       4875  
supervisorを自動起動に設定すれば良いのではないかと思い以下のコマンドを実行しました。
$ sudo systemctl enable supervisor.service

sudo supervisorctl (stop・start・restart) pusher

【rabbitmq・jma-receipt-pusher再インストール】
sudo apt-get purge rabbitmq-server
sudo apt-get update
sudo apt-get install rabbitmq-server

sudo apt-get purge jma-receipt-pusher
sudo apt-get update
sudo apt-get install jma-receipt-pusher

【onshi-toolsアンインストール】
sudo apt-get remove --purge onshi-tools

【posgreSQLバックアップ・リストア】
pg_dump -O orca > hogehoge.ttt
pg_dump -O orca -t tbl_syskanri > tbl_syskanri.ttt
psql -e orca < tbl_syskanri.ttt
drop table name,name,name.... (cascade) ;
drop index name,name,name.... (cascade) ;


【ORCAスキーマチェック】
wget https://ftp.orca.med.or.jp/pub/receipt/ubuntu/misc/jma-dbconvert-20200417.tar.gz
tar zxvf jma-dbconvert-20200417.tar.gz
cd jma-dbconvert-20200417/
sudo -u orca ./jma-dbconvert.sh -t
sudo -u orca ./jma-dbconvert.sh 


【保険者マスタ更新】
sudo -u orca /home/orca/jma-master/jma-master-setup/jma-master-setup -r -m 9 1

【ページキャッシュ削除】
echo 1 >/proc/sys/vm/drop_caches

【薬情設定】
sudo chown orca:orca /usr/lib/jma-receipt/scripts
sudo chown root:root /usr/lib/jma-receipt/scripts

【Windowsウィンドウ移動】
Alt + Space → M

【全テーブル・データ数】
SELECT T2.relname 
     , T2.reltuples  
FROM pg_stat_user_tables AS T1 
INNER JOIN pg_class AS T2 
  ON T1.relname = T2.relname 
ORDER BY T2.relname;

【画像範囲選択】
Shift Windows s

【ペイント】
mspaint

【エクスプローラー】
explorer.exe

【weプログラムのプロセス削除】
sudo kill -9 $(ps axuww | grep we0 | grep -v -e weserver -e grep | awk '{print $2}' | tr '\n' ' ')

【マウント関連】
OPTION="-o username=orca,password=orca,gid=1000,uid=1000,vers=2.1" 

【HyperV・VMWare切り替え】
bcdedit /set hypervisorlaunchtype auto(Hyper V使用)
bcdedit /set hypervisorlaunchtype off(VMware使用)

【リポジトリのリスト表示】
cat yum repolist

【Redhatのバージョン表示】
cat /etc/redhat-release

【ftpサービス確認】
service vsftpd status

【ftp設定ファイル】
/etc/vsftpd/vsftpd.conf

chrome://flags/#download-bubble

【アップデート】
update-manager
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Download-Upgradeable-Packages "0";
APT::Periodic::AutocleanInterval "0";
APT::Periodic::Unattended-Upgrade "0";

手動による各種パッケージの更新方法
 1. $ sudo apt-get update
 2. $ sudo apt-get dist-upgrade
 3. サーバマシンの再起動 
 
 
 表示されているエラーダイアログは、サイバートラスト社の証明書更新アプリに関するエラーのようです。
下記の対処法を実施お願いいたします。
************
手順
1.下記ファイル削除
<ユーザ名>\AppData\Roaming\CybertrustMPKIClient\UpdateCertificateList.xml
2.MPKIアンインストール
※コンパネ>プログラムのアンインストール>CybertrustManagedPKIClientアンインストール
3.MPKI再インストール
4.資格確認PC再起動
5.MPKIクライアントの起動時に「Tasktrayform」エラー発生しないことを確認
※タスクトレイにある「CybertrustManagedPKIClient」右クリックで証明書更新を選択後
登録されている証明書の一覧があること、また有効期限も確認
6.UpdateCertificateList.xmlが生成され、PC再起動のたびに更新日時が更新されることを確認
*************
上記で解決しない場合、再度ご連絡お願いいたします。

sudo -u orca pg_restore -x -O -d orca MNW.dump
