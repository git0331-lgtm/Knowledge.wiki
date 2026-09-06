```text
MONPEで.redを作成・編集
        ↓
差し込みデータ構造を作成・変更した場合はred2incで.INCを生成
        ↓
必要な.CBLを作成・修正
        ↓
/usr/local/site-jma-receipt/に資材を配置
        ↓
site-upgrade.sh
.CBL → .soを実行領域へ直接生成
.red → 実行領域のform/へコピー
その他の資材 → 種類に応じて加工・コピー
        ↓
WebORCAのシステム管理で使用するプログラム等を指定
        ↓
対象業務から帳票発行
```

---

## 1．前提：配置場所とファイルの役割

### 配置場所

| 用途 | WebORCAオンプレ版の標準配置 |
|---|---|
| 日レセアプリケーション・標準資材 | `/opt/jma/weborca/app/` |
| WebORCAミドルウェア | `/opt/jma/weborca/mw/` |
| カスタムソース・編集用資材 | `/usr/local/site-jma-receipt/` |
| カスタム実行モジュール・実行用資材 | `/opt/jma/weborca/site-lib/` |
| 組み込みスクリプト | `/opt/jma/weborca/app/scripts/allways/site-upgrade.sh` |
| このスクリプトが既定で読み込む環境設定 | `/opt/jma/weborca/app/etc/jma-receipt.env` |
| WebORCAサーバー側ログの格納場所 | `/opt/jma/weborca/log/` |

公式資料の旧 `/usr/lib/jma-receipt/` と混在させない。実行領域は `/opt/jma/weborca/site-lib/` であり、`/opt/jma/weborca/app/site-lib/` ではない。後者は公式ディレクトリ資料では未使用。 [S1][S2]

### ファイルの役割

| ファイル | 役割 |
|---|---|
| `.red` | MONPEの帳票テンプレート。レイアウト、固定文字、差し込み項目、帳票データ辞書などを持つ。XML形式を基礎とし、圧縮保存される場合もある。 |
| `.INC` | COBOLのCOPY句として使用するデータ構造定義。項目名・長さ・繰り返し等を定義する。患者名などの実データそのものではない。 |
| `.CBL` | 印字データの取得・編集・設定、印刷処理の呼び出しなどを行うCOBOLソース。 |
| `.so` | 今回のスクリプトがコンパイル先として指定するCOBOL実行モジュール。 |
| `.def` 等 | 使用するプログラムが必要とするレコード定義等。必要な場合に配置する。 |
| `.bd` 等 | 業務接続・プログラムの結び付け等に使う定義。`lddef/` 配下の資材は今回のスクリプトでプリプロセッサ処理される。 |
| `.dia` | 従来のdia-orca用帳票資材。MONPE帳票の新規作成で必ず必要なものではない。 |

`.red`、`.INC`、`.CBL` のファイル名が必ず同じになるわけではない。COBOLのプログラムID、COPY対象名、フォーム参照名、システム管理の登録名を実資材に合わせる。 [S0][S3][S4][S6][S8]

**今回のスクリプトはファイル名の末尾が大文字の `CBL` かどうかで選別する。`XXXX.cbl` はコンパイル対象にならない。** `.INC` のファイル名も、COBOLのCOPY句から指定する名前と大文字・小文字を含めて合わせる。 [S0]

---

## 2．開発：変更内容による3パターン

### MONPEの3つのレイヤ

```text
背景
→ 線・枠など

文字
→ 「氏名」「予約日」など、誰の帳票でも同じ固定文字

差し込み
→ 患者氏名や患者ごとの予約日など、プログラムが渡す値
```

「予約日」という見出しを追加することと、患者の予約日をDBから取得して印字することは別。 [S5]

### ★パターン1：既存帳票の見た目だけを変更

対象：位置変更、フォント・文字サイズ変更、固定文字追加、罫線変更など。既存の差し込みデータ構造と帳票処理ロジックは変更しない。

```text
参照元
/opt/jma/weborca/app/form/元帳票.red

編集用
/usr/local/site-jma-receipt/form/使用する帳票.red

実行用
/opt/jma/weborca/site-lib/form/使用する帳票.red
```

この条件なら、レイアウト変更自体のための `.CBL` 修正や `.INC` 再生成は原則不要。ただし、標準プログラムがカスタム側のフォームを参照しない場合は、呼び出し・参照先の対応が別途必要になる。これは帳票のレイアウトとデータ生成を分離した公式説明に基づく整理。 [S3][S5]

