```charps
VPN接続は正常なのに、reqフォルダ内のxmlが処理されない状態になることがある

C:\program data\OQS\OqsComApp\work に running という空ファイルが原因
別処理(削除処理)、実行中という判定になり ComApp が起動しない

通常、runningファイル は出来たり消えたりを繰り返すのが正しい動きであるが、Windows不具合で存在したままになる
タスクスケジューラ上、同じタイミングで複数の処理が実行されるような登録をしていると発生する模様

OQS_exec_distroappstart
OQS_exec_comappdelfile_running に遅延起動を設定することで回避できる。