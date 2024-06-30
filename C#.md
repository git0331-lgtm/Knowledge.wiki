## 型
### 参照型
#### string


### 値型
#### int

### null
#### 使用シーン
null である状況を明示的に扱う必要がある場合
* データベースからのデータ取得
* メソッドの戻り値
* 初期値の設定
* メソッドの引数

## コード
### enum / while / switch
~~~
namespace Free
{
    internal class Program
    {
        internal enum Sex { Man, Woman, Unkown };
        static void Main(string[] args)
        {
            while (true)
            {
                Console.WriteLine("英語表記を知りたい性別を番号(半角数字)で選択してください");
                Console.WriteLine("0:男　1:女　2:未回答");

                string? input = Console.ReadLine();
                Console.Clear();

                if (int.TryParse(input, out int number))
                {
                    switch (number)
                    {
                        case (int)Sex.Man: Console.WriteLine(Sex.Man); break;
                        case (int)Sex.Woman: Console.WriteLine(Sex.Woman); break;
                        case (int)Sex.Unkown: Console.WriteLine(Sex.Unkown); break;
                        default: Console.WriteLine("無効な値が入力されました\n" + "0 - 2の数値を入力してください\n"); continue;
                    }

                    Console.ReadLine();
                    break;
                }
                else
                {
                   Console.WriteLine("無効な値が入力されました" + "\n0 - 2の数値を入力してください\n");
                }
            }
        }
    }
}
~~~

### null
~~~
// null を代入
// 文字列 null を代入
// エラー
string? s = null;
string? s = "null";
string? s;

// x が null ならば、y をチェックし、どちらも null なら 30 を代入
// 三項演算子に書き換え可能
int? x = null; 
int? y = null;

int? z = x ?? y ?? 30;
int? z = x != null ? x : y;

// x が null の場合のみ、x に y を代入
int? x = null;
x ??= y;
~~~

### parse / TryParse
~~~
            string s = "12345";
            int n = int.Parse(s);
            // s == "12345"  n == 12345


            string z = "12345";
            int j = 0;

            if (int.TryParse(z, out j))
            {
                Console.WriteLine(j + 10000);
            }
~~~