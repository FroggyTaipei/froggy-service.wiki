## Model Restful API
1. GET: Region list /api/regions/
2. GET: Type list /api/types/
3. POST: File create /api/files/temp/
**需要JWT token**
```
{
    "case_uuid": "54eaa9c1-d4de-4717-8738-40991a6cef06",
    "file": "/D:/img/howfun.png",
}
```
4. DELETE: File delete /api/files/temp/`fileid`
**需要JWT token**

5. GET: Case list /api/cases/vuetable/，配合前端vuetable-2 Server side render
Query參數：
```
query: 搜尋參數
limit: 單頁筆數
orderBy: 排序欄位
ascending: 順逆排
page： 第幾頁
byColumn
```
回傳格式：
```
{
    "data": [
        {
            "number": "000001",
            "date": "2018/01/01",
            "title": "上班時段計程車過多",
            "content": "test",
            "location": "台北市松山區復興北路",
            "type": '交通運輸',
            "state": "處理中",
        },
    ],
    "count": 100,
}
```
6. GET: Case detail /api/cases/<id>
7. POST: Case create /api/cases/
**需要JWT token**
```
{
    "uuid": "54eaa9c1-d4de-4717-8738-40991a6cef06",
    "title": "上班時段計程車過多",
    "content": "test",
    "location": "台北市松山區復興北路",
    "username": "王大明",
    ~~"mobile": "0972505938",~~
    "email": "travishen.tw@gmail.com",
    "address": "台北市松山區南路3段38號7樓",
    "type": 1,
    "region": 1
}
```
## CSRF Token
1. GET: /api/csrftoken/
回傳格式
```
{"state": "867173584823448:3sDTAY:TUF8kyHSTnvojGSFcqErmm_2xIE"}
```

## JWT AccountKitUserAuthentication

1. 前端呼叫Facebook Account Kit API
2. 前端callback取得以下參數
```
code: 用來取得FB Application存取讀取權限的token
state: 後端給的csrf token
status: AccountKit驗證的狀態，如"PARTIALLY_AUTHENTICATED"
```
3. 以上參數用POST呼叫時帶入：**/api/accountkit_get_token/**
4. 成功的話取得jwt token：
```
{'jwt': 'MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEoBUyo8CQAFPeYPvv78ylh5MwFZjTCLQeb042TjiMJxG+9DLFmRSMlBQ9T/RsLLc+PmpB1+7yPAR+oR5gZn3kJQ=='}
```
5. 可以在一定時間內用此jwt token存取，呼叫時把token放到header：
```
Authorization: JWT <token>
```