配置
```text
/usr/local/site-jma-receipt/
├─ cobol/
│  ├─ A13001H01.CBL        帳票処理プログラムの例
│  └─ copy/
│     └─ A13001H01.INC    COPY句の例
├─ form/
│  └─ A13001H01.red       帳票フォームの例
├─ lddef/                 業務接続等の定義
├─ record/                必要なレコード定義
├─ data/                  使用するデータ・設定資材
├─ doc/
├─ init/
├─ screen/
├─ etc/                   設定ファイルのコピー元
└─ scripts/
   ├─ daily/
   ├─ kaisei/
   ├─ monthly/
   ├─ kentan/
   ├─ allways/
   └─ tools/
```

<br>パターン1：既存帳票の見た目だけを変更
```text
参照元
/opt/jma/weborca/app/form/元帳票.red

編集用
/usr/local/site-jma-receipt/form/使用する帳票.red

実行用
/opt/jma/weborca/site-lib/form/使用する帳票.red
```

<br>パターン2：既存帳票に新しい差し込み項目・ロジックを追加
```text
.red
→ 差し込み項目と必要な帳票データ辞書を編集

.INC
→ データ構造を変更した場合にred2inc等で用意・更新

.CBL
→ 値の取得・計算・編集・帳票項目への設定を追加
```

<br>パターン3：帳票を新規作成
```text
.red
→ レイアウト・帳票データ辞書を作成

.INC
→ red2incで必要なCOPY句を生成

.CBL
→ データを取得・編集・設定する帳票プログラムを作成

WebORCAの設定
→ 作成したプログラムを対象業務から呼ぶように登録
```