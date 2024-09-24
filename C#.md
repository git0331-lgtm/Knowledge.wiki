### 型
<pre>
[値型]
sbyte   -128 - 128（符号付8ビット整数）
byte     0 - 256  （符号なし8ビット整数）

short   -32,768 - 32,767（符号付16ビット整数）
ushort   0 - 65,535     （符号なし16ビット整数）

int      -2,147,483,648 - 2,147,483,647（符号付32ビット整数）
uint     0 - 4,294,967,295             （符号なし32ビット整数）

long     -9,223,372,036,854,775,808 - 9,223,372,036,854,775,807（符号付64ビット整数）
ulong    0 - 18,446,744,073,709,551,615                        （符号なし64ビット整数）

float   +- 1.5e-324 - +- 3.2e38             （有効桁数7桁）
double  +- 5.0e-324 - +- 1.7e308            （有効桁数15-16桁）

decimal (-7.9*10-28 - 7.9*10-28) / (10-0-28)（有効桁数28-29桁）

bool    true/false（ブール値）

enum    列挙型（名前付き定数）

[値型キーワード]
struct  新しい型を定義

[参照型]
string  文字列型      （文字列を格納）
object  オブジェクト型（すべての型の値を格納）

[参照型キーワード]
class     新しい型を定義
delegate  新しい型を定義
interface 新しい型を定義
</pre>

### コメント（[] → <>）
<pre>
[単一行コメント]
// コメント

[単一行ドキュメントコメント・XMLドキュメントコメント]
/// [summary]
/// このメソッドは、指定された数値を2倍にします。
/// [/summary]
/// [param name="number"]2倍にする数値[/param]
/// [returns>2倍になった数値[/returns]
/// [remarks>詳細情報[/remarks]
public int Double(int number)
{
    return number * 2;
}

[区切り記号付きコメント]
/*
コメント1
コメント2
コメント3
*/

[区切りドキュメントコメント]
/**
    [summary]
    このメソッドは、指定された数値を2倍にします。
    [/summary]
    [param name="number"]2倍にする数値[/param]
    [returns]2倍になった数値[/returns]
    [remarks]詳細情報[/remarks]
*/
    public int Double(int number)
    {
        return number * 2;
    }              
</pre>

### Tips
<pre>
[文字列]
($"{this.x} + {this.y} の合計は・・・") // 演算しない
("{0} です", this.x + this.y)          // 演算する
</pre>