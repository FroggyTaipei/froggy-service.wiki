## Docker Install
### Mac
1. **不要**直接透過homebrew安裝，如`brew install docker`，這只有docker CLI，沒有實際server功能
2. Mac OS 10.12之前的版本需要裝Toolbox，之後的版本直接安裝[Docker for Mac](https://store.docker.com/editions/community/docker-ce-desktop-mac)
    - Requires Apple Mac OS Sierra 10.12 or above. Download Docker Toolbox for previous OS versions.
3. 推薦terminal: [iTerm2](https://www.iterm2.com/)
4. 推薦編輯器：vscode，有docker extension
5. 指令auto complete工具：[shell-completion](https://docs.docker.com/docker-for-mac/#install-sehll-completion)

## Docker Samples
* [Docker Samples](https://github.com/dockersamples)

## Docker + Travis CI Samples
* [Laravel-starter](https://github.com/bkuhl/laravel-starter/blob/travis-ci/.travis.yml)

## Docker Swarm Deploy
### Image
專案部署時用的檔案`docker-stack.yml`需要事先build好兩組映像檔: `froggy-service-nginx`、`froggy-service-api`
* nginx
```
$ docker image build --rm -t froggy-service-nginx -f nginx/Dockerfile .
```
* backend api
```
$ docker image build --rm -t froggy-service-api ./backend
```
這兩個映像檔會儲存`.env`隱私設定檔，無法公開發布到docker hub（有先開forggytaipei的組織，private repo要付費，1個月7美金），目前打算將映像檔存放在local machine，可以照docker registry(5000 port)的方式設定，讓每個node都可存取，作法是用routing mesh的方式，在manager node先把映像檔build好，然後push到127.0.0.1:5000
```
$ docker service create --name registry --publish 5000:5000 registry
```
```
$ docker tag froggy-service-nginx 127.0.0.1:5000/froggy-service-nginx
$ docker push 127.0.0.1:5000/froggy-service-nginx
```
```
$ docker tag froggy-service-api 127.0.0.1:5000/froggy-service-api
$ docker push 127.0.0.1:5000/froggy-service-api
```

### deploy
```
$ docker stack deploy -c docker-stack.yml froggy-service
```

### GCE部署
* [Docker Swarm on Google Compute Engine](https://rominirani.com/docker-swarm-on-google-compute-engine-364765b400ed)