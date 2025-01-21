```charps

VPN接続は正常なのにreqフォルダ内のxmlが処理されない状態になることがある。
C:\program data\OQS\OqsComApp\work　内に　running　という空ファイルがあるとComAppが起動しない。

#別処理、削除処理の実行中という判定になる
通常runningファイルは出来たり消えたりを繰り返すのが正しい動きであるが、Windowsの不具合でこれが存在したままになる。

#通称runningバグ
タスクスケジューラ上、同じタイミングで複数の処理が実行されるような登録をしていると発生する模様。

OQS_exec_distroappstart と　OQS_exec_comappdelfile_running　に遅延起動を設定することで回避できる。