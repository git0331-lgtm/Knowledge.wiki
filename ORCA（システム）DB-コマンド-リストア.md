<pre>
【SQLダンプファイル形式】
psql -e -d [DB名] < [XXX.sql]
psql -e -d [DB名] < [XXX.back]

【カスタムバイナリダンプ形式】
pg_restore -e -d [DB名] < [XXX.dump]

psqlオプション :
-e 実行内容を標準出力
-d DB指定

pg_restoreオプション :
-e 実行内容を標準出力
-d DB指定
</pre>