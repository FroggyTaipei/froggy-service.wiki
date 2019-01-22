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

呱吉發文後，很多人在問為什麼不放GS，其實當初的考量是後台案件處理會用到的django-ckeditor，有配合django-storage支援S3的部份。但實際上用了ckeditor uploader發現限制也很多，必須是public-read以及很難分案件資料夾去存放。
所以後來就又改回GS了：https://github.com/FroggyTaipei/froggy-service/pull/106

**environment settings**
```
# .env.sample
USE_GCS=False
GS_PROJECT_ID=
GS_BUCKET_NAME=
GS_AUTO_CREATE_BUCKET=
GS_CREDENTIALS=
```