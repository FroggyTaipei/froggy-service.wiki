### django-stroage + s3
* [How to Setup Amazon S3 in a Django Project](https://simpleisbetterthancomplex.com/tutorial/2017/08/01/how-to-setup-amazon-s3-in-a-django-project.html)

### environment settings
```
# .env.sample
USE_AWS_S3=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_STORAGE_BUCKET_NAME=
```

### Todo
1. 使用ckeditor_uploader上傳至s3時，客製化上傳path，期望看到以下結果：
    ```
    bucket
    ├── 3DjvE4 # 案件編號
    │   ├── 施工完成.png
    └── └── 公文.png
    ```
    相關參考：
    * https://stackoverflow.com/questions/52123097/ckeditor-uploader-dynamic-image-upload-path