```csharp
【IP変更】
設定ファイル編集
sudo vi /etc/hosts
sudo vi /etc/network/interfaces

サービス再起動
sudo /etc/init.d/networking restart

【ftp操作】
接続
ftp
ftp>open アドレス

認証
Name: 
Password:

バイナリーモード
tp>bin

パッシブモード
ftp>passive

階層移動
tp>cd フォルダ名

ファイル取得
ftp>get ファイル名

ファイルをアップ
ftp>put ファイル名

終了
ftp>by