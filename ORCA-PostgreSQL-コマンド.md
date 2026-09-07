★ORCA

データベース
```text
orca
```

スキーマ
```text
master
標準マスタ実体テーブルが中心
```
```text
public
患者・診療・会計等の業務テーブル・ユーザー管理テーブル・各種システムテーブル・マスタ参照用VIEW
```

テーブル
```text
データ本体を保持する実体
```

ビュー
```text
SELECT定義による仮想テーブル
通常はデータ本体を保持しない
```

<br>★スキーマ
```text
\dn
```
```text
\dn+
```
```text
\dnS+
```
```text
\dn+.<オブジェクト名>
```

<br>★テーブル
```text
\dt *.*
```
```text
\dt master.*
```
```text
\dt public.*
```

```text
\d+ master.<テーブル名>
```

<br>★ビュー
```text
\dv *.*
```
```text
\dv master.*
```
```text
\dv public.*
```

```text
\d+ master.<ビュー名>
```
```text
SELECT pg_get_viewdef('master.tbl_tensu'::regclass, true);
```

<br>★検索

テーブル
```text
\dt *.*<テーブル名>*
```

ビュー
```text
\dv *.*<テーブル名>*
```

テーブル・ビュー
```text
\d *.*<テーブル名>*
```

%検索文字%
```text
SELECT n.nspname AS schema_name, c.relname AS object_name, c.relkind FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace WHERE c.relname ILIKE '%検索文字%' ORDER BY n.nspname, c.relname;
```

%検索文字%（列含む）
```text
SELECT n.nspname AS schema_name, c.relname AS object_name, a.attname AS column_name, c.relkind FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid = c.relnamespace JOIN pg_catalog.pg_attribute a ON a.attrelid = c.oid WHERE a.attnum > 0 AND NOT a.attisdropped AND (c.relname ILIKE '%検索文字%' OR a.attname ILIKE '%検索文字%') ORDER BY n.nspname, c.relname, a.attnum;
```

%検索文字%（全システム群）
```text
sudo -u postgres psql orca
```
```text
DROP TABLE IF EXISTS catalog_search; CREATE TEMP TABLE catalog_search(catalog text, row_data jsonb); DO $$DECLARE r record; kw text := '%検索文字%'; BEGIN FOR r IN SELECT n.nspname,c.relname FROM pg_catalog.pg_class c JOIN pg_catalog.pg_namespace n ON n.oid=c.relnamespace WHERE n.nspname='pg_catalog' AND c.relkind IN ('r','v','m','p','f') LOOP BEGIN EXECUTE format('INSERT INTO catalog_search SELECT %L, to_jsonb(t) FROM %I.%I t WHERE to_jsonb(t)::text ILIKE %L',r.nspname||'.'||r.relname,r.nspname,r.relname,'%'||kw||'%'); EXCEPTION WHEN OTHERS THEN NULL; END; END LOOP; END $$; SELECT catalog,row_data FROM catalog_search ORDER BY catalog;
```
属性
```text
r → 通常テーブル
p → パーティションテーブル
v → ビュー
m → マテリアライズドビュー
i → インデックス
S → シーケンス
f → 外部テーブル
```

<br>★search_path
```text
SHOW search_path;
```

<br>★ファイル出力<br>
<br>単発
```text
SELECT pg_get_viewdef('public.tbl_tensu'::regclass, true) \g /tmp/ファイル名
```
継続
```text
\o /tmp/ファイル名
```
```text
SELECT * FROM tbl_ptinf LIMIT 10;
```
・<br>
・<br>
・
```text
\o
```
<br>csv形式
```text
\copy (SELECT * FROM tbl_ptinf LIMIT 10) TO '/tmp/ファイル名' WITH CSV HEADER
```

<br>★合計データ数
```text
psql orca -t -A -F ',' -c "SELECT pg_class.relname, pg_class.reltuples FROM pg_stat_user_tables INNER JOIN pg_class ON pg_stat_user_tables.relname = pg_class.relname ORDER BY pg_class.reltuples DESC" > orca.txt
```
```text
awk -F '[^0-9]+' '{for(i=1;i<=NF;i++){if($i!="")print $i}}' orca.txt | awk '{s += $1} END {print s}'
```

<br>★テーブル一覧・各データ数・合計データ数
```text
psql orca -t -A -F ',' -c "SELECT pg_class.relname, pg_class.reltuples FROM pg_stat_user_tables INNER JOIN pg_class ON pg_stat_user_tables.relname = pg_class.relname ORDER BY pg_class.reltuples DESC" > orca.txt
```
```text
awk -F ',' 'BEGIN {sum=0} {printf "%s : %s\n", $1, $2; sum += $2} END {print "合計 : " sum}' orca.txt
```

<br>オプション<br>
<br>psql
```text
-t ヘッダー・フッター非表示
-A 余分なスペース削除
-F フィールド区切り文字指定(デフォルトはスペース)
-c 指定クエリを実行
```

<br>awk
```text
-F '[^0-9]+'	                         数字以外を区切り文字に指定
{for(i=1;i<=NF;i++){if($i!="")print $i}} フィールドごとに数値を抽出して出力
awk '{s += $1} END {print s}'	         すべての数値を合計して出力
BEGIN {sum=0}	                         初期化部分で sum を 0 に設定
{printf "%s : %s\n", $1, $2; sum += $2}	 各行の1列目（テーブル名）と2列目（データ数）を表示し、2列目の値を sum に加算
END {print "合計 : " sum}　　　　　　　　　最後に合計値を表示
```