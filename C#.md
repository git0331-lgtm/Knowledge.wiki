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