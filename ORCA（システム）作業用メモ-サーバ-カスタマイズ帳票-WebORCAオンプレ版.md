```csharp
カルテ
/usr/local/site-jma-receipt/cobol      → .cbl
/usr/local/site-jma-receipt/cobol/copy → .inc
/usr/local/site-jma-receipt/form       → .red

処方箋
/usr/lib/jma-receipt/patch-lib/form    → .red

領収書
？

？ 実行モジュール配置場所
/opt/jma/weborca/site-lib/


【移行手順】
1．ORCA(1031)で使用状況を確認

2．上記の場所からファイルをコピー
※ 1で確認した帳票名が部分一致しているファイルは全てコピー
※ パーミッションを必ず確認

3．2でコピーしたファイルを移行先に配置
※ 2で確認したパーミッションにする
※ 更新防止のため、基本的には root:root

4．コンパイル
sudo - orca /opt/jma/weborca/app/scripts/allways/site-upgrade.sh

5．ORCAサービス再起動
sudo systemctl restart jma-receipt-weborca.service