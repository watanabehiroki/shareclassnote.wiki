# angular7【利用者側】

## url一覧(routing module)

- path:'/login'
   - component: logincomponent
---
## coponent
### ログイン画面

- /src/login/logincompnent
#### function一覧
|関数名|変数|返却値|処理内容|その他|
|:----:|:----:|:----:|:----:|:----:|
|submitclick|なし|なし|Login情報を確認する||

---
## Service
### ローカルストレージサービス
- sessionidとrefressionidをwebブラウザに搭載されているlocalStageを使い保存させる。
#### local-Strage.service
- function一覧

|function名|変数|返却地|処理内容|その他|
|:---:|:---:|:---:|:----:|:---:|
|setsessionjson|sessionid|なし|sessionidだけを登録する||
|setrefressionid|refressionid|なし|refressionidだけを登録する登録する||
|setrefressionsessionid|refressionid,sessionid|なし|refressionidとsessionidを登録する||
|getsessionrefression|なし|json|sessionidとrefressionidをjson形式で返却する||
|getLocalStrage|json形式(jsonvalue)|なし|json形式でlocalstrageに保存する||
|getLocalStrage|なし|なし|LocalStrageからsesisonidとrefressionidを取得する||