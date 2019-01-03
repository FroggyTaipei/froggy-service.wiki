## Github flow簡易流程

#### PUSH

1. 先把專案`FroggyTaipei/froggy-service` fork至自己的倉庫
2. clone自己倉庫的專案，如`ssivart/froggy-service`
3. 開發任何功能或修改bug時皆開新的branch，命名就是以你要做什麼事情，如`update-model`
```
$ git checkout -b update-model
```

4. 完成後commit，push到自己倉庫
```
$ git push --set-upstream origin update-model
```

5. 發pull request回組織的倉庫，如`ssivart/froggy-service` update-model --> `FroggyTaipei/froggy-service` master
6. 組織倉庫的專案收到pull request會跑CI測試，這時候大家也可以針對此pull request的內容做code review或留言
7. CI測試過，程式碼大家也覺得沒問題的話，就可以merge到`FroggyTaipei/froggy-service` 的master分支

#### PULL

1. 假設我們的分支`update-model`已經成功發pull request並merge回遠端倉庫，即可刪掉這個分支
```
$ git checkout master
$ git branch -D update-model
```

2. 我們要從遠端倉庫取最新的程式碼，先新增一個遠端來源，假設命名為`upstream`

```
$ git remote add upstream https://github.com/FroggyTaipei/froggy-service
```

3. 向遠端來源下載(fetch)新的程式碼
```
$ git fetch upstream
```

4. Merge至本地的master
```
$ git merge --ff-only upstream/master
``` 

5. 如果要比較本地與遠端的差別
```
$ git fetch upstream master:temp
$ git diff temp
```

### 參考
* [The Github Workflow](https://www.youtube.com/watch?v=8UguQzmswC4)
* [git flow 實戰經驗談 part1 - 別再讓 gitflow 拖累團隊的開發速度](https://blog.hellojcc.tw/2017/12/14/the-flaw-of-git-flow/)