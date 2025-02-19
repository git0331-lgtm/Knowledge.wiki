```csharp
１．
管理情報取得
pg_dump -O -t tbl_dbkanri orca > tbl_dbkanri.dump;

２．
管理情報削除
psql orca  
orca=> delete from tbl_dbkanri ;
orca=> \q

３．管理情報リストア
psql -e orca < tbl_dbkanri;
sudo jma-setup 
sudo systemctl restart jma-receipt