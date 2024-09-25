### enum
<pre>
namespace Free
{
    internal class Program
    {
        [Flags]
        public enum MainOfficeAndSalesoffice {宮崎本社 = 1 /* 0001 */, 福岡営業所 = 2 /* 0010 */, 大分営業所 = 4 /* 0100 */, 鹿児島営業所 = 8 /* 1000 */};

        public MainOfficeAndSalesoffice GetSalesOffices()
        {
            var salesOffices = MainOfficeAndSalesoffice.福岡営業所 | MainOfficeAndSalesoffice.大分営業所 | MainOfficeAndSalesoffice.鹿児島営業所;
            return salesOffices;
        }
        static void Main(string[] args)
        {
            /*
             * 宣言した enum型 で数値リテラルをキャスト
             * 列挙値に対応した値を取得
             * 宮崎本社
             */
            MessageBox.Show(((MainOfficeAndSalesoffice)1).ToString());

            /*
             * int型で enum型 のメンバを指定してキャスト
             * 列挙値を取得
             * 2
             */
            MessageBox.Show(((int)MainOfficeAndSalesoffice.福岡営業所).ToString());

            /*
             * [Flags] を使用し、フラグセット化
             * セット化する場合はビットフラグを使用し、フラグを立てる
             * 福岡営業所, 大分営業所, 鹿児島営業所
             */
            var s = new Program().GetSalesOffices();
            MessageBox.Show(s.ToString());

            /*
             * 特定のフラグが設定されているか確認
             * true
             */

            if((s & MainOfficeAndSalesoffice.大分営業所) == MainOfficeAndSalesoffice.大分営業所)
            {
                MessageBox.Show("大分営業所はセットに入っています");
            }
        }

        public static Action< string > wr = s =>
        {
            Console.WriteLine(s);
            Console.ReadLine();
        };
        public static Action< string > w = s => Console.WriteLine(s);
        public static Action r = () => Console.ReadLine();
    }
}
</pre>

### キャスト
<pre>
<概要>
型互換性を確認したうえで互換性がある場合のみ変換（型を直接操作）

---------------------------------------------------------------------------------------------
[キャスト演算子]
()

<戻り値>
成功時 : 値
失敗時 : 例外エラー 

<使用例>
// 暗黙的キャスト
int a = 0;
long b = a;

// 明示的キャスト
long a = 0;
int b = (int)a;

<注意点>
まるめ誤差
---------------------------------------------------------------------------------------------
[as 演算子]
as

<戻り値>
成功時 : 値
失敗時 : null 

<使用例>
object x = "abc";
string s = x as string;

<注意点>
参照型にのみ使用可
---------------------------------------------------------------------------------------------
[is 演算子]
is

<戻り値>
成功時 : true（パラメータありの場合は値代入）
失敗時 : null 

