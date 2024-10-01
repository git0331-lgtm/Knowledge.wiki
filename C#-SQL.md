### クラス
<pre>
using Microsoft.Data.SqlClient;
</pre>

### 接続文字列作成
<pre>
// case1
// ハードコーディング
string connectionString = "Server=YOUR_SERVER_NAME;Database=YOUR_DATABASE_NAME;User Id=YOUR_USERNAME;Password=YOUR_PASSWORD;";

// case2
// sqlConnectionStringBuilder を使用
var builder = new SqlConnectionStringBuilder
{
DataSource = "YOUR_SERVER_NAME",
InitialCatalog = "YOUR_DATABASE_NAME",
UserID = "YOUR_USERNAME",
Password = "YOUR_PASSWORD"
};

// 接続文字列を取得
string connectionString = builder.ConnectionString;
</pre>

### DB接続
<pre>
// case1
        using (SqlConnection connection = new SqlConnection(connectionString))
        {
            connection.Open(); // DB接続
            
            // DBに対する処理

            connection.Close(); // DB接続解除

        }
</pre>