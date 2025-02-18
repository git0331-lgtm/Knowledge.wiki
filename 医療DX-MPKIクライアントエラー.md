```charps
1.ファイル削除
C:\Users\<ユーザ名>\AppData\Roaming\CybertrustMPKIClient\UpdateCertificateList.xml

2.MPKIアンインストール
CybertrustManagedPKIClientアンインストール

3.MPKI再インストール

4.資格確認PC再起動

5.動作確認
・MPKIクライアントの起動時に「Tasktrayform」エラー発生しないこと
・UpdateCertificateList.xml が PC再起動のたびに日時が更新されること
・登録されている証明書の一覧
・有効期限

6.改善しない場合
フォルダを取得し、問い合わせ
C:\Users\<ユーザ名>\AppData\Roaming\CybertrustMPKIClient