**同名の `.red` を置いただけで、すべての標準帳票が自動的に差し替わるとは限らない。** 今回の `site-upgrade.sh` が行うのはファイル配置であり、標準プログラムのフォーム参照先を変更する処理ではない。 [S0]

### ★パターン2：既存帳票に新しい差し込み項目・ロジックを追加

対象：従来渡していない予約日を印字する、DB取得項目を増やす、数式・文字列処理を追加するなど。

```text
.red
→ 差し込み項目と必要な帳票データ辞書を編集

.INC
→ データ構造を変更した場合にred2inc等で用意・更新

.CBL
→ 値の取得・計算・編集・帳票項目への設定を追加
```

標準COBOLソースは `/opt/jma/weborca/app/cobol/` 配下を参照する。配下にサブディレクトリがある場合があるため、元ファイルが必ず `cobol/` 直下にあるとは限らない。今回のビルド対象にするカスタム `.CBL` は `/usr/local/site-jma-receipt/cobol/` 直下へ置く。 [S0][S2]

既存プログラムが既に渡している値を別の場所にも表示するだけなら、必ずしもデータ取得ロジックの追加は必要ない。作業要否は、レイアウト・データ構造・処理のどれを変えるかで決める。 [S3][S4]

### ★パターン3：帳票を新規作成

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

オンライン帳票の公式命名規約では、ユーザプログラムのモジュール名は先頭を `A` にする。標準モジュールの同名上書きを基本手順にしない。 [S6]

---

## 3．配置：編集・保管側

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

これは配置先の一覧であり、各帳票で全種類のファイルを作成するという意味ではない。`doc`・`init`・`screen` 等は公式ディレクトリ資料では未使用とされる箇所もあるが、今回提示されたスクリプトには存在時にコピーする処理が残っている。**コピー処理があることと、WebORCAがその資材を実際に利用することは別。** [S0][S2]

---

## 4．ビルド：実機スクリプトの確定動作

この節の動作説明は、提示されたスクリプト本体を根拠とする。 [S0]

### 4-1．環境設定を読み込む

```text
JMARECEIPT_ENVが未設定・空
→ /opt/jma/weborca/app/etc/jma-receipt.env を使用

指定された環境ファイルが存在しない
→ exit 0で終了

存在する
→ . "$JMARECEIPT_ENV" 相当の処理で読み込む
→ umask 022
```

したがって、コンパイラや実際の配置先はスクリプトにすべて直接書かれているわけではない。

| 変数 | 役割 |
|---|---|
| `SITESRCDIR` | 編集用ソース・資材の基点。標準配置は `/usr/local/site-jma-receipt/`。 |
| `SITELIBDIR` | コンパイルした `.so` の出力先。標準配置は `/opt/jma/weborca/site-lib/`。 |
| `SITEDIR` | フォーム・スクリプト・定義等の配置先の基点。 |
| `COBOL` / `COBOLFLAGS` | 使用するコンパイルコマンド／そのオプション。 |
| `PATCHCOPYDIR` / `COPYDIR` | コンパイル時のCOPY句探索先。 |
| `CPP` / `LDDEFDIR` | `lddef` 資材を処理するプリプロセッサ／include探索先。 |
| `SYSCONFDIR` | カスタム `etc/` のファイルのコピー先。**`site-lib/etc/` と決めつけない。** |

標準配置は公式資料で確認できるが、上記変数の現在の値は環境ファイルを読み込んだ結果で決まる。 [S1][S2]

設定値を表示する確認コマンド。ビルド処理は実行しない。

```bash
sudo -u orca bash -c 'JMARECEIPT_ENV=${JMARECEIPT_ENV:-/opt/jma/weborca/app/etc/jma-receipt.env}; test -f "$JMARECEIPT_ENV" || exit 1; . "$JMARECEIPT_ENV"; printf "%s\n" "JMARECEIPT_ENV=$JMARECEIPT_ENV" "SITESRCDIR=$SITESRCDIR" "SITELIBDIR=$SITELIBDIR" "SITEDIR=$SITEDIR" "COBOL=$COBOL" "COBOLFLAGS=$COBOLFLAGS" "PATCHCOPYDIR=$PATCHCOPYDIR" "COPYDIR=$COPYDIR" "CPP=$CPP" "LDDEFDIR=$LDDEFDIR" "SYSCONFDIR=$SYSCONFDIR"'
```

