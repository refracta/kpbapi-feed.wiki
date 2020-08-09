# [CommaFeed](https://www.commafeed.com) 피드 캐싱 (Heroku 무료 사용자인 경우)

무료로 Heroku를 사용하는 경우 [App Sleeping on Heroku](https://blog.heroku.com/app_sleeping_on_heroku) 때문에 배포한 앱이 사용자가 없으면 일정 시간 뒤에 종료되며 이후 최초 요청이 있을 때 큰 지연 시간과 함께 다시 켜지고를 반복하기 때문에 IFTTT측에서 피드를 가져올 때 Timeout이 발생하는 것으로 보입니다.

![ifttt_failed](https://private_raw.abstr.net/github/kpbapi-feed/ifttt_failed.png)

이를 해결하기 위해서는 [Heroku에 신용 카드 정보 등록으로 계정 인증](https://devcenter.heroku.com/articles/free-dyno-hours#usage)을 해서 앱을 풀타임으로 가동시킬 수 있는 실행 시간을 받고 [UptimeRobot](https://uptimerobot.com)을 이용하여 일정 시간마다 앱에 요청을 가해 종료되지 않고 항상 대기 상태를 유지시키는 방법이 있으나 [CommaFeed](https://www.commafeed.com)에 피드를 등록하고 CommaFeed가 피드를 가져오게 한 뒤(CommaFeed측은 비로그인 LIGHT_MODE 상태에서 Timeout이 발생하지 않는 것으로 보임) 이를 Feed URL 기능을 이용하여 CommaFeed측이 제공하는 피드를 IFTTT에 적용하면 CommaFeed가 마지막으로 가져온 피드를 즉답성 있게 응답해주기 때문에 원활한 사용이 가능합니다.

### ※ 먼저 [CommaFeed](https://www.commafeed.com)에 가입합니다.
![commafeed1](https://private_raw.abstr.net/github/kpbapi-feed/commafeed1.png)

```
Generate new API key에 체크합니다.
```

![commafeed2](https://private_raw.abstr.net/github/kpbapi-feed/commafeed2.png)
![commafeed3](https://private_raw.abstr.net/github/kpbapi-feed/commafeed3.png)

```
원하는 이름으로 Category를 만듭니다.
```
![commafeed4](https://private_raw.abstr.net/github/kpbapi-feed/commafeed4.png)
![commafeed5](https://private_raw.abstr.net/github/kpbapi-feed/commafeed5.png)

```
Heroku 피드 URL을 Subscribe로 추가합니다. 이 때 아까 생성한 카테코리로 추가해야합니다. 
```
![commafeed6](https://private_raw.abstr.net/github/kpbapi-feed/commafeed6.png)
![commafeed7](https://private_raw.abstr.net/github/kpbapi-feed/commafeed7.png)

```
Feed URL을 복사합니다.
```
![commafeed8](https://private_raw.abstr.net/github/kpbapi-feed/commafeed8.png)
![commafeed9](https://private_raw.abstr.net/github/kpbapi-feed/commafeed9.png)


# Pushbullet & IFTTT 적용
### ※ 먼저 [Pushbullet](https://www.pushbullet.com)을 원하는 기기에 설치합니다.

[IFTTT - Join](https://ifttt.com/join)
```
IFTTT에 가입하고 로그인합니다.
```
![ifttt1](https://private_raw.abstr.net/github/kpbapi-feed/ifttt1.png)

[IFTTT - Send a Pushbullet notification when there's a new RSS feed item](https://ifttt.com/applets/Z6dvekxC-send-a-pushbullet-notification-when-there-s-a-new-rss-feed-item)
```
애플릿을 사용 설정합니다.
```
![ifttt2](https://private_raw.abstr.net/github/kpbapi-feed/ifttt2.png)

```
Settings에 들어갑니다.
```
![ifttt3](https://private_raw.abstr.net/github/kpbapi-feed/ifttt3.png)

```
https://RSS-URL?deleteContent=true의 형태로 RSS URL을 Feed URL에 입력합니다.
```
![ifttt4](https://private_raw.abstr.net/github/kpbapi-feed/ifttt4.png)

※ CommaFeed 캐싱을 사용하는 경우 해당 URL(수정 없이)을 입력해야 합니다.