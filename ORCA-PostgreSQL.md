```
★接続
sudo -u orca psql orca

★スキーマ
\dn
\dn+
\dn+.オブジェクト名

※\dn+（pg_catalog や information_schema など）
※システムスキーマは除外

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