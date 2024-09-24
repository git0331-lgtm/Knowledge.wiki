### DML
<pre>
select ・・・ select 列名　or 計算式 or 固定値 or * from テーブル名
※　列名   : 列の内容
※　計算式 : 計算式の評価結果
※　固定値 : 固定値（リテラル）がそのまま出力
※ from 省略  : テーブルデータ非参照の時に可能（ex, 既存のデータを使用しない計算結果のみ or 固定値のみ or 計算結果とリテラルの組み合わせ）

update ・・・ update テーブル名 set 列名1 = 値, 列名2 = 値 or 列名1 = 計算式, 列名2 = 計算式
delete ・・・ delete from テーブル名

insert ・・・ insert into テーブル名 (列名1, 列名2, 列名3) values (値, 値, 値　or 計算式, 計算式, 計算式)
※　(列名1, 列名2, 列名3)は省略可能（全列データ挿入時）
</pre>

### 修飾語 ・ 演算子
<pre>
[対象行の絞り込み]
where  ・・・ 対象行の絞り込み（ex, where 列名 = 1000）

比較演算子
=       ・・・ 左右の値が等しい 
<>      ・・・ 左右の値が等しくない
>       ・・・ 左辺が右辺より大きい
<       ・・・ 左辺が右辺より小さい
>=      ・・・ 左辺が右辺以上
<=      ・・・ 左辺んが右辺以下

as     ・・・ 別名定義（ex, select 列名 as 別の列名 from テーブル名 as 別のテーブル名）
※　省略      : DBMSによって省略可能な場合がある
※　Oracle DB : テーブル名の as は付けない

escape ・・・ エスケープ宣言（ex, select 列名 from テーブル名 like 列名 '%100$%' escape '$'）

and    ・・・ すべて真のときに真（ex, select 列名 from テーブル名 where 条件式 and 条件式）
or     ・・・ いずれか真のときに真（ex, select 列名 from テーブル名 where 条件式 or 条件式）
not    ・・・ 真偽値の逆転（ex, select 列名 from テーブル名 where not 条件式）
※ （where not 列名 = 値）　と　（where 列名 <> 値）
※　優先順位 : not → and → or  （）で括って変更可

is null     ・・・ null判定（ex, select 列名 from テーブル名 where 列名 is null）
is not null ・・・ null判定（ex, select 列名 from テーブル名 where 列名 is not null）

like        ・・・ パターンマッチング（ex, select 列名 from テーブル名 where 列名 like '%1月%'）
between     ・・・ 以上～以下（ex, select 列名 from テーブル名 where 列名 between 値 and 値）

in          ・・・ in 内のいずれかの値に等値か判定（ex, select 列名 from テーブル名 where 列名 in (値, 値, 値・・・)）
not in      ・・・ not in 内のすべての値に不等値か判定（ex, select 列名 from テーブル名 where 列名 not in(値, 値, 値・・・)）
any         ・・・ any 内の複数のいずれかと大小該当するか判定（ex, select 列名 from テーブル名 where 列名 比較演算子 any (値, 値, 値)）
all         ・・・ all 内の複数の全ての値と大小該当するか判定（ex, select 列名 from テーブル名 where 列名 比較演算子 all (値, 値, 値)）
※ （列名 in  (値, 値, 値)） と　（列名 = any (値, 値, 値)）
※ （列名 not in  (値, 値, 値)） と　（列名 <> all (値, 値, 値)）
※　in演算子・not in演算子 は単一の列を対象に指定可（複数不可）

[？？？]
算術演算子
+       ・・・ 数値同士の足し算, 日付を指定日数だけ進める
-       ・・・ 数値同士の引き算, 日付を指定日数だけ戻す, 日付の差の日数を得る
*       ・・・ 数値同士の掛け算
/       ・・・ 数値同士の割り算
|| or + ・・・ 文字列連結

case    ・・・ 条件ごとに値変換
              （ex, case  列名  when 値1 then 返す値
                                式 when 値2 then 返す値
                                else デフォルト値
                                end or end as 列名    　）

              （ex, case　 when 式1 then 返す値
                           when 式2 then 返す値
                           else デフォルト値
                           end or end as 列名    　）
</pre>

### 修飾子・演算子（select専用）
<pre>
[検索結果の加工]
distinct       ・・・ 重複行の削除（ex, select distinct 列名 from テーブル名 where ・・・）

order by        ・・・ 昇順・降順（ex, select 列名 from テーブル名 where 条件 order by 列名 or 列番号 asc（昇順（初期値・省略可）） or desc（降順）, 列名 or 列番号・・・ 

offset - fetch ・・・ 行数限定（ex, select ・・・ orderby ・・・ offset 先頭から除外する行数 rows fetch next 取得行数 rows only
※　除外したい行がない場合   : offset句 省略可の場合あり（同義 : offset 0 rows)
※　除外後すべての行を取得   : fetch句 省略可の場合あり
※　SQL Server 以外         : orderby なしで offset - fetch のみでも使用可能
※　その他の方法             : limit（MySQL, MariaDB, PostgreSQL, SQLite, H2 Databae）, row()_number（SQLite以外）, rownum（Oracle DB）, top（SQL Server）

