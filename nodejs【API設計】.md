# API設計書
### users.js　

|mainpath|subpath|request|responce|処理内容|Get or Post|
|:---:|:---:|:---:|:---:|:---:|:---:|
|/users|/clientuseradd| json | json| 生徒側のアカウント登録を行う |Post|
 ---
### subject.js

|mainpath|subpath|request|responce|処理内容|GetorPost|
|:---:|:----:|:----:|:----:|:----:|:---:|
|/subject|/findsubject?subjectid=""|query|json|subjectidと一致するデータを返す|Get|
|/subject|/getallsubject|なし|json|登録されているすべての科目を返却する|Get|
|/subject|/updatesubject|json|json|subjectidをもとに編集を行う|Post|
---