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

<ArbitraryFileIdentifier>0000000007,a490119c-887b-4228-8ac9-755b19409d49</ArbitraryFileIdentifier>

★結果ファイル

OQSsiquc01res_OYYYYMMDD0F1.xml

<!--  処理実行日時(YYYYMMDDHHmmss) -->
    <ProcessExecutionTime>YYYYMMDDHHmmss</ProcessExecutionTime>
<!--  資格確認日 -->
    <QualificationConfirmationDate>YYMMDD</QualificationConfirmationDate>
<!--  医療機関コード -->
    <MedicalInstitutionCode>1234567890</MedicalInstitutionCode>
<!--  任意のファイル識別子(医療機関固有項目) -->
    <ArbitraryFileIdentifier>,</ArbitraryFileIdentifier>

↓

OQSsiquc01res_OYYYYMMDD0F1.xml

<!--  処理実行日時(YYYYMMDDHHmmss) -->
    <ProcessExecutionTime>YYYYMMDDHHmmss</ProcessExecutionTime>
<!--  資格確認日 -->
    <QualificationConfirmationDate>YYMMDD</QualificationConfirmationDate>
<!--  医療機関コード -->
    <MedicalInstitutionCode>1234567890</MedicalInstitutionCode>
<!--  任意のファイル識別子(医療機関固有項目) -->
    <ArbitraryFileIdentifier>,</ArbitraryFileIdentifier>

-------------------------------------------------------------------------------------------------------------

★要求ファイル

<ArbitraryFileIdentifier>0000000007,453ae973-c909-44a1-b2fa-06686e91e73d</ArbitraryFileIdentifier>

★結果ファイル

OQSsiquc01res_OYYYYMMDD0F2.xml

<!--  処理実行日時(YYYYMMDDHHmmss) -->
    <ProcessExecutionTime>YYYYMMDDHHmmss</ProcessExecutionTime>
<!--  資格確認日 -->
    <QualificationConfirmationDate>YYMMDD</QualificationConfirmationDate>
<!--  医療機関コード -->
    <MedicalInstitutionCode>1234567890</MedicalInstitutionCode>
<!--  任意のファイル識別子(医療機関固有項目) -->
    <ArbitraryFileIdentifier>,</ArbitraryFileIdentifier>

↓

OQSsiquc01res_OYYYYMMDD0F2.xml

<!--  処理実行日時(YYYYMMDDHHmmss) -->
    <ProcessExecutionTime>YYYYMMDDHHmmss</ProcessExecutionTime>
<!--  資格確認日 -->
    <QualificationConfirmationDate>YYMMDD</QualificationConfirmationDate>
<!--  医療機関コード -->
    <MedicalInstitutionCode>1234567890</MedicalInstitutionCode>
<!--  任意のファイル識別子(医療機関固有項目) -->
    <ArbitraryFileIdentifier>,</ArbitraryFileIdentifier>
```