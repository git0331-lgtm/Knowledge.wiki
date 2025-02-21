```charps
VPN接続は正常
xml(reqフォルダ)が未処理

1.
C:\program data\OQS\OqsComApp\work
runningファイル削除

別処理(削除)が実行中という判定
連携アプリ(ComApp)が起動しない

正常動作は繰り返し自動作成・自動削除
タスクスケジューラに複数処理を同時実行する登録をしていると発生

2.
遅延起動を設定
OQS_exec_distroappstart
OQS_exec_comappdelfile_running 