union                     ・・・ 和集合（ex, select 文1 union or union(all) select 文2）
except / minus            ・・・ 差集合（ex, select 文1 except or except(all) select 文2）
intersect                 ・・・ 積集合（ex, select 文1 intersect or intersect(all) select 文2）
※　列数とデータ型                        : 一致必須
※　orderby                              : 最後の select文 に記述
※　列番号以外で並び替え（列名 or as 別名）  : 最初の select文 に記述したものを指定
※　列数不一致                            : null や　その他のリテラルを追加 
（ex, select 列名1, 列名2 from テーブル名1 union select 列名1, null as 列名2 from テーブル名2;）
（ex, select 列名1, 列名2 from テーブル名1 union select 列名1, 'default value' as 列名2 from テーブル名2;）
</pre>

### 関数
<pre>
[文字列]
length or len ・・・ 文字列の長さ取得（ex, length(文字列を表す列名) as 結果列の列名）=> 文字列の長さを表す数値

trim          ・・・ 文字列の先頭・末尾の空白文字除去 （ex, trim(列名) as 結果列の列名）     => 先頭・末尾から空白を除去した文字列）
ltrim         ・・・ 文字列の先頭の空白文字除去      （ex, ltrim(列名) as 結果列の列名）     => 先頭から空白を除去した文字列）
rtrim         ・・・ 文字列の末尾の空白文字除去      （ex, rtrim(列名) as 結果列の列名）     => 末尾から空白を除去した文字列）
※　使用場面 ： char型の値

replace ・・・ 文字列置換（ex, replace(列名, 置換前の部分文字列, 置換後の部分文字列) => 置換処理後の文字列）

substring or substr ・・・ 文字列抽出（ex, substring or substr(列名, 抽出開始位置, 抽出終了位置) => 抽出処理後の文字列）
※　抽出する文字数省略 ： 文字列の最後までを抽出対象とする場合あり

concat ・・・ 文字列連結（ex, concat(列名 or 文字列, 文字列, <文字列>・・・) => 連結処理後の文字列）
※　3つ以上連結可 : SQLServer と MySQL
※　nullを含む場合 : 戻り値がnullとなるDBMSもある
※　select concat(列名, ':' || 列名) as 新列名 from テーブル名

[数値]
round ・・・ 四捨五入（ex, round(列名, 有効桁数) => 四捨五入した値）
※　指定した数値目で処理
※　有効桁数が正 : 少数部の桁数
※　有効桁数が負 : 整数部の桁数

trunc ・・・ 切り捨て（ex, trunc(列名, 有効桁数) => 切り捨てた値）
※　指定した数値目で処理
※　有効桁数が正 : 少数部の桁数
※　有効桁数が負 : 整数部の桁数

power ・・・ べき乗（ex, power(列名, 何乗するかを指定する数値）=> べき乗した結果

[日付]
current_timestamp : 現在日時（年, 月, 日, 時, 分, 秒）
current_date      : 現在日付（年, 月, 日）
current_time      : 現在時刻（時, 分, 秒）
※ () は不要

※ SQLServer以外の場合
SELECT CURRENT_DATE + INTERVAL '1 DAY';  -- 1日を加算
SELECT NOW() - INTERVAL '2 HOURS';  -- 2時間を減算
SELECT CURRENT_TIMESTAMP + INTERVAL '1 DAY 2 HOURS 30 MINUTES';  -- 1日、2時間、30分を加算

※ SQLServerの場合
SELECT DATEADD(DAY, 1, GETDATE());  -- 1日を加算
SELECT DATEADD(HOUR, -2, GETDATE());  -- 2時間を減算
SELECT 
    DATEADD(MINUTE, 30, 
        DATEADD(HOUR, 2, 
            DATEADD(DAY, 1, GETDATE())
        )
    ) AS 新しい日時;

[変換]
cast : （ex, cast(変換する値 as 変換する型) => 変換後の値）

coalesce : （ex, coalesce(値1 or 式1 or null, 値2 or 式2 or null, 値3 or 式3 or null ・・・) => 引数の内、最初に現れたnullでない引数）
           （ex, coalesce(列名, 値 ・・・) => 列名の値が出力 ただし null の場合は値になる）
※　引数      : 任意の数
※  引数の型   : 全て一致
</pre>

### パターン文字
<pre>
% ・・・ 任意の0文字
_ ・・・ 任意の1文字
</pre>

### コメント
<pre>
--    ・・・　行末コメント
/* */ ・・・  区切りコメント
</pre>

### 小技
<pre>
月指定 ・・・ 4月のデータ（ex, 2024-03-31 < 日付 && 2024-05-01 > 日付）
coalesce と case-when ・・・ nullの場合の初期値を else なしで設定できる
文字列の末尾から指定 ・・・ （ex, substring(文字列, trim(文字列)-1, 2) ・・・ xxxxxxxXX XXを抜き出す）
</pre>