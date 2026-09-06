```text
dmesg

カーネル（中核）が出力したメッセージや起動時のログを確認

sudo dmesg
sudo dmesg --human
sudo dmesg --human | grep -iE 'error|fail|warn'
```

```text
journalctl -k
```

```text
/var/log/kern.log
```