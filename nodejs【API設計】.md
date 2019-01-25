# API設計書
### users.js　

|mainpath|subpath|request|responce|処理内容|Get or Post|
|:---:|:---:|:---:|:---:|:---:|:---:|
|/users|/clientuseradd| json | json| 生徒側のアカウント登録を行う |POST|
|/users|/adminuseradd|json|json|管理者側のアカウント登録|POST|
 ---
### subject.js

|mainpath|subpath|request|responce|処理内容|GetorPost|
|:---:|:----:|:----:|:----:|:----:|:---:|
|/subject|/findsubject?subjectid=""|query|json|subjectidと一致するデータを返す|Get|
|/subject|/getallsubject|なし|json|登録されているすべての科目を返却する|Get|
|/subject|/updatesubject|json|json|subjectidをもとに編集を行う|Post|
---
### userlogin.js

|mainpath|subpath|request|responce|処理内容|GetorPost|
|:---:|:----:|:----:|:----:|:----:|:---:|
|/login|/clientlogin|json|json|生徒側のログイン|POST|
|/login|/adminlogin|json|json|管理者側のログイン|POST|
----
### group.js

|mainpath|subpath|request|responce|処理内容|GetorPost|
|:---:|:----:|:----:|:----:|:----:|:---:|
|/group|/getallgrouplist|query(sesionid)|json|管理者＆教員が登録したグループをすべて返却する|GET|
|/group|/getpassphrase|query(sessionid,adminemail,groupname)|json|パスフレーズを返却する|GET|
|/group|/addgroup|query(sessionid),json|json|グループ追加処理|POST|

---
## ファイル構成
-appapi
  - config 
     - sqlconfig.js => sql接続時の設定ファイル
  - routes
    - module
      - random.js => npmのcryptoを利用し、ランダムな文字列＆数値を生成する
      - uniquvalue.js => 一意なsessionidを生成するモジュールあり

  