---
スキーマ  
---

検索パス
```text
SHOW search_path;
```

スキーマ一覧
```text
\dn
```

スキーマ一覧（詳細）
```text
\dn+
```

スキーマ一覧（詳細・システムスキーマ含む）
```text
\dnS+
```

特定スキーマ（詳細）
```text
\dn+ <スキーマ名>
```

---
テーブル  
---

全スキーマのテーブル一覧
```text
\dt *.*
```

特定スキーマのテーブル一覧
```text
\dt <スキーマ名>.*
```

例
```text
\dt master.*
```

```text
\dt public.*
```

---
ビュー  
---

全スキーマのビュー一覧
```text
\dv *.*
```

特定スキーマのビュー一覧
```text
\dv <スキーマ名>.*
```

例
```text
\dv master.*
```

```text
\dv public.*
```

SELECT定義
```text
SELECT pg_get_viewdef('<スキーマ名>.<ビュー名>'::regclass, true);
```

例
```text
SELECT pg_get_viewdef('public.tbl_tensu'::regclass, true);
```

---
オブジェクト詳細  
---

特定オブジェクト
```text
\d <スキーマ名>.<オブジェクト名>
```

特定オブジェクト（詳細）
```text
\d+ <スキーマ名>.<オブジェクト名>
```

例（テーブル）
```text
\d+ public.tbl_ptinf
```

例（ビュー）
```text
\d+ public.tbl_tensu
```

特定スキーマ配下のオブジェクト（詳細）
```text
\d+ <スキーマ名>.*
```

例
```text
\d+ public.*
```

---
オブジェクト検索  
---

テーブル名で検索
```text
\dt *.*<検索文字>*
```

ビュー名で検索
```text
\dv *.*<検索文字>*
```

オブジェクト名で検索
```text
\d *.*<検索文字>*
```

オブジェクト名で検索（詳細）
```text
\d+ *.*<検索文字>*
```

例
```text
\d *.*access_key*
```

```text
\d+ *.*access_key*
```
オブジェクト名をSQLで検索
```text
SELECT n.nspname AS schema_name, c.relname AS object_name, c.relkind FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace WHERE c.relname ILIKE '%検索文字%' ORDER BY n.nspname, c.relname;
```

オブジェクト名・列名を検索
```text
SELECT n.nspname AS schema_name, c.relname AS object_name, a.attname AS column_name, c.relkind FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace JOIN pg_catalog.pg_attribute a ON a.attrelid = c.oid WHERE a.attnum > 0 AND NOT a.attisdropped AND (c.relname ILIKE '%検索文字%' OR a.attname ILIKE '%検索文字%') ORDER BY n.nspname, c.relname, a.attnum;
```

---
pg_catalog全体を検索  
---

PostgreSQL管理ユーザーでorcaデータベースへ接続
```text
sudo -u postgres psql orca
```

pg_catalog内の各システムテーブル・ビューの内容を横断検索
```text
DROP TABLE IF EXISTS pg_temp.catalog_search; CREATE TEMP TABLE catalog_search(catalog text, row_data jsonb); DO $$DECLARE r record; kw text := '検索文字'; BEGIN FOR r IN SELECT n.nspname,c.relname FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace WHERE n.nspname='pg_catalog' AND c.relkind IN ('r','v','m','p','f') LOOP BEGIN EXECUTE format('INSERT INTO catalog_search SELECT %L, to_jsonb(t) FROM %I.%I t WHERE to_jsonb(t)::text ILIKE %L',r.nspname||'.'||r.relname,r.nspname,r.relname,'%'||kw||'%'); EXCEPTION WHEN OTHERS THEN NULL; END; END LOOP; END $$; SELECT catalog,row_data FROM catalog_search ORDER BY catalog;
```

---
relkind  
---

```text
r → 通常テーブル
p → パーティションテーブル
v → ビュー
m → マテリアライズドビュー
i → インデックス
I → パーティションインデックス
S → シーケンス
f → 外部テーブル
t → TOASTテーブル
c → 複合型
```

---
ファイル出力  
---

単発
```text
SELECT hospnum, access_key_1 FROM public.tbl_access_key ORDER BY hospnum \g /tmp/ファイル名
```

<br>継続
```text
\o /tmp/ファイル名
```
```text
SELECT * FROM tbl_ptinf LIMIT 10;
```
```text
SELECT * FROM tbl_sryact LIMIT 10;
```
```text
\o
```

<br>CSV形式
```text
\copy (SELECT * FROM tbl_ptinf LIMIT 10) TO '/tmp/ファイル名.csv' WITH CSV HEADER
```

---
推定データ件数  
---

```text
pg_stat_user_tables.n_live_tup
→ 推定生存行数
→ 正確なCOUNTではない
→ 高速に確認したい場合に使用
```

各テーブルの推定件数を保存
```text
psql orca -t -A -F ',' -c "SELECT schemaname, relname, n_live_tup FROM pg_stat_user_tables ORDER BY n_live_tup DESC" > orca.txt
```

出力例
```text
public,tbl_ptinf,10000
public,tbl_sryact,50000
master,tbl_tensu_master,200000
```

推定データ件数
```text
awk -F ',' '{sum += $3} END {print sum}' orca.txt
```

テーブル一覧・各推定件数・合計
```text
awk -F ',' 'BEGIN {sum=0} {printf "%s.%s : %s\n", $1, $2, $3; sum += $3} END {print "合計 : " sum}' orca.txt
```

出力例
```text
public.tbl_ptinf : 10000
public.tbl_sryact : 50000
master.tbl_tensu_master : 200000
合計 : 260000
```

---
正確データ件数 
---

```text
n_live_tup / reltuples
→ 推定値
→ 高速

COUNT(*)
→ 正確
→ 全テーブルを走査するため負荷・時間がかかる
```

master・publicの各テーブルをCOUNT
```text
psql orca -At -c "SELECT format('SELECT %L, count(*) FROM %I.%I;', schemaname||'.'||tablename, schemaname, tablename) FROM pg_tables WHERE schemaname IN ('master','public') ORDER BY schemaname, tablename" | psql orca -At -F ',' > orca-count-exact.txt
```

正確な件数の合計
```text
awk -F ',' '{sum += $2} END {print sum}' orca-count-exact.txt
```

---
psql オプション  
---

```text
-t
→ 列名・行数フッター等を表示せずデータ部分を表示

-A
→ unaligned形式
→ 表形式の桁揃えを行わない

-F ','
→ unaligned形式の列区切り文字を , に指定
→ デフォルトは |

-c
→ 指定したSQL・psqlコマンドを実行
```

---
awk  オプション  
---

```text
-F ','
→ カンマを区切り文字に指定

$1
→ 1列目

$2
→ 2列目

$3
→ 3列目

BEGIN {sum=0}
→ 処理開始前にsumを0で初期化

sum += $3
→ 3列目の値をsumへ加算

printf "%s.%s : %s\n", $1, $2, $3
→ スキーマ名.テーブル名 : 件数 を表示

END {print "合計 : " sum}
→ 全行処理後に合計を表示
```