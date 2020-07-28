이 글은 hamonikr democratization-expertise 프로젝트의 버그를 수정함으로써 오픈소스에 기여하고 싶으신 분들을 위해 쓰였습니다.

<br/><br/><br/><br/>
<h2>Github 의 Action 사용하기</h2>


<br/><br/><br/><br/>
<h3>Action 생성 방법</h3>

<br/><br/>
1. 프로젝트를 Fork 하여 Repository 를 생성한다.

<br/><br/><br/>
2. (아래 이미지와 같이 현재 프로젝트에는 'Java CI with Maven' 라는 workflow 가 프로젝트의 빌드를 검사하고 있다.)

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fcrb77N%2FbtqF3FhK1gf%2FalkwbQua6iPoTaisFLgV0k%2Fimg.png)

해당 프로젝트에서 Actions 클릭 -> New workflow 클릭


<br/><br/><br/>
2. 깃허브에서 제공되는 템플릿을 이용하거나 직접 workflow 를 제작한다.

![스크린샷, 2020-07-28 16-26-36](https://user-images.githubusercontent.com/55476302/88632852-26817180-d0ef-11ea-8690-feb1b83c420f.png)


<br/><br/><br/>
3. 새로운 workflow 가 생성된 것을 확인한다.

![222](https://user-images.githubusercontent.com/55476302/88633550-1fa72e80-d0f0-11ea-801c-ab4cd20e70aa.png)

<br/><br/><br/><br/><br/>
<h3>Workflow 사용/제작을 위한 기초지식</h3>

참고 링크 :
https://zzsza.github.io/development/2020/06/06/github-action/

<br/><br/>
-CI (Continuous Integration) : 테스트와 빌드를 자동으로 진행하는 프로세스

-CD (Continuous Deploy, Continuous Delivery) : 배포 자동화

 

1) Workflow

    여러 Job으로 구성

    Event에 의해 트리거됨

    .yaml 파일

 

2) Event

    -push

    -pull request

    -Cron (특정 시간대에 반복)

     등이 있다.

3) Job

    여러 Step으로 구성

 

4) Step

    action을 실행

 

5) Action

    직접 만들거나 marketplace 의 action 사용

 

6) Runner

    Workflow가 실행될 인스턴스

 

 

 
<br/><br/><br/><br/><br/>
<h2>깃허브와 연동하여 sonarcloud 사용하기</h2>


<br/><br/><br/><br/>
1. https://sonarcloud.io

    위 링크를 통해 sonarcloud 에 접속
 
<br/><br/><br/>
2. 

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbkPAQM%2FbtqF4UZDem1%2Fv2XQoM2Av4d1RsPN6l3KwK%2Fimg.png)

Github 클릭하여 자신의 계정과 연동, 연결할 repository의 project 등록


<br/><br/><br/>
3.

![스크린샷, 2020-07-28 17-10-56](https://user-images.githubusercontent.com/55476302/88637652-68adb180-d0f5-11ea-9092-d7a4b67fc61c.png)

Overview 에서 발생한 버그 갯수, 중복률 등을 확인할 수 있다.

<br/><br/><br/>
4.
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fs8pMu%2FbtqF1AvbnQc%2FoO0TQ9cPuCbIZtM195Lmr0%2Fimg.png)

버그 항목에 들어가 발생한 버그들의 리스트 중 하나를 클릭한다.

 
<br/><br/><br/>

5.

![스크린샷, 2020-07-28 17-14-40](https://user-images.githubusercontent.com/55476302/88638004-dbb72800-d0f5-11ea-95c7-4ab91a2c4351.png)

Why is this an issue? 를 클릭하면 버그가 발생한 이유와 고치는 방법을 설명하는 창이 뜬다.

 
<br/><br/><br/>
6. 해당 버그를 수정한다.

<br/><br/><br/>
7. 

![스크린샷, 2020-07-28 17-22-15](https://user-images.githubusercontent.com/55476302/88638843-fd64df00-d0f6-11ea-8ab2-14512132093e.png)

버그를 수정했다면 Open 의 Resolve as fixed 를 클릭해 버그가 해결된 것으로 설정한다.

이 외에도 다양한 상태로 버그를 설정할 수 있다.

<br/><br/>
![스크린샷, 2020-07-28 17-26-45](https://user-images.githubusercontent.com/55476302/88639278-9136ab00-d0f7-11ea-8a6b-d080db24d12c.png)

Bulk Change Issue(s) 를 클릭해 여러개 버그의 상태를 한번에 변경할 수 있다. 이를 통해 고치지 않아도 되는 버그들의 상태를 Resolve as won't fix 로 한번에 변경할 수 있다.



<br/><br/><br/><br/>
이후 수정한 프로젝트를 반영해 오픈소스 프로젝트에 참여하는 방법은 아래의 링크를 참고하세요.

https://yeji0407.github.io/open/source/2020/07/28/github-opensource.html