`jma-receipt.env` 自体は、公式ディレクトリ資料ではメンテナンス不可。確認のために表示することと、標準環境ファイルを編集することは分ける。 [S2]

### 4-2．`.INC` は事前に用意する

**今回のスクリプト本体には `red2inc` の呼び出しがない。** `.red` からCOPY句を自動生成する工程を、このスクリプトの機能として数えない。

COPY句を新規作成・更新する場合のツールは `red2inc`。次は公式の生成例を配置先に合わせた例で、`red2inc` が導入済みで、出力先ディレクトリが存在し、実行ユーザーに書き込み権限があることが前提。ファイル名と構造名は実際のCOBOLに合わせる。 [S4][S8]

```bash
red2inc /usr/local/site-jma-receipt/form/A13001H01.red A13001H01 -o /usr/local/site-jma-receipt/cobol/copy/A13001H01.INC
```

**既存帳票の辞書構造を変更していないなら、むやみにCOPY句を作り直す必要はない。** 差し込みデータ構造を変更した場合に、`.red`・`.INC`・`.CBL` の整合を取る。

### 4-3．`.CBL` をコンパイルし、`.so` を直接生成する

```text
対象
${SITESRCDIR}/cobol/ 直下の、名前の末尾が大文字CBLの資材

出力名
末尾CBLをsoに置換
例：A13001H01.CBL → A13001H01.so

出力先
${SITELIBDIR}/A13001H01.so
```

主要処理は次の形。

```bash
${COBOL} ${COBOLFLAGS} -o ${SITELIBDIR}/${m} -I ${PATCHCOPYDIR} -I ${COPYDIR} -I ${SITESRCDIR}/cobol/copy ${SITESRCDIR}/cobol/${f}
```

**この実装は、`.so` をソース側に作ってから `cp` しているのではない。`-o` で実行領域へ直接出力する。** コンパイル前に `${SITELIBDIR}` を作成する処理はこのスクリプト本体にはないため、出力先ディレクトリが存在し、実行ユーザーに書き込み権限があることが前提。 `.INC` はコンパイル時に参照するもので、このスクリプトでは `cobol/copy/` を実行領域へ丸ごとコピーしていない。

また、更新日時による差分判定や、コマンド引数で特定の `.CBL` だけを指定する処理はない。**実行するたびに対象の `.CBL` 全件をコンパイルしようとする。**

### 4-4．スクリプト類は加工して配置する

```text
対象
scripts/daily
scripts/kaisei
scripts/monthly
scripts/kentan
scripts/allways
scripts/tools

配置先
${SITEDIR}/同じ相対パス/
```

ファイル内の `@jma-receipt-env@` を `/opt/jma/weborca/app/etc/jma-receipt.env` に置換し、出力先ファイルへ書き込む。その後、`chmod +x` で実行権限を付ける。**単純な `cp` だけではない。**

### 4-5．`lddef/` はプリプロセッサ処理して配置する

```text
${SITESRCDIR}/lddef/ファイル
        ↓
$CPP -I"${LDDEFDIR}" -x c
        ↓
${SITEDIR}/lddef/ファイル
```

`#include` 等を扱うプリプロセッサ処理であり、COBOLから `.so` を作るコンパイルとは別の工程。**`lddef/` の資材も、単純コピーではない。**

### 4-6．フォーム・データ・レコード定義等はコピーする

```text
対象ディレクトリ
 data / doc / form / init / record / screen

コピー元
${SITESRCDIR}/各ディレクトリ/ファイル

コピー先
${SITEDIR}/同じディレクトリ/
```

**`.red` はここでコピーされる。`.red` を `.so` にコンパイルするわけではなく、この段階で患者データを差し込んだり、PDFを生成したりもしない。**

処理は各対象ディレクトリ直下のファイルが対象で、サブディレクトリを再帰コピーする処理ではない。`.red` などの拡張子による選別もしていないため、処理対象ディレクトリに置いたバックアップファイル等もコピーされ得る。

### 4-7．`etc/` はシステム設定先へコピーする

```text
${SITESRCDIR}/etc/ファイル
        ↓ cp
${SYSCONFDIR}/
```

**`etc/` に置いたファイルは、単なる帳票フォームではなく設定ファイル側へ配置される。** 既存設定への上書きや権限エラーに注意する。`SYSCONFDIR` の実値は4-1の確認コマンドで確認する。

### 4-8．このスクリプトが自分で行っていない処理

