## Model Restful API
1. GET: Region list /api/regions/
2. GET: Type list /api/types/
3. POST: File create /api/files/temp/
```
{
    "case_uuid": "54eaa9c1-d4de-4717-8738-40991a6cef06",
    "file": "/D:/img/howfun.png",
}
```
4. DELETE: File delete /api/files/temp/
5. GET: Case list /api/cases/vuetable/，配合前端vuetable-2 Server side render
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
```
{
    "uuid": "54eaa9c1-d4de-4717-8738-40991a6cef06",
    "title": "上班時段計程車過多",
    "content": "test",
    "location": "台北市松山區復興北路",
    "username": "王大明",
    "mobile": "0972505938",
    "email": "travishen.tw@gmail.com",
    "address": "台北市松山區南路3段38號7樓",
    "type": 1,
    "region": 1
}
```

目前先用單一token呼叫，在header帶入
```
Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b
```