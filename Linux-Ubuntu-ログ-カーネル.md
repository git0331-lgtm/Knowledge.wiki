<pre>
dmesg

カーネル（中核）が出力したメッセージや起動時のログを確認

sudo dmesg
sudo dmesg --human
sudo dmesg --human | grep -iE 'error|fail|warn'
</pre>

<pre>
journalctl -k
</pre>

<pre>
/var/log/kern.log
</pre>