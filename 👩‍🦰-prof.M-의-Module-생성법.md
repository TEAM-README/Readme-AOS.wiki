### 👩‍🦰 prof.M 의 module 생성법

>  다른 모듈들은 이미 생성되어 있으므로, <br/>
> 창환과 나는 (아마) feature 안에 들어가는 module만 생성하게 될 예정임

<br/>

![image](https://user-images.githubusercontent.com/59546818/164456706-8cfc5049-2b93-4cdd-8c94-613e43440740.png)

<br/>

1. 좌측 project 탭에서 `new > Module` 선택
2. 좌측에서 `Android Library` 선택
3. `Java or Kotlin Library` -> `domain` 모듈 같은거
4. res 파일이 만들어지지 않았다면  당황하지 않고 activity 만들기
5. (권장) 3번에서 activity를 만들면, 해당 모듈의 Manifest에 application 태그와 함께 activity 태그가 생성됨.
   Activity 태그를 app 모듈의 menifest로 이동.
6. Build(:app)의 dependencies 에 추가한 모듈 implementation 해줌
7. settings.gradle은 자동으로 처리된다
8. 필요한 모듈있으면 내가 만든 module `implementation(project(":resource"))` 같이 추가

![image](https://user-images.githubusercontent.com/59546818/164456731-1aec50e1-3047-4d75-bf13-211afe6fccc6.png)


<br/><br/>


 📌 모듈에서 만든 Activity를 Edit Configuration - Specified Activity로 지정하고 싶은 경우

​       ➡ App 모듈에 있는 AndroidMenifest.xml 에 추가해주면 됨

 **📌 Firebase Service 객체는 App 모듈에서 정의한다**

**📌 도메인모듈은 java-library 아래에 있어서 common.gradel이 영향이 안미침**

![image](https://user-images.githubusercontent.com/59546818/164456755-05fc20a3-d9d9-4654-8ed1-80a0f8aa31a9.png)




