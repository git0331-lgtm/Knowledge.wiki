<pre>
rsyslog

ログ保存先の振り分けを実施

sudo vi /etc/rsyslog.d/<XXXXX.conf>
sudo vi /etc/rsyslog.conf
</pre>

<pre>
/var/log/syslog
多くのシステムプログラムやサービスから集めた汎用的なログファイル
</pre>

<pre>
/var/log/auth.log
認証・権限・ログイン関連のユーザー空間プログラムが出したログ
</pre>

<pre>
/var/log/kern.log
カーネル由来のメッセージ
</pre>