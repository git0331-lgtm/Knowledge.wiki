```csharp
host    replication     all             192.168.5.50/32       md5   ・・・ 192.168.5.50からのレプリケーション接続を許可
host    all             all             all                   trust ・・・ 全ての接続を許可

※ replication
レプリケーション接続に関しての設定

※ md5
パスワード認証要求
パスワードはmd5ハッシュ化される

※ trust
パスワード認証要求なし

※ 適用順序
上から順に評価され、最初に一致するルールが適用
最下部の host all all trust は上部の設定が全て無視される