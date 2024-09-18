### DML
<pre>
select 列名 or * from テーブル名;
update テーブル名 set 列名1 = 値, 列名2 = 値;
delete from テーブル名;
insert into テーブル名 (列名1, 列名2, 列名3) values (値, 値, 値) // (列名1, 列名2, 列名3)は省略可能（全列選択時）
</pre>

### 修飾語
<pre>
where ・・・ 対象行の絞り込み（ex, where 列名 = 1000）
as    ・・・ 別名定義（ex, select 列名 as 別の列名 from テーブル名 as 別のテーブル名）
</pre>

### コメント
<pre>
-- ・・・　行末コメント
/* */ ・・・ 区切りコメント
</pre>




