```charps
マスタ更新失敗により世代が壊れており正常に読み出せない状況
異常のないバックアップを用いて改正作業をする

１．
異常なしデータ : master.tbl_tensu_master取得
pg_dump -O -t master.tbl_tensu_master orca > master.tbl_tensu_master.dump

２．
異常ありデータ : master.tbl_tensu_master削除
psql orca  
orca=> delete from master.tbl_tensu_master ;

３．
異常ありデータ : master.tbl_tensu_masterリストア
psql -e orca < master.tbl_tensu_master.dump

注意 : 
masterスキーマの tbl_tensu_master を drop しようとすると view依存 で不可
delete でレコードをすべて削除し、回避