```text
red2incによる.INC生成
WebORCAの1031・3001・3002等への登録
帳票の実行・テスト印刷
印刷用PDFの生成
WebORCAサービスの停止・起動・再起動
不要になった古いモジュールの自動削除
処理全体のロールバック
専用の固定ログファイルへの一括保存
```

これは提示されたスクリプト本体の処理範囲。読み込まれる環境ファイルや、呼び出される外部コマンドの内部動作を、確認せず追加して説明しない。

---

## 5．ビルドの実行と、成功判定

### 実行コマンド

```bash
sudo -u orca /opt/jma/weborca/app/scripts/allways/site-upgrade.sh
```

これは**確認だけのコマンドではない**。対象モジュールの生成・上書きと、資材・設定ファイルの配置を実際に行う。必要な資材を用意し、既存のソース・実行用資材を退避したうえで実施する。退避先は上記の処理対象ディレクトリ外にする。 [S0]

Jammy公式ページの掲載例は `sudo - orca ...` だが、本メモの実行例はorcaユーザー指定として `sudo -u orca ...` としている。 [S1]

### `done` は成功の保証ではない

提示実装は、コンパイルコマンドの直後に無条件で `echo "done"` を実行している。コンパイルの終了コードを確認する `if` 等はない。コピー工程も同様に、各操作の成功判定を行わず末尾で `done` を表示する。 [S0]

```text
Building A13001H01.so...done
→ これだけでコンパイル成功と判断しない

Copying data files...done
→ これだけで全コピー成功と判断しない
```

スクリプト本体には `set -e` や失敗時の中断処理もない。実行環境による挙動の違いはあるが、**途中の失敗があっても最後のechoまで進み、終了コード0になる可能性がある。**

出力したエラー、生成・配置ファイルの更新、帳票の実行結果を合わせて確認する。`.so` が存在していても、前回のファイルが残っているだけの可能性がある。

---

## 6．WebORCA画面への登録・表示

### オンライン帳票

```text
101 システム管理マスタ
        ↓
1031 出力先プリンタ割り当て情報
        ↓
対象帳票でユーザプログラムを選び、プログラム名を登録
        ↓
プリンタ名を設定
        ↓
対応する業務画面で通常の帳票発行操作
```

例：プログラムIDが `A13001H01` なら、その名前を登録する。`.red` のパスをユーザプログラム名欄に登録するという意味ではない。未インストールのユーザプログラム名を設定すると、赤字表示と未インストールのメッセージが出る。 [S6][S7]

**`site-upgrade.sh` 実行だけで、新しい帳票ボタンやメニュー項目が自動追加されるわけではない。** オンライン帳票は該当するカルテ・処方箋・領収書等の既存の出力操作から利用する。

### 日次・月次統計帳票

| 登録先 | 実行画面 |
|---|---|
| `3001 統計帳票出力情報（日次）` | `51 日次統計` |
| `3002 統計帳票出力情報（月次）` | `52 月次統計` |

プログラム名・パラメータ等を登録し、対応する統計業務から実行する。公式の例では、登録した帳票番号に対応する位置で実行可能になる。 [S8]

### 県単独処理等

`customize_howto.html` にある `.bd`・`kentan.inc`・起動シェル・`3004 県単独情報画面` は、その資料に記載された別の起動経路。**すべてのオンライン帳票に必須の工程として混ぜない。** [S10]

---

## 7．印刷時の仕組み

### ビルドと印刷は別のタイミング

```text
【事前：site-upgrade.sh】
.CBLをコンパイル
フォーム・定義・スクリプト等を配置

【印刷時：対象業務から実行】
帳票プログラムが必要な値を取得・編集
        ↓
帳票用データ構造の各項目へ値を設定
        ↓
印刷処理へ渡す
        ↓
帳票テンプレート＋印字データから印刷データを生成
        ↓
設定された印刷経路へ送る
```

**`.INC` 自体に患者情報を書き込むわけではない。** `.INC` で定義された構造をプログラムが使用し、実行時に値を設定する。 [S3][S4]

### ORCSMKPRT・ORCSMKPRTSITE

従来のMONPE公式説明では、COBOLから `ORCSMKPRT` 等の印刷用サブプログラムを呼び、フォームへ渡す印字データをファイルに書き出す流れが示されている。オンライン帳票カスタマイズ資料には、カスタム帳票用として `ORCSMKPRTSITE` を用いる説明もある。**全帳票の呼び出しが一律に `ORCSMKPRT` だけ、とはしない。** [S3][S6]

### red2ps・PDFについて

