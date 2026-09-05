```
★ORCA

Database
orca

Schema
master
public

master
標準マスタ実体テーブルが中心

public
患者・診療・会計等の業務テーブル
ユーザー管理テーブル
各種システムテーブル
マスタ参照用VIEW

Table
データ本体を保持する実体

View
SELECT定義による仮想テーブル
通常はデータ本体を保持しない

----------------------------------------------------------------------------------------------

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

----------------------------------------------------------------------------------------------

★検索
\dt *.*名前*
→ テーブル検索

\dv *.*名前*
→ ビュー検索

\d *.*名前*
→ テーブル・ビュー等を含めて検索・詳細確認

SELECT n.nspname AS schema_name, c.relname AS object_name, c.relkind FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace WHERE c.relname ILIKE '%検索文字%' ORDER BY n.nspname, c.relname;
→ 全体から%検索文字%で検索

SELECT n.nspname AS schema_name, c.relname AS object_name, a.attname AS column_name, c.relkind FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace JOIN pg_catalog.pg_attribute a ON a.attrelid = c.oid WHERE a.attnum > 0 AND NOT a.attisdropped AND (c.relname ILIKE '%検索文字%' OR a.attname ILIKE '%検索文字%') ORDER BY n.nspname, c.relname, a.attnum;
→ 全体から%検索文字%で検索（列も含む）

r → 通常テーブル
p → パーティションテーブル
v → ビュー
m → マテリアライズドビュー
i → インデックス
S → シーケンス
f → 外部テーブル

----------------------------------------------------------------------------------------------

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
