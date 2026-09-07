配置
```text
/usr/local/site-jma-receipt/
├─ cobol/
│  ├─ A13001H01.CBL        帳票処理プログラム
│  └─ copy/
│     └─ A13001H01.INC    COPY句
├─ form/
│  └─ A13001H01.red       帳票フォーム
├─ lddef/                 業務接続等の定義
├─ record/                必要なレコード定義
├─ data/                  使用するデータ・設定資材
├─ doc/
├─ init/
├─ screen/
├─ etc/                   設定ファイルのコピー元
└─ scripts/
│   ├─ daily/
   ├─ kaisei/
   ├─ monthly/
   ├─ kentan/
   ├─ allways/
   └─ tools/
└─ app/
   └─ etc/                設定ファイルの標準配置先（※確認方法は下記）
      └─ 設定ファイル     ソース側etc/からコピーするファイル
```

<br>実行
```text
/opt/jma/weborca/
├─ site-lib/
│  ├─ A13001H01.so        帳票実行モジュール（.CBLからコンパイルして生成）
│  ├─ form/
│  │  └─ A13001H01.red    帳票フォーム（コピー）
│  ├─ lddef/              業務接続等の定義
│  ├─ record/             必要なレコード定義（コピー）
│  ├─ data/               使用するデータ・設定資材（コピー）
│  ├─ doc/
│  ├─ init/
│  ├─ screen/
│  └─ scripts/            環境ファイルの参照文字列を置換して配置・実行権限付与
│     ├─ daily/
│     ├─ kaisei/
│     ├─ monthly/
│     ├─ kentan/
│     ├─ allways/
│     └─ tools/
└─ app/
   └─ etc/                設定ファイルの標準配置先（※確認方法は下記）
      └─ 設定ファイル     ソース側etc/からコピーするファイル
```
コピー先
```text
sudo -u orca bash -c 'export JMARECEIPT_ENV=/opt/jma/weborca/app/etc/jma-receipt.env; . "$JMARECEIPT_ENV" && printf "SYSCONFDIR=%s\n" "$SYSCONFDIR"'
```

<br>バックアップ
```text
mkdir ~/<バックアップフォルダ> 
```
```text
cd /usr/local/site-jma-receipt/form
ls -alt | grep <帳票名>
cp -p ./<帳票名*> ~/<バックアップフォルダ>
```
```text
cd /usr/local/site-jma-receipt/cobol
ls -alt | grep <帳票名>
cp -p ./<帳票名*> ~/<バックアップフォルダ>
```
```text
cd /usr/local/site-jma-receipt/cobol/copy
ls -alt | grep <帳票名>
cp -p ./<帳票名*> ~/<バックアップフォルダ> 
```

<br>配置
```text
cd /usr/local/site-jma-receipt/form
ls -alt | grep <帳票名>
cp -p  ~/<バックアップフォルダ>/<*.red> ./
ls -alt | grep <帳票名>
```
```text
cd /usr/local/site-jma-receipt/cobol
ls -alt | grep <帳票名>
cp -p  ~/<バックアップフォルダ>/<*.CBL> ./
ls -alt | grep <帳票名>
```
```text
cd /usr/local/site-jma-receipt/cobol/copy
ls -alt | grep <帳票名>
cp -p  ~/<バックアップフォルダ>/<*.INC> ./
ls -alt | grep <帳票名>
```

<br>リコンパイル
```text
sudo /usr/lib/jma-receipt/bin/scripts/allways/site-upgrade.sh
```