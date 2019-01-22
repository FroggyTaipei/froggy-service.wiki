大家好，我們嘗試做出一個不會烙賽的選民服務網站，由於團隊成員web開發都是1~2年，希望不吝給予一些協助與建議。

先說明一下我們規劃的系統架構：
![Architecture diagram](https://github.com/FroggyTaipei/froggy-service/blob/master/architecture.png)

目前是採前後分離，表單送出及檔案上傳的驗證是採Auth0的Facebook Accountkit電話驗證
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
* 案件查詢：[vuetable-2](https://github.com/ratiw/vuetable-2)

團隊目前工作流程採簡易的Github flow + Travis CI，成功merge進master之後會建立兩組映像檔，並上傳docker hub(private)

現階段部署的規劃是在GCP開一台Load Balancer，分配流量到多台Compute Engine，配置請參考：[docker-stack-prod.yml](https://github.com/FroggyTaipei/froggy-service/blob/master/docker-stack-prod.yml)，另外有使用Cloudflare

#### 目前缺乏的技術部份及遇到的問題：
* 目前的Github flow及CI都不是很完善，也沒有CD，有熟悉Jenkins或其他工具的也許可以協助我們導入
* Docker Swarm的部署目前都是參考網路上的資源，相信上線後會遇到不少問題，希望有熟Docker或藍綠部署的大大協助我們改進

#### 社群建議的
* AccountKit有issue
* CircelCI
* 很多人推薦改用kubernetes

任何形式的issue或contributions我們都非常歡迎！！！:joy::joy::joy::joy::joy::joy: