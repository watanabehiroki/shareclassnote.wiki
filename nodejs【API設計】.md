# API設計書
- users.js　=> path:"/users"とする.

|mainpath|subpath|request【json】|responce【json】|処理内容|

|:---:|:---:|:---:|:---:|:---:|

|/users|/clientuseradd| {firstname:string, lastname:string,firstnamekana:string,lastnamelkana:string,age:number,sex:boolean,password:string} | {result:string(success or err),password,message} | 生徒側のアカウント登録を行う |
 
