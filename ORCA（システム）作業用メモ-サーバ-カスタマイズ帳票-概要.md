```csharp
=== 資料 ===

■オンプレ
https://www.orca.med.or.jp/receipt/users/tec/monpe.html
https://ftp.orca.med.or.jp/pub/data/nintei/form-custom-tool-monpe.pdf
https://ftp.orca.med.or.jp/pub/data/receipt/tec/monpe-version-up-for-ver470.pdf
https://www.orca.med.or.jp/receipt/users/tec/customize_howto.html

■クラウド
https://www.orca.med.or.jp/receipt/users/tec/push-api/index.html?utm_source=chatgpt.com


=== 仕組み ===

■オンプレ

=========================
          前提
=========================
/usr/lib/jma-receipt/         --- ORCA本体
/usr/local/site-jma-receipt/  --- ユーザカスタマイズ
/usr/lib/site-jma-receipt/    --- ユーザカスタマイズモジュール実行領域

.red（カスタマイズ帳票テンプレート）（xmlデータ）
.inc（COBOLデータ構造定義体）
.cbl（帳票処理プログラム）

=========================
          開発
=========================
① MONPEで帳票レイアウト作成 （.red）
② red2incでCOBOLデータ定義体作成で、後述のsite-upgrade.sh実行時に自動生成（.inc）
③ 後述の★パターン１の時は不要・★２と３の時は必要（.cbl）

★パターン1
既存帳票を編集（項目レイアウト変更・追加 - 位置変更・サイズ変更・文字追加など）

コピー元
/usr/lib/jma-receipt/form/XXXX.red

コピー先で編集
/usr/local/site-jma-receipt/form/XXXX.red


★パターン２
既存帳票を元に新項目追加（処方箋に予約日印字項目の作成など）

コピー元
/usr/lib/jma-receipt/form/XXXX.red
/usr/lib/jma-receipt/cobol/XXXX.cbl

コピー先で編集
/usr/local/site-jma-receipt/form/XXXX.red
/usr/local/site-jma-receipt/cobol/XXXX.cbl


★パターン３
帳票を新規作成

新規作成
/usr/local/site-jma-receipt/form/XXXX.red
/usr/local/site-jma-receipt/cobol/XXXX.cbl

=========================
        　 配置
=========================
① 所定のディレクトリへ配置

.cbl → /usr/local/site-jma-receipt/cobol
.red → /usr/local/site-jma-receipt/form

=========================
         ビルド
=========================
① .inc生成（※1） + コンパイル（※2）+ 所定場所にコピー（※3）
/usr/lib/site-jma-receipt/scripts/allways/site-upgrade.sh

（※1）
.inc → /usr/local/site-jma-receipt/cobol/copy

（※2）
.red → red2incによって、.redより、.incが生成（.cblコンパイル時、COPY句で読み込まれるデータ構造体）
.cbl → ソースからコンパイルし、実行モジュール（バイナリ）へ変換（.so）

（※3）
配置先
/usr/lib/jma-receipt/site-lib/

拡張子
.def
.dia
.red
.so（COBOL共有ライブラリ）

=========================
          印刷
=========================
① ORCAで印刷
② COBOL帳票プログラム内部 で ORCSMKPRT がcallされ、印刷用データ生成（※1）
③ red2psが実行され、PostScript/PDFを生成（合成（② + .red））（※2）
③ プリンプログラムがイメージをプリンタに送信（※3）

（※1）
COBOLプログラムからCALLされる印刷制御サブルーチン（ライブラリ）
実データ保存一時ファイル生成

（※2）
実データ保存一時ファイル生成・帳票テンプレートパスが与えられる

（※3）
lpなど


■クラウド（編集中）

.rb（COBOL内部処理を担うやつ）
.tlf（.red的なの）（ruby版monpe）（簡単に.redを変換させられたらいいな、地道に修正なのか）
.incは不要（レスポンスのJSONが、そもそもデータ入りデータ群）

push-exchangerとプラグインが頑張ってくれる

帳票ロジックの役割を担うプログラムをRubyで実装しないといけないのかなぁ
→ シスポさんの使わせてもらおう

結局、クラウドはJSONレスポンスをこっちがどうにかするだけ
Rubyである必要はないんだろうけど・・・帳票ツールがあるからだろう（monpe ruby）
Rubyじゃなくて、C#の高級帳票パッケージならめちゃ楽（私的に）

標準.cblを改変したのがある場合、.rbで実装しないといけないのかなぁ
→　アイソルがないことを祈る（※1）
　　もしありそうなら、Rubyは既存の利用かAIに書いてもらおう

（※1）
私事だが・・・
MNW（前職会社）の時はあった
上述の★パターン２に該当していた（カルテにバーコード印字していた - 新項目追加）
なので、クラウド以降の時、全力で標準帳票になることをお伝えして、了承いただいた（ここに何より心血を注いだ）

だって、それと同じロジックをRubyで実装しなけいけないなんて、、そんな時間ないってと
C#とかシェルスクリプトは自分用のライブラリあったから、色々作っていたけど

そしてなんと・・・スカイさん
http://www.sky.sh/orca-use/721.php
バーコードカルテ（クラウド版）、公開してくれてます（涙）2026.01.23

開発に専念させてくれるならまだしも、日中はほぼ無理、となると業後、眠い
その時、AIがあれば
