```text
★患者登録 API

HOST   = "localhost"
PORT   = "8000"
USER   = "ormaster"
PASSWD = "ormaster"
CONTENT_TYPE = "application/xml"

req = Net::HTTP::Post.new("/orca12/patientmodv2?class=01")


↓

HOST   = "192.168.151.45"
PORT   = "8000"
USER   = "ormaster"
PASSWD = "oqs1301!Medical"
CONTENT_TYPE = "application/xml"

req = Net::HTTP::Post.new("/api/orca12/patientmodv2?class=01")

-------------------------------------------------------------------------------------------------------------

★要求ファイル

<ArbitraryFileIdentifier>0000000011,67c4b6f2-8e14-436d-a7ef-120be65f1fd0</ArbitraryFileIdentifier>

★結果ファイル

OQSsiquc01res_OYYYYMMDD0E1.xml

<!--  処理実行日時(YYYYMMDDHHmmss) -->
    <ProcessExecutionTime>YYYYMMDDHHmmss</ProcessExecutionTime>
<!--  資格確認日 -->
    <QualificationConfirmationDate>YYMMDD</QualificationConfirmationDate>
<!--  医療機関コード -->
    <MedicalInstitutionCode>1234567890</MedicalInstitutionCode>
<!--  任意のファイル識別子(医療機関固有項目) -->
    <ArbitraryFileIdentifier>,</ArbitraryFileIdentifier>

↓

OQSsiquc01res_face_0001xxxxxxxxxoxxxxxxxxxo_YYYYMMDDHHmmss.xml

<!--  処理実行日時(YYYYMMDDHHmmss) -->
    <ProcessExecutionTime>YYYYMMDDHHmmss</ProcessExecutionTime>
<!--  資格確認日 -->
    <QualificationConfirmationDate>YYMMDD</QualificationConfirmationDate>
<!--  医療機関コード -->
    <MedicalInstitutionCode>1234567890</MedicalInstitutionCode>
<!--  任意のファイル識別子(医療機関固有項目) -->
    <ArbitraryFileIdentifier>,</ArbitraryFileIdentifier>
```