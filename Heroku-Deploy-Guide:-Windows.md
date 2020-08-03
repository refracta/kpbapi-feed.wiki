```
Powershell을 실행합니다. (관리자 권한으로 실행, 시작 메뉴에서 Ctrl + Shift + Enter로 실행하면 관리자 권한으로 실행합니다.)
```
![Powershell](https://private_raw.abstr.net/github/kpbapi-feed/powershell.png)


```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
// https://chocolatey.org/install
// chocolatey 설치
```
![chocolatey](https://private_raw.abstr.net/github/kpbapi-feed/chocolatey.png)


```
choco install git heroku-cli -y
// https://chocolatey.org/packages/git
// https://chocolatey.org/packages/heroku-cli
// git, heroku-cli 설치
```
![git_heroku](https://private_raw.abstr.net/github/kpbapi-feed/git_heroku.png)


```
Powershell을 종료하고 다시 실행합니다.
```


```
heroku login
// Enter를 누른 뒤 나오는 창에서 Heroku 계정을 만들고 로그인합니다.
```
![login_heroku1.png](https://private_raw.abstr.net/github/kpbapi-feed/login_heroku1.png)
![login_heroku2.png](https://private_raw.abstr.net/github/kpbapi-feed/login_heroku2.png)
![login_heroku3.png](https://private_raw.abstr.net/github/kpbapi-feed/login_heroku3.png)
![login_heroku3.png](https://private_raw.abstr.net/github/kpbapi-feed/login_heroku4.png)


```
cd ~
// 홈 디렉토리로 이동합니다. *설치를 원하는 경로로 이동합니다.
```

```
git clone https://github.com/refracta/kpbapi-feed
cd kpbapi-feed
git commit -m "koreatech-feed"
// 소스 파일 다운로드 및 Heroku Push 준비
```
![initialize1.png](https://private_raw.abstr.net/github/kpbapi-feed/initialize1.png)
```
heroku create HEROKU_APP_NAME
// HEROKU_APP_NAME에 본인이 원하는 Heroku 앱 이름을 사용합니다.
heroku config:set KOREATECH_ID="ID"
// ID 부분에 아우누리 포털 아이디를 입력합니다. 생략 가능합니다. (로그인 권한이 필요한 게시판을 제외하고 피드를 채웁니다.)
heroku config:set KOREATECH_PW="PW"
// PW 부분에 아우누리 포털 비밀번호를 입력합니다. 생략 가능합니다. (로그인 권한이 필요한 게시판을 제외하고 피드를 채웁니다.)
heroku config:set LIGHT_MODE="true"
// Heroku에서의 사용시 속도 등의 문제로 LIGHT_MODE를 권장합니다. (요금제를 사용하거나 다른 목적인 경우 생략할 수도 있습니다.)
heroku config:set TZ="Asia/Seoul"
// Timezone을 설정합니다.
```
![initialize2.png](https://private_raw.abstr.net/github/kpbapi-feed/initialize2.png)
![initialize3.png](https://private_raw.abstr.net/github/kpbapi-feed/initialize3.png)
```
git push heroku master
// Heroku에 업로드
```
![initialize4.png](https://private_raw.abstr.net/github/kpbapi-feed/initialize4.png)
```
https://HEROKU_APP_NAME.herokuapp.com
```