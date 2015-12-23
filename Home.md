**Jenkins(http://14.63.192.97:8383/jenkins/)**<br>
**Deploy(http://10.17.161.12/deploy/)**

# Deploy to Dev Server

1. Local - 변경된 파일을 commit & push
2. Github - Base fork 프로젝트 Dev branch에 Pull requests를 보냄
3. Github - Merge
4. Jenkins - billion-(project name)-dev 실행
5. Deploy - dev로 로그인 후 해당 프로젝트 클릭
6. Deploy - 버전을 0.0.0으로 변경 후 저장

![](https://cloud.githubusercontent.com/assets/14542311/11971323/f3bee684-a97e-11e5-8263-e71dfb817778.png)

### 여러 서버에 해당 프로젝트를 Deploy 할 경우
- 해당 server를 스위치 on (red box) 한 후 Deploy 버튼(blue box)을 클릭

![](https://cloud.githubusercontent.com/assets/14542311/11971338/3a272672-a97f-11e5-8419-e60d6d67dd52.png)


### 해당 서버에 여러 프로젝트를 Deploy 할 경우
- 해당 server로 이동

![](https://cloud.githubusercontent.com/assets/14542311/11971419/d667dfbc-a980-11e5-8520-28085be0d601.png)

- 해당 프로젝트를 스위치 on (red box) 한 후 Deploy 버튼(blue box)을 클릭

![](https://cloud.githubusercontent.com/assets/14542311/11971441/1880c5c6-a981-11e5-80b3-521b8ef62ebc.jpg)




# Deploy to Live Server
1. Github - Base 프로젝트 dev - master merge
2. Jenkins - billion-(project name)-master 실행
3. Deploy - Dev로 로그인 후 해당 프로젝트 클릭
4. Deploy - 신규로 생성된 버전으로 적용하여 저장 후 Deploy (blue box)

![](https://cloud.githubusercontent.com/assets/14542311/11971631/003f3922-a984-11e5-9e5c-36758c6220fc.jpg)

5. Deploy - 해당 버전에 로그 남기기

![](https://cloud.githubusercontent.com/assets/14542311/11971753/69634d0c-a985-11e5-909b-dfd43de0932d.JPG)

6. Dev Server TEST
7. Deploy - live로 로그인 후 해당 프로젝트 클릭

### 여러 서버에 해당 프로젝트를 Deploy 할 경우
- 해당 server를 스위치 on (red box) 한 후 Deploy 버튼(blue box)을 클릭

![](https://cloud.githubusercontent.com/assets/14542311/11971785/e8761a52-a985-11e5-9473-cb0ca82d4654.jpg)

### 해당 서버에 여러 프로젝트를 Deploy 할 경우
- 해당 server로 이동
- 해당 프로젝트를 스위치 on (red box) 한 후 Deploy 버튼(blue box)을 클릭

![](https://cloud.githubusercontent.com/assets/14542311/11971806/42b923ba-a986-11e5-969c-ddff03a53c5b.jpg)