```text
古いMONPEの説明
red2ps → PostScript生成

MONPE 0.6.20の説明
フォント埋め込みPDFを生成
```

MONPE取扱説明書には、`red2embed` によるデータ埋め込みやMONPEのPDFエクスポートも記載されている。ただし、**今回提示された `site-upgrade.sh` にこれらの呼び出しはなく、現在のWebORCA内部の印刷コマンド列や一時ファイルの固定パスは、このスクリプトからは決まらない。** [S0][S3][S4][S11]

したがって、現在のWebORCAについて「必ず `red2ps → PostScript → lp`」と固定しない。

### サーバー印刷／クライアント印刷

```text
サーバー印刷
→ サーバー側の印刷経路でプリンタへ送る

クライアント印刷
→ 印刷データをクライアント側へ渡す
→ ORCAMO拡張等を利用して端末のプリンタへ印刷
```

クライアント印刷では、1031のプリンタ名をORCAMO拡張で端末の実プリンタへ割り当てる。**プリンタ名・帳票プログラム名・フォームファイル名はそれぞれ別の設定項目。** [S1][S9]

---

## 8．ログ：どこに何が出るか

### 8-1．コンパイル・配置のメッセージ

**提示された `site-upgrade.sh` 本体は、専用の固定ログファイルを作成していない。** 進捗表示は標準出力へ、コンパイラやコピーコマンドのエラーはそのコマンドの出力先へ出る。端末から実行した場合、まずその端末の出力を見る。 [S0]

WebORCA本体ログにビルドログが必ず一括保存されるわけではない。保存したい場合は、実行時に明示的に記録する。

5節の単純実行の**代わりに**使うログ保存付きコマンド：

```bash
(set -o pipefail; log="$HOME/site-upgrade-$(date +%Y%m%d-%H%M%S).log"; sudo -u orca /opt/jma/weborca/app/scripts/allways/site-upgrade.sh 2>&1 | tee "$log")
```

`orcauser` で実行すれば、`/home/orcauser/site-upgrade-日時.log` に保存しながら画面にも表示する。本メモで追加した保存先であり、ORCA標準の自動ログ名ではない。

`pipefail` はパイプを構成するコマンドの終了状態に関する設定。**スクリプト内部で失敗が終了コードに反映されなければ、それを追加しただけで全失敗を検出できるわけではない。** [S0][S12]

### 8-2．帳票実行・サーバー側の確認

```bash
sudo tail -n 200 /opt/jma/weborca/log/jma-receipt-weborca.log
```

```bash
sudo tail -f /opt/jma/weborca/log/jma-receipt-weborca.log
```

WebORCAサーバー側のエラーを確認する入口。すべての帳票の詳細ログがここに必ず出る、という意味ではない。 [S1][S13]

```text
マスターメニュー → バッチログ
→ 各種バッチ処理として記録されたログ

ログイン画面右下 → 操作ログ
→ クライアントの操作・画面処理・処理時間

ORCAMO拡張のデバッグログ表示 → ON
→ Chrome開発者ツールのコンソール
→ クライアント印刷側の切り分け
```

コンパイルログ・サーバーログ・バッチログ・クライアントログを同じものとして扱わない。 [S1][S9]

---

## 9．配置後の確認例

以下のファイル名は例。実際の資材名へ置き換える。

### 実行モジュール・フォームの日時とサイズ

```bash
stat -c '%n | size=%s bytes | mtime=%y | owner=%U:%G | mode=%a' /opt/jma/weborca/site-lib/A13001H01.so /opt/jma/weborca/site-lib/form/A13001H01.red
```

### フォームが編集元と同じ内容で配置されたか

```bash
cmp /usr/local/site-jma-receipt/form/A13001H01.red /opt/jma/weborca/site-lib/form/A13001H01.red
```

`cmp` は一致時に通常何も表示せず、不一致や読取りエラーがあればその内容を表示する。比較だけで、ファイルは変更しない。 [S14]

### 最終確認

```text
ビルドのエラーがないこと
        ↓
対象.soと.redが今回の資材として配置されたこと
        ↓
1031等で正しいプログラム・プリンタが指定されていること
        ↓
対象業務から試験データで帳票発行
        ↓
差し込み値・文字切れ・位置・ページ数・プリンタを確認
```

**ファイルが存在すること、コンパイルが通ること、帳票が正しく印刷されることは、それぞれ別の確認。**

---

## 10．試験直前用まとめ

