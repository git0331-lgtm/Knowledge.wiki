```text
rsyslog

ログ保存先の振り分けを実施

sudo vi /etc/rsyslog.d/<XXXXX.conf>
sudo vi /etc/rsyslog.conf
```

```text
/var/log/syslog
多くのシステムプログラムやサービスから集めた汎用的なログファイル
```

```text
/var/log/auth.log
認証・権限・ログイン関連のユーザー空間プログラムが出したログ
```

```text
/var/log/kern.log
カーネル由来のメッセージ
```