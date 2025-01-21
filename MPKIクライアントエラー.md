```charps
************
手順
1.下記ファイル削除
　C:\Users\<ユーザ名>\AppData\Roaming\CybertrustMPKIClient\UpdateCertificateList.xml
2.MPKIアンインストール
　※コンパネ>プログラムのアンインストール>CybertrustManagedPKIClientアンインストール
3.MPKI再インストール
4.資格確認PC再起動
5.MPKIクライアントの起動時に「Tasktrayform」エラー発生しないことを確認
　※タスクトレイにある「CybertrustManagedPKIClient」右クリックで証明書更新を選択後
　登録されている証明書の一覧があること、また有効期限も確認
6.UpdateCertificateList.xmlが生成され、PC再起動のたびに更新日時が更新されることを確認
*************

上記で解消しない場合、MPKIクライアントのログファイルや「UpdateCertificateList.xml」ファイルを調査いたしますため、事象が発生している
端末の以下「CybertrustMPKIClient」フォルダをご取得の上、ご提供いただきたく存じます。

　C:\Users\<ユーザ名>\AppData\Roaming\CybertrustMPKIClient