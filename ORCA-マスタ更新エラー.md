```charps
【マスタ更新エラー】
マスタ更新失敗により世代が壊れており正常に読み出せない状況が発生
異常のないバックアップを用いて再度、改正作業をし、master.tbl_tensu_masterを作り直し、それを実環境へリストア

$ pg_dump -O -t master.tbl_tensu_master orca > master.tbl_tensu_master.dump

$ psql orca  
orca=> delete from master.tbl_tensu_master ;

$ psql -e orca < master.tbl_tensu_master.dump

注意 : 
masterスキーマのtbl_tensu_masterをDROPしようとするとVIEWが依存しているのでDROP出来ない
DROPではなくDELETEでレコードをすべて消すようにすれば回避できる

 
【医事業務が押せず、JPNコード更新が出来ない】
$ pg_dump -O -t tbl_dbkanri orca > tbl_dbkanri ;

$ psql orca  
orca=> delete from tbl_dbkanri ;
orca=> \q

$ psql -e orca < tbl_dbkanri ;
# jma-setup 
# systemctl restart jma-receipt