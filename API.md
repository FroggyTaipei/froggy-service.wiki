## Model Restful API
1. GET: Region list /api/regions/
2. GET: Type list /api/types/
3. POST: File create /api/files/temp/
4. DELETE: File delete /api/files/temp/
5. GET: Case list (server side)，視前端使用的datatable套件而定
6. GET: Case detail /api/cases/<id>
7. POST: Case create /api/cases/

目前先用單一token呼叫，在header帶入
```
Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b
```