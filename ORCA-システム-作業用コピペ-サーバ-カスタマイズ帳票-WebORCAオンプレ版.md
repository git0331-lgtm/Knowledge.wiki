```csharp
カルテ
/usr/local/site-jma-receipt/cobol      → .cbl
/usr/local/site-jma-receipt/cobol/copy → .inc
/usr/local/site-jma-receipt/form       → .red

処方箋
/usr/lib/jma-receipt/patch-lib/form    → .red

領収書
？

【移行手順】
１．ORCA(1031)で使用状況を確認

２．上記の場所からファイルをコピー
※ １で確認した帳票名が部分一致しているファイルは全てコピー
※ パーミッションを必ず確認

３．２でコピーしたファイルを移行先に配置
※ ２で確認したパーミッションにする
※ 基本的には更新されないように root:root にする

４．コンパイル
sudo - orca /opt/jma/weborca/app/scripts/allways/site-upgrade.sh

５．ORCAサービス再起動
sudo systemctl restart jma-receipt


？ 実行モジュール配置場所
/opt/jma/weborca/site-lib/