<使用例>
object o = 5;
if( o is int i) { MessageBox.Show(i.ToString());

<注意点>
参照型にのみ使用可
</pre>

### 型変換
<pre>
<概要>
キャストでは変換できない値を変換（型をメソッドなどで操作）
---------------------------------------------------------------------------------------------
[Parseメソッド]
数値型.Parse(s)
bool型.Parse(s)

<戻り値>
成功時 : 値
失敗時 : 例外エラー 

<使用例>
string s = "12345";
int i = int.Parse(s);

<注意点>
文字列型のみ変換対象
---------------------------------------------------------------------------------------------
[TryParseメソッド]
数値型.TryParse(s, out _)
bool型.TryParse(s, out _)

<戻り値>
成功時 : true（パラメータ変数への代入）
失敗時 : false

<使用例>
string s = "12345";
if(int.TryParse(s, out _) { /* 正常変換後の処理 */ };

<注意点>
文字列型のみ変換対象
---------------------------------------------------------------------------------------------
[ToStringメソッド]
型.ToString()

<戻り値>
成功時 : 値
失敗時 : 基本的に失敗しないが null の場合は NullReferenceException が発生

<使用例>
int number = 123;
string numberStr = number.ToString(); // "123" が返される

object obj = null;
try {
    string objStr = obj.ToString(); // NullReferenceException が発生
} catch (NullReferenceException e) {
    Console.WriteLine("オブジェクトがnullです: " + e.Message);
}

<注意点>
全ての型に実装
文字列として表現
</pre>

### 型・サフィックス
<pre>
[値型]
sbyte   -128 - 128（符号付8ビット整数）
byte     0 - 256  （符号なし8ビット整数）
サフィックス : なし

short   -32,768 - 32,767（符号付16ビット整数）
ushort   0 - 65,535     （符号なし16ビット整数）
サフィックス : なし

int      -2,147,483,648 - 2,147,483,647（符号付32ビット整数）
uint     0 - 4,294,967,295             （符号なし32ビット整数）
サフィックス : なし / 0u

long     -9,223,372,036,854,775,808 - 9,223,372,036,854,775,807（符号付64ビット整数）
ulong    0 - 18,446,744,073,709,551,615                        （符号なし64ビット整数）
サフィックス : 0L / 0UL

float   +- 1.5e-324 - +- 3.2e38             （有効桁数7桁）
double  +- 5.0e-324 - +- 1.7e308            （有効桁数15-16桁）
decimal (-7.9*10-28 - 7.9*10-28) / (10-0-28)（有効桁数28-29桁）
サフィックス : 0f / 0d / 0m

char
サフィックス : ''

bool    true/false（ブール値）
サフィックス : なし

enum    列挙型（名前付き定数）
サフィックス : なし

[値型キーワード]
struct  新しい型を定義

[参照型]
string  文字列型      （文字列を格納）
サフィックス : ""

object  オブジェクト型（すべての型の値を格納）
サフィックス : なし

[参照型キーワード]
class     新しい型を定義
delegate  新しい型を定義
interface 新しい型を定義

[その他のリテラル]
1_000_000 // 区切り文字
0xFF      // 16進数
0b11      // 2進数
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
[object型]
<概要>
全ての型の値を格納可能

<使用例>
var obj = new object(); // objはobject型
object obj = 42;        // int型の値をobject型に格納
int num = (int)obj;     // object型からint型に戻す際にはキャストが必要

<注意点>
宣言時に初期化しなくても良い
コンパイラが決定する型はobject型
別の型の値を代入する場合は明示的なキャストが必要
---------------------------------------------------------------------------------------------
[暗黙的型付け]
<概要>
varキーワードで変数宣言
型は変数の初期化時に決定

<使用例>
var s = "あいうえお"; // string型に型推論

<注意点>
宣言時に初期化必須


[動的型付け]
<概要>
dynamicキーワードで変数宣言
型はプログラム実行時に決定

<注意点>
使用を避けるべき
---------------------------------------------------------------------------------------------
[参照ローカル変数]
<概要>
ローカル変数（ステートメントブロック内でのみ有効な変数）に対して参照渡しができる機能
ここで言う参照とは別の変数の格納場所

<使用例>
int a = 10;
ref int b = ref a;
b = 20; // a : 20  b : 20

<注意点>
refキーワードで参照ローカル変数・参照元変数の両方を修飾
---------------------------------------------------------------------------------------------
[補完文字列]
<概要>
式の結果に対して To.string() を実行

<使用例>
($"{this.x} + {this.y} の合計は・・・") // 演算しない
("{0} です", this.x + this.y)          // 演算する
---------------------------------------------------------------------------------------------
[nameof]
<概要>
nameof 演算子は、指定した変数、プロパティ、メソッド、型の名前を文字列として取得するために使用。
コンパイル時に名前を解決し、指定された要素が存在する場合には、その名前を文字列として返す。

<使用例>
1. エラーメッセージやログ（引数の検証を行う際に、どの引数が不正であるかを明示的にするため）
public void ValidateInput<T>(T input)
{
    if (input == null)
    {
        throw new ArgumentNullException(nameof(input), "Argument cannot be null");
    }

    // もしTが文字列であれば、特に空白の確認をする
    if (input is string strInput && string.IsNullOrWhiteSpace(strInput))
    {
        throw new ArgumentException($"Argument cannot be empty or whitespace: {nameof(input)}");
    }
}
</pre>

### ひな形
<pre>
< pre >
---------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------------------
< /pre >
</pre>

<pre>
[]


<戻り値>
成功時 : 
失敗時 : 

<使用例>

<注意点>

</pre>