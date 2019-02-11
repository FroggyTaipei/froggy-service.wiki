大家好，我們嘗試做出一個不會烙賽的選民服務網站，由於團隊成員web開發都是1~2年，希望不吝給予一些協助與建議。

系統架構圖：
![Architecture diagram](https://github.com/FroggyTaipei/froggy-service/blob/master/architecture.png)

採前後分離，表單送出及檔案上傳的驗證是採Auth0的Facebook Accountkit電話驗證

#### Backend: Django + Rest Framework
* 寄信：[sendgird-python](https://github.com/sendgrid/sendgrid-python)
* 後台：
  - [django-suit v.1](https://django-suit.readthedocs.io/en/latest/)
  - [django-fsm](https://github.com/viewflow/django-fsm)
  - [django-ckeditor](https://github.com/django-ckeditor/django-ckeditor)
* Media:
  - [django-stroages](https://django-storages.readthedocs.io/en/latest/)
* API:
  - [django-restframework-jwt](https://github.com/GetBlimp/django-rest-framework-jwt)
#### Frontend: Vue + webpack
* 案件查詢：[vue-tables-2](https://www.npmjs.com/package/vue-tables-2)

任何形式的issue或contribute都非常歡迎～～