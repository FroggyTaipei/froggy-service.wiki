# Package used
### [django-environ](https://github.com/joke2k/django-environ)
* 根據軟體即服務(SaaS)的方法論[12-factor](https://12factor.net/zh_cn/)為django設定了環境變數取用方法

### [django-suit v.1](https://django-suit.readthedocs.io/en/latest/)
* [Demo](https://djangosuit.com/admin/)
* [admin.py](https://github.com/darklow/django-suit-examples/blob/master/admin.py)

### [django-suit-dashboard](https://github.com/pawamoy/django-suit-dashboard)

### [sendgird-python](https://github.com/sendgrid/sendgrid-python)

#### [Transactional Templates](https://github.com/sendgrid/sendgrid-python/blob/v4/use_cases/transational_templates.md)
* [Iteration usage](https://sendgrid.com/docs/ui/sending-email/using-handlebars/#iterations)
* [How to iterate array of objects in Sendgrid template?](https://github.com/sendgrid/sendgrid-nodejs/issues/221)
* [Can you send HTML in the dynamic template data](https://github.com/sendgrid/sendgrid-csharp/issues/738)
### django-fsm + django-fsm-admin
* [django-fsm](https://github.com/viewflow/django-fsm)
* [django-fsm-admin](https://github.com/gadventures/django-fsm-admin)

用來處理案件model的有機狀態，在狀態到狀態之間的轉換叫做transition，是decorator，可以在此transition function中做額外的事，如發email、壓時間及檢查等，後台用支援的django-fsm-admin，將state欄位設為readonly，此套件會根據可行的transition幫你加上按鈕來更改狀態

### [django-stroages](https://django-storages.readthedocs.io/en/latest/)
* [How to Setup Amazon S3 in a Django Project](https://simpleisbetterthancomplex.com/tutorial/2017/08/01/how-to-setup-amazon-s3-in-a-django-project.html)

**environment settings**
```
# .env.sample
USE_AWS_S3=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_STORAGE_BUCKET_NAME=
```

#### Ckeditor upload to S3
1. Bucket必須取消句選管理公開存取控制清單 (ACL)
2. AWS_DEFAULT_ACL='public-read'

**to-do**
1. 使用ckeditor_uploader上傳至s3時，客製化上傳path，期望看到以下結果：
    ```
    bucket
    ├── 3DjvE4 # 案件編號
    │   ├── 施工完成.png
    └── └── 公文.png
    ```
    相關參考：
    * https://stackoverflow.com/questions/52123097/ckeditor-uploader-dynamic-image-upload-path
