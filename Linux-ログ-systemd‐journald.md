<pre>
journalctl
＝ systemd-journaldが収集したjournalを検索・表示するコマンド

systemctl status は直近のログを一部表示
詳細な調査には journalctl を使用
</pre>

<pre>
全ログ
journalctl

相対ブート番号、ブートID、最初・最後のログ時刻を表示
journalctl --list-boots

-u <Unit名>
Unit名指定

-b　<回数（ない場合 : 今回 / -1 : 1回前）
起動タイミング指定

--since "YYYY-MM-DD HH:MM:SS" --until "YYYY-MM-DD HH:MM:SS"
時刻指定

--since "2026-08-19 08:00:00"　--until "2026-08-19 09:00:00"
--since "-30 min"
--since today
--since yesterday

-p <priority>
単一レベルを指定した場合は、そのレベルと、それより重大なレベルを表示
範囲指定（warning..err / err..err）

0 emerg
1 alert
2 crit
3 err
4 warning
5 notice
6 info
7 debug

-k
カーネルログ

ドライバエラー
デバイス認識
NIC名変更
など

NIC名変更やネットワークデバイス認識を探す例：
sudo journalctl -b -k |
grep -Ei 'eth|enp|rename'

-n
件数指定

-f
リアルタイム表示
</pre>