```text
★MONPE
.redのレイアウト・帳票データ辞書を作る

★red2inc
.redの帳票データ辞書から.INCを生成する
今回のsite-upgrade.shには組み込まれていない

★.INC
実データではなくCOBOLのデータ構造定義
.CBLのCOPY句で使用

★編集用資材
/usr/local/site-jma-receipt/

★site-upgrade.sh
/opt/jma/weborca/app/scripts/allways/site-upgrade.sh

大文字.CBLを全件コンパイル
→ .soを${SITELIBDIR}へ直接出力

scripts
→ 環境ファイルの参照文字列を置換して配置・実行権限付与

lddef
→ プリプロセッサで処理して配置

data/doc/form/init/record/screen
→ 各ディレクトリ直下のファイルをコピー

etc
→ ${SYSCONFDIR}へコピー

★標準の実行領域
/opt/jma/weborca/site-lib/

★登録
1031：オンライン帳票
3001 → 51：日次統計
3002 → 52：月次統計

★印刷
帳票プログラムが値を取得・編集
→ 帳票フォームと印字データで印刷データを生成
→ サーバー印刷／クライアント印刷

★ログ
site-upgrade.sh自身の固定ログファイルはない
→ 実行端末の出力
→ 必要なら2>&1 | teeで明示保存

WebORCA実行時
→ /opt/jma/weborca/log/jma-receipt-weborca.log 等
→ バッチログ・操作ログ・拡張ログも用途で使い分け

★重要
doneの表示だけで成功と判断しない
コピーは移動ではないため、編集元は残る
site-upgrade.shだけでは画面登録・印刷まで完了しない
```

---

## 資料・根拠

- [S0] 利用者が本会話に提示した実機の `site-upgrade.sh` 全文。本文のコンパイル対象、直接出力、加工・コピー、終了判定、ログの有無はこのコードを根拠とする。実機でのビルド成功をこちらで確認したという意味ではない。
- [S1] ORCA公式「Ubuntu 22.04 LTSのインストール／WebORCAオンプレ版の留意事項」
  https://www.orca.med.or.jp/receipt/users/download/jammy/index.html
- [S2] ORCA公式「ディレクトリ構成資料」
  https://ftp.orca.med.or.jp/pub/data/receipt/download/jammy/directory-composition_20230331.pdf
- [S3] ORCA公式「帳票設計（MONPE）」
  https://www.orca.med.or.jp/receipt/users/tec/monpe.html
- [S4] ORCA公式配布「MONPE取扱説明書 0.6.20-1」特に58頁・61頁
  https://ftp.orca.med.or.jp/pub/data/receipt/tec/monpe-manual-0.6.20-1.pdf
- [S5] ORCA公式配布「帳票カスタマイズツール MONPE 簡易操作書」
  https://ftp.orca.med.or.jp/pub/data/nintei/form-custom-tool-monpe.pdf
- [S6] ORCA公式「オンライン帳票ユーザカスタマイズについて」
  https://www.orca.med.or.jp/receipt/users/tec/report.html
- [S7] ORCA公式マニュアル「1031 出力先プリンタ割り当て情報」
  https://orcamanual.orca.med.or.jp/gairai/chapter/5-1-1031/
- [S8] ORCA公式「統計帳票の作成方法について」特に44頁・47～49頁。旧版の配置場所・印刷コマンドを現行環境へ無条件に流用しない。
  https://ftp.orca.med.or.jp/pub/data/receipt/tec/toukei_manual_ver400.pdf
- [S9] ORCA公式「WebORCAログイン画面説明」ORCAMO拡張・操作ログ
  https://www.orca.med.or.jp/receipt/users/cloud/weborcalogin.html
- [S10] ORCA公式「カスタマイズ作成したプログラムを動作させる方法について」
  https://www.orca.med.or.jp/receipt/users/tec/customize_howto.html
- [S11] ORCA公式「MONPEのバージョンアップについて（日レセ4.7.0）」
  https://ftp.orca.med.or.jp/pub/data/receipt/tec/monpe-version-up-for-ver470.pdf
- [S12] GNU Bash公式マニュアル「Pipelines」
  https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
- [S13] ORCA公式「SSLクライアント認証の利用（WebORCAオンプレ版）」本体ログの記載
  https://www.orca.med.or.jp/receipt/users/use/glserver_ssl_client_verification4.html
- [S14] Ubuntu公式manページ「cmp」
  https://manpages.ubuntu.com/manpages/jammy/man1/cmp.1.html