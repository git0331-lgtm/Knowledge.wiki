【テーブル関連】
TBL_HKNNUM
TBL_SEIKYU_MAIN
TBL_SEIKYU_KOH
TBL_SEIKYU_ETC

TBL_KOHSKY

・スキーマのみバックアップ
pg_dump -t -s [テーブル名] [DB名] > [ファイル.sql]

・スキーマとデータをバックアップ
pg_dump -t [テーブル名] [DB名] > [ファイル.sql]
pg_dump -t TBL_HKNNUM orca > TBL_HKNNUM.sql

・特定のテーブルを削除
drop table [テーブル名];
drop table TBL_HKNNUM;

・特定のテーブルが入ったsqlファイルリストア
psql -d [DB名] < [ファイル.sql]
psql -d orca < TBL_HKNNUM.sql

・スキーマチェック
cd /tmp && rm -f jma-receipt-dbscmchk.tgz && rm -rf jma-receipt-dbscmchk && wget https://ftp.orca.med.or.jp/pub/etc/jma-receipt-dbscmchk.tgz && tar xvzf jma-receipt-dbscmchk.tgz && cd jma-receipt-dbscmchk && sudo bash jma-receipt-dbscmchk.sh

・ex
pg_dump -t TBL_HKNNUM orca > TBL_HKNNUM.sql
pg_dump -t TBL_KOHSKY orca > TBL_KOHSKY.sql


【ひな形データ(MNW.dump)の更新】
１．現環境削除 ~ ひな形データリストア
ls -alt | grep MNW && sudo rm MNW.* && echo "*****" && ls -alt | grep MNW
sudo systemctl stop jma-receipt-weborca.service && dropdb orca &&  sudo jma-setup -n && cp -p MNW.dump /tmp && /opt/jma/weborca/app/bin/onpre_db_import.sh /tmp/MNW.dump && sudo /opt/jma/weborca/app/bin/jma-setup && sudo systemctl restart jma-receipt-weborca.service && sudo weborca-install && sudo systemctl restart jma-receipt-weborca.service

２．更新作業
ORCAにログインし、更新

３．新ひな形データ・公費テーブルバックアップ
ls -alt | grep MNW && sudo rm MNW.* && echo "*****" && ls -alt | grep MNW && ls -alt | grep TBL_HKNUM && sudo rm TBL_HKNUM* && echo "*****" && ls -alt | grep TBL_HKNUM*
sudo -u orca pg_dump -Fc orca > MNW.dump && pg_dump -t TBL_HKNNUM orca > TBL_HKNNUM.sql