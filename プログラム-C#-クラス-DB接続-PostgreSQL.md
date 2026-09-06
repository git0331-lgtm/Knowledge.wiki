```text
using System;
using System.Data;
using System.Windows.Forms;
using Npgsql;

namespace XXX
{
    public class NpgsqlHelper
    {
        // Host=server;Port=5432;Database=mydb;Username=myuser;Password=mypassword;
        private string _connectionString;

        public NpgsqlHelper(string connectionString)
        {
            _connectionString = connectionString;
        }

        // クエリ実行
        public DataTable ExecuteQuery(string query)
        {
            string dbName = ExtractDatabaseName(_connectionString);

            DataTable dataTable = new DataTable();
            using (NpgsqlConnection connection = new NpgsqlConnection(_connectionString))
            {
                try
                {
                    connection.Open();
                    using (NpgsqlCommand command = new NpgsqlCommand(query, connection))
                    {
                        using (NpgsqlDataAdapter adapter = new NpgsqlDataAdapter(command))
                        {
                            adapter.Fill(dataTable);
                        }
                    }
                }
                catch (Exception ex)
                {
                    MessageBox.Show($"接続先DB : {dbName}\n実行クエリ : {query}\n" + "\n" +
                                     "エラー詳細 : " + ex.Message,
                                     "エラー",
                                    MessageBoxButtons.OK,
                                    MessageBoxIcon.Error);

                    return null;
                }
            }

            return dataTable;
        }

        // DB名取得
        private string ExtractDatabaseName(string connectionString)
        {
            var dbNameValue = connectionString.Split(';')[1].Split('=')[1];  // "Database=xxx"部分を取得
            return dbNameValue;
        }
    }
}
```