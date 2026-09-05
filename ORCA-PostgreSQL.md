```
★接続
sudo -u orca psql orca

★スキーマ
\dn
\dn+
\dnS+
\dn+.オブジェクト名

★テーブル
\dt *.*
\dt master.*
\dt public.*

\d+ master.テーブル名
カラム名・データ型・NULL可否・デフォルト値・インデックス・制約など

★ビュー
\dv *.*
\dv master.*
\dv public.*

\d+ master.ビュー名
SELECT pg_get_viewdef('master.tbl_tensu'::regclass, true);

★search_path
SHOW search_path;

★ファイル出力（単発・継続・csv）
SELECT pg_get_viewdef('public.tbl_tensu'::regclass, true) \g /tmp/tbl_tensu_view.txt
\! cat /tmp/tbl_tensu_view.txt

\o /tmp/result.txt
SELECT * FROM tbl_ptinf LIMIT 10;
・
・
・
\o

\copy (SELECT * FROM tbl_ptinf LIMIT 10) TO '/tmp/tbl_ptinf.csv' WITH CSV HEADER