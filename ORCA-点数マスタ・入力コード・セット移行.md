```charps
【ORCA5.1以降のDB仕様】 
点数マスタテーブルが、publicスキーマではなく、masterスキーマにある
master.tbl_tensu_master が実体

【点数マスタ、入力コード、セット移行】
両環境のバックアップ取得
パッチ適応状況・マスタ更新状況を同じにする

環境A : テーブル単位バックアップ
$ pg_dump -O -t tbl_inputcd orca > tbl_inputcd.dump

$ pg_dump -O -t tbl_inputset orca > tbl_inputset.dump

$ pg_dump -O -t tbl_tensuplus orca > tbl_tensuplus.dump

$ pg_dump -O -t tbl_tensuplus2 orca > tbl_tensuplus2.dump

$ pg_dump -O -t tbl_tensu_price orca > tbl_tensu_price.dump

$ pg_dump -O -t tbl_tensu_user orca > tbl_tensu_user.dump

$ pg_dump -O -t tbl_userbyomei orca > tbl_userbyomei.dump

$ pg_dump -O -t master.tbl_tensu_master orca > master.tbl_tensu_master.dump


環境B : テーブル単位データ削除
$ psql orca  

orca=> delete from tbl_inputcd ;

orca=> delete from tbl_inputset ;

orca=> delete from tbl_tensuplus ;

orca=> detete from tbl_tensuplus2 ;

orca=> delete from tbl_tensu_price ;

orca=> delete from tbl_tensu_user ;

orca=> delete from tbl_userbyomei ;

orca=> delete from master.tbl_tensu_master ;

orca=> \q


環境B : テーブル単位データリストア
$ psql -e orca < tbl_inputcd.dump

$ psql -e orca < tbl_inputset.dump

$ psql -e orca < tbl_tensuplus.dump

$ psql -e orca < tbl_tensuplus2.dump

$ psql -e orca < tbl_tensu_price.dump

$ psql -e orca < tbl_tensu_user.dump

$ psql -e orca < tbl_userbyomei.dump

$ psql -e orca < master.tbl_tensu_master.dump