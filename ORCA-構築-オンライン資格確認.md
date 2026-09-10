インストール
```text
sudo apt -y update && sudo apt -y upgrade && sudo apt -y install onshi-tools
```
```text
state=$(systemctl is-enabled onshi-receiver.service); printf '現在の設定: %s\n' "$state"; [ "$state" = "disabled" ] && sudo systemctl enable onshi-receiver.service
```
```text
sudo mkdir -p /mnt/onshi/{req,res,face,pdf,bak,ref,almex} && sudo chown orca:orca /mnt/onshi/{req,res,face,pdf,bak,ref,almex} && cd /mnt/onshi && ll
```

<br>設定ファイル
```text
sudo vi /etc/fstab
```
```text
#add
//192.168.151.30/share /mnt/share cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
//192.168.151.30/req /mnt/onshi/req cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
//192.168.151.30/res /mnt/onshi/res cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
//192.168.151.30/face /mnt/onshi/face cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
//192.168.151.30/pdf /mnt/onshi/pdf cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
//192.168.151.30/ref /mnt/onshi/ref cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
#//192.168.151.30/almex /mnt/onshi/almex cifs iocharset=utf8,user=hiroumi,password=0000,uid=orca,gid=orca 0 0
```


```text
sudo vi /etc/push-exchanger/push-exchanger.yml
```
```text
---
:ws_server:      ws://192.168.151.45:8000/ws
:api_user:       ormaster
:api_key:        oqs1301!Medical
:api_server:     192.168.151.45
:api_port:       8000
:use_ssl:        false
:ca_cert:        /etc/push-exchanger/certs/ca.crt
:cert:           /etc/push-exchanger/certs/tenant.crt
:cert_key:       /etc/push-exchanger/certs/tenant.pem
:passphrase:     passphrase
:use_weborca:    true
:log_file:       /var/log/push-exchanger/push-exchanger.log
:log_level:      debug
:plugin_load_path:
  - /usr/lib/push-exchanger/plugin
  - /usr/local/lib/push-exchanger/plugin
```


```text
sudo vi /etc/push-exchanger/claim.yml
```
```text
---
#:xml_log_dir:   /var/tmp/claim_xml
#:xml_log_limit: 100
#:servers:
#  - :name: karte1
#    :host: localhost
#    :port: 11111
#    :encoding: UTF-8
#    :event: [accept,account]
```


```text
sudo vi /etc/onshi-shell/onshi-shell.yml
```
```text
---
:api_user:        ormaster
:api_key:         oqs1301!Medical
:api_server:      192.168.151.45
:api_port:        8000
:use_ssl:         false
:ca_cert:
:cert:
:cert_key:
:passphrase:
:log_file:        /var/log/onshi-tools/onshi-shell.log
:log_level:       debug
:req_dir:         /mnt/onshi/req
:req_password:
:xml_log_dir:     /mnt/onshi/bak

:use_weborca:     true

#照会番号一括登録　→　手動（記述あり）
:ref_dir:         /mnt/onshi/ref 

#照会番号一括登録　→　自動（記述無し）
#:ref_dir:
```


```text
sudo vi /etc/onshi-receiver/onshi-receiver.yml
```
```text
---
:api_user:        ormaster
:api_key:         oqs1301!Medical
:api_server:      192.168.151.45
:api_port:        8000
:use_ssl:         false
:ca_cert:
:cert:
:cert_key:
:passphrase:
:log_file:        /var/log/onshi-tools/onshi-receiver.log
:log_level:       debug
:onshi_shell_dir: /usr/lib/onshi-shell
:face_dir:        /mnt/onshi/face
:req_dir:         /mnt/onshi/req
:res_dir:         /mnt/onshi/res
:req_password:
:pdf_dir:         /mnt/onshi/pdf
:pdf_day_limit:   5
:xml_log_dir:     /mnt/onshi/bak
:res_day_limit:   3
:req_day_limit:   2
:retry_limit:     5
:temp_dir:        /tmp/onshi-work
:use_weborca:     true
:ruby:            /opt/onshi-tools/bin/ruby
:alm_dir:         /mnt/onshi/almex
```

<br>確認
```text
df && echo "---------------------------------------------" && sudo mount -a && df
```
```text
sudo systemctl restart push-exchanger.service && sudo systemctl status push-exchanger.service
```
```text
sudo systemctl restart onshi-receiver.service && sudo systemctl status onshi-receiver.service
```

<br>91マスタ登録
```text
1051
```

<br>再起動
```text
sudo reboot
```