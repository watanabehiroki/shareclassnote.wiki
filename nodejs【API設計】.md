# API設計書
- users.js　

|mainpath|subpath|request|responce|処理内容|
|:---:|:---:|:---:|:---:|:---:|
|/users|/clientuseradd| json | json| 生徒側のアカウント登録を行う |
 
- subject.js

|mainpath|subpath|request|responce|処理内容|GetorPost|
|:---:|:----:|:----:|:----:|:----:|:---:|
|/subject|/findsubject?subjectid=""|query|json|subjectidと一致するデータを返す|Get|
|/subject|/getallsubject|なし|json|登録されているすべての科目を返却する|Get|
