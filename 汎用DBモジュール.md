```csharp
### 汎用DBモジュール（SQLServer・IBM・Access・ODBC 対応）
<pre>
/*
 * モジュール名 : 共通モジュール
 * 作成日       : 2024/12 -
 */

// システム
using System;
using System.Data;
using System.Windows.Forms;

// DB関連
using Microsoft.Data.SqlClient;
using System.Data.OleDb;
using System.Data.Odbc;

namespace Global
{
    public class GlobalModules
    {
        /// <summary>
        /// エラーメッセージ
        /// </summary>
        public class ErrorMessage
        {
            /// <summary>
            /// 認証方法が無効
            /// </summary>
            public const string InvalidAuthenticationMethodMessage = "認証方法が無効です。";

            /// <summary>
            /// 接続方法が無効
            /// </summary>
            public const string InvalidConnectionMethodMessage = "接続方法が無効です。";

            /// <summary>
            /// サポートされていない接続タイプ
            /// </summary>
            public const string UnsupportedConnectionTypeMessage = "サポートされていない接続タイプです。";

            /// <summary>
            /// DB接続が確立されていない
            /// </summary>
            public const string DbConnectionNotEstablishedMessage = "DB接続が確立されていません。";

            /// <summary>
            /// クエリ実行中にエラーが発生
            /// </summary>
            public const string QueryExecutionErrorMessage = "クエリ実行中にエラーが発生しました。";

            /// <summary>
            /// 値がnull
            /// </summary>
            public const string NullTypeMessage = "値が null です。";
        }


        /// <summary>
        /// DB接続パラメータ
        /// </summary>
        public class ConnectionParameters
        {
            /// <summary>
            /// 認証方法
            /// 0 : Windows認証
            /// 1 : SQLServer認証
            /// 2 : Access認証なし
            /// 3 : IBMDA400
            /// 4 : Client_Access ODBC Driver(32bit)
            /// </summary>
            /// 
            public byte AuthenticationMethod { get; set; }

            /// <summary>
            /// 接続方法
            /// 0 : DSNなし
            /// 1 : DSNあり
            /// </summary>

            public byte ConnectionMethod { get; set; }

            /// <summary>
            /// サーバ名またはアドレス (DSNありの場合は空欄)
            /// 例 : SQLSV01
            /// </summary>

            public string Server { get; set; }

            /// <summary>
            /// データベース名またはファイルパス (DSNありの場合は空欄)
            /// 例 : KLCM00
            /// 例 : C:\Program Files\Data\Database.mdb
            /// </summary>

            public string Database { get; set; }

            /// <summary>
            /// データソース名 (DSN) (DSNなしの場合またはAccessの場合は空欄)
            /// 例 : 顧客リスト管理システム
            /// </summary>

            public string Dsn { get; set; }

            /// <summary>
            /// 接続ユーザID (Windows認証またはAccessの場合は空欄)
            /// </summary>

            public string Uid { get; set; }

            /// <summary>
            /// 接続パスワード (Windows認証またはAccessの場合は空欄)
            /// </summary>

            public string Pwd { get; set; }

            /// <summary>
            /// SSL証明書の検証（SQLServer認証以外の場合は空欄）
            /// 検証スキップ : true
            /// 検証実行     : false
            /// </summary>

            public string SSLAuthenction { get; set; }

            /// <summary>
            /// 接続失敗時のメッセージ表示設定
            /// 0 : 接続失敗時、メッセージ表示あり
            /// 1 : 接続失敗時、メッセージ表示なし
            /// </summary>
            /// 
            public byte ShowErrorMessage { get; set; }
        }


        /// <summary>
        /// DB接続（接続文字列生成 + DBオブジェクト生成）
        /// </summary>
        /// <param name="parameters">接続パラメータ</param>
        /// <returns>DBオブジェクト または null</returns>
        public IDbConnection DBOpen(ConnectionParameters parameters)
        {
            IDbConnection dbObj = null;

            try
            {
                // 接続文字列生成
                string connectionString = GenerateConnectionString(parameters);

                // DB接続
                dbObj = CreateConnection(parameters);
                dbObj.ConnectionString = connectionString;
                dbObj.Open();
            }
            catch (Exception ex)
            {
                if (parameters.ShowErrorMessage == 0)
                {
                    MessageBox.Show($"{ex.Message}",
                        "エラー", MessageBoxButtons.OK, MessageBoxIcon.Error);
                }
            }

            if (dbObj != null)
            {
                // オープンしたDBオブジェクト
                return dbObj;
            }
            else
            {
                MessageBox.Show($"{Global.GlobalModules.ErrorMessage.NullTypeMessage}",
                    "エラー", MessageBoxButtons.OK, MessageBoxIcon.Error);

                // 呼び出し元でプログラム中断処理を行う
                return null;
            }
        }


        /// <summary>
        /// 接続文字列生成
        /// </summary>
        /// <param name="parameters">接続パラメータ</param>
        /// <returns>接続文字列</returns>
        private string GenerateConnectionString(ConnectionParameters parameters)
        {
            return parameters.ConnectionMethod switch
            {
                // DSNなし
                0 => parameters.AuthenticationMethod switch
                {
                    // Windows認証
                    0 => $"Server={parameters.Server};Database={parameters.Database};Integrated Security=True;",

                    // SQLServer認証
                    1 => $"Server={parameters.Server};Database={parameters.Database};User ID={parameters.Uid};Password={parameters.Pwd};TrustServerCertificate={parameters.SSLAuthenction};",

                    // Access認証なし
                    2 => $"Provider=Microsoft.ACE.OLEDB.12.0;Data Source={parameters.Database};",

                    // IBM DA400
                    3 => $"Provider=IBMDA400;Data Source={parameters.Server};User ID={parameters.Uid};Password={parameters.Pwd};Default Collection={parameters.Database};",

                    // Client Access ODBC Driver
                    4 => $"DRIVER=Client Access ODBC Driver (32-bit);DBQ={parameters.Database};SYSTEM={parameters.Server};UID={parameters.Uid};PWD={parameters.Pwd};",

                    // 例外エラー処理
                    _ => throw new ArgumentException(ErrorMessage.InvalidAuthenticationMethodMessage)
                },

                // DSNあり
                1 => $"DSN={parameters.Dsn};UID={parameters.Uid};PWD={parameters.Pwd};",

                // 例外エラー
                _ => throw new ArgumentException(ErrorMessage.InvalidConnectionMethodMessage)
            };
        }


        /// <summary>
        /// DBオブジェクト生成
        /// </summary>
        /// <param name="parameters">接続パラメータ</param>
        /// <returns>DBオブジェクト</returns>
        private IDbConnection CreateConnection(ConnectionParameters parameters)
        {
            switch (parameters.AuthenticationMethod)
            {
                /*
                 * Windows認証
                 * SQLServer認証
                 */
                case 0:
                case 1:
                    return new SqlConnection();

                /*
                 * Access
                 */
                case 2:
                    return new OleDbConnection();

                /*
                 * IBM DA400
                 * Client Access ODBC Driver
                 */
                case 3:
                case 4:
                    return new OdbcConnection();

                /*
                 * 例外エラー
                 */
                default:
                    throw new ArgumentException(ErrorMessage.InvalidAuthenticationMethodMessage);
            }
        }


        /// <summary>
        /// クエリ実行
        /// </summary>
        /// <param name="parameters">接続パラメータ</param>
        /// <param name="query">クエリ</param>
        /// <param name="dbObj">DBオブジェクト または null</param>
        /// <returns>DataTable</returns>
        public DataTable ExecuteQuery(IDbConnection dbObj, ConnectionParameters parameters, string query)
        {
            // DB接続確立を確認
            if (dbObj == null || dbObj.State != ConnectionState.Open)
            {
                MessageBox.Show(Global.GlobalModules.ErrorMessage.DbConnectionNotEstablishedMessage,
                    "エラー",MessageBoxButtons.OK,MessageBoxIcon.Error);

                Environment.Exit(1);
            }

            DataTable dataTable = new DataTable();

            try
            {
                using (IDbCommand command = dbObj.CreateCommand())
                {
                    command.CommandText = query;

                    using (IDataReader reader = command.ExecuteReader())
                    {
                        dataTable.Load(reader);
                    }
                }
            }
            catch (Exception ex)
            {
                //
                // エラーメッセージ作成(↓出力時の表示)
                //
                
                /*
                 * クエリ実行中にエラーが発生しました。
                 * 
                 * 対象サーバ :
                 * サーバ
                 * 
                 * 対象データベース :
                 * データベース
                 * 
                 * 実行クエリ :
                 * クエリ
                 * 
                 * エラー内容 :
                 * 内容
                 */

                string errorMessage = $"{Global.GlobalModules.ErrorMessage.QueryExecutionErrorMessage}\n\n" +
                                      $"対象サーバー :\n{parameters.Server}\n\n" +
                                      $"対象データベース :\n{parameters.Database}\n\n" +
                                      $"実行クエリ :\n{query}\n\n" +
                                      $"エラー内容 :\n{ex.Message}";

                // エラーメッセージ表示
                MessageBox.Show(errorMessage, "エラー", MessageBoxButtons.OK, MessageBoxIcon.Error);

                // 呼び出し元でプログラム中断処理を行う
                return null ;
            }

            // 取得結果
            return dataTable;
        }
    }
}


/*
 * 使用例（呼び出し元）
 */
// システム
using System;
using System.Data;

// 標準モジュール
using Global;
using Private;
using static Global.GlobalModules;

namespace IK口座振替依頼書印刷
{
    public partial class Form1 : Form
    {
        // DBオブジェクト
        private IDbConnection dbObj;

        // 標準モジュールオブジェクト
        private GlobalModules globalModulesObj = new();
        private PrivateModules privateModulesObj = new();

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            // パラメータ指定
            ConnectionParameters parameters = new()
            {
                AuthenticationMethod = 1,    // SQLServer認証
                ConnectionMethod = 0,        // DSNなし
                Server = "XXX.XXX.XXX.XXX",  // サーバ名
                Database = "XXX",            // データベース名
                Uid = "XXXXX",               // ユーザーID
                Pwd = "XXXXX",               // パスワード
                SSLAuthenction = "true",     // SSL検証（true : 検証しない）
                ShowErrorMessage = 0         // 接続失敗時、エラーメッセージ表示
            };

            // DBオープンし、そのDBオブジェクトをフィールド変数に格納
            dbObj = globalModulesObj.DBOpen(parameters);
            if (dbObj == null) return;

            /* デバック用
            string query = $"select * from XXX";
            var dataTable = globalModulesObj.ExecuteQuery(dbObj, parameters, query);
            if (dataTable == null) return;
            */

            // プリンタ取得
            privateModulesObj.SetPrinterToComboBox(Cmd_Printer);

            // 手差し RICOH MP C4504
            bool isRicohPrinter = Cmd_Printer.Items.Contains("手差し RICOH MP C4504");
            if (isRicohPrinter)
            {
                Cmd_Printer.SelectedItem = "手差し RICOH MP C4504";
            }
        }
</pre>

