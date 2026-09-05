```
★顔認証結果ファイル

OQSsiquc01res_face_0001xxxxxxxxxoxxxxxxxxxo_YYYYMMDDHHmmss.xml

<!--  処理実行日時(YYYYMMDDHHmmss) -->
    <ProcessExecutionTime>YYYYMMDDHHmmss</ProcessExecutionTime>
<!--  資格確認日 -->
    <QualificationConfirmationDate>YYMMDD</QualificationConfirmationDate>
<!--  医療機関コード -->
    <MedicalInstitutionCode>1234567890</MedicalInstitutionCode>

↓

OQSsiquc01res_face_0001xxxxxxxxxoxxxxxxxxxo_YYYYMMDDHHmmss.xml

<!--  処理実行日時(YYYYMMDDHHmmss) -->
    <ProcessExecutionTime>YYYYMMDDHHmmss</ProcessExecutionTime>
<!--  資格確認日 -->
    <QualificationConfirmationDate>YYMMDD</QualificationConfirmationDate>
<!--  医療機関コード -->
    <MedicalInstitutionCode>1234567890</MedicalInstitutionCode>

-------------------------------------------------------------------------------------------------------------

★FileCategory区分

FileCategory=1　→　pdf
FileCategory=2　→　xml

-------------------------------------------------------------------------------------------------------------

★pdfデータを要求するファイル

<ReqFileCategory>が「1」の「resファイル」の「ファイル名」を変更

・pdfファイルのファイル名「_ ～ .」までを、reqファイルと同名に変更

reqファイル
TKKsiquc01req_OYYMMDDXXXXXXXXXXXXX.xml
YZKsiquc01req_OYYMMDDXXXXXXXXXXXXX.xml

↓

pdfファイル
TKKsiquc01req_OYYMMDDXXXXXXXXXXXXX.pdf
YZKsiquc01req_OYYMMDDXXXXXXXXXXXXX.pdf

または

・/mnt/onshi/bak配下の「.tttファイル」と同名に変更

tttファイル
TKKsiquc01req_OYYMMDDXXXXXXXXXXXXX.ttt
YZKsiquc01req_OYYMMDDXXXXXXXXXXXXX.ttt

↓

pdfファイル
TKKsiquc01req_OYYMMDDXXXXXXXXXXXXX.pdf
YZKsiquc01req_OYYMMDDXXXXXXXXXXXXX.pdf

-------------------------------------------------------------------------------------------------------------

★XMLデータを要求するファイル

<ReqFileCategory>が「2」の「reqファイル」の特定項目
<ReqFileCategory>が「2」の「resファイル」の特定項目を編集し、「reqファイル」と同じにする

reqファイル
TKKsiquc01req_OYYMMDDXXXXXXXXXXXXX.xml
YZKsiquc01req_OYYMMDDXXXXXXXXXXXXX.xml

<MedicalInstitutionCode>1234567890</MedicalInstitutionCode>
<ArbitraryFileIdentifier>XXXXXXXXXX,XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX</ArbitraryFileIdentifier>

↓

TKKsiquc01res_OYYMMDD00000000000.xml
YZKsiquc01res_OYYMMDD00000000000.xml

<!-- 処理実行日時  -->
    <ProcessExecutionTime>YYYYMMDDHHmmss</ProcessExecutionTime>
<!-- 要求任意のファイル識別子(医療機関固有項目)  -->
      <ReqArbitraryFileIdentifier>XXXXXXXXXX,XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX</ReqArbitraryFileIdentifier>
<!-- 要求医療機関(薬局)コード  -->
      <ReqMedicalInstitutionCode>1234567890</ReqMedicalInstitutionCode>
```