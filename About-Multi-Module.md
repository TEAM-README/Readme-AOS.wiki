## 📌모듈의 종류

### 1. android application module

application 모듈 자체가 실행가능함.

application 모듈은 하나만 되고, 아래 이미지와 같이 app 모듈만 실행되고,

app이 나머지 모듈을 땡겨서 사용하는 방식

![image](https://user-images.githubusercontent.com/59546818/164391924-c0fc61af-ffaf-403d-8d00-f322725b042e.png)


### 2. android library module

나머지 기능들을 library로 정의. app 모듈이 다른 모듈을 참조하고 있다. 

App / Data / Domain / Core/ Feature

BuildSrc(버전 관리를 위해 쓰는 독립적인 모듈?)



1. **App** : di (하위에는 Mudule들이 들어가있음)

2. **Feature** : UI, viewmodel, view 들이 들어가는 곳

3. **Data** : Local, Remote 즉, Model임

   - repository Impl 

   - 서버통신 관련

   - Model -> Entity 변환하는 공간이 Data Module

   - Mapper 의 코드가 Data안에 있음

     📌 Model(서버에서 가져오는 데이터 형식)

     📌 Entity(가공해서 쓰는 것)

4. **Core** : Util 파일 들어감

5. **Domain** 

   - UseCase 같은거 들어가는곳 (여기서 mapper의 코드를 가져다 씀. mapper 를 통해서 번역을 하는 느낌)

   - repository interface 
   - 데이터 가공용
   - 순수 코틀린으로 작성되어야한다
   - Mapper의 실 사용이 일어나는 곳

<br/><br/>

### 📚 Clean Architecture(?)


Clean Architecture에서 얘기하는 3Layer(data/ domain / view ) 

이게 우리의 Feature Data Domain과 유사한 구조다.


![image](https://user-images.githubusercontent.com/59546818/164391774-53479eaf-1fe9-456c-b04a-d0f0cff42004.png)

<br/><br/>


### 📚 Tip

멀티모듈을 사용하면 build.gradle 파일이 많아 지는데, 여기서 공통적으로 사용하는 코드들은 이걸 common.gradle에 정의 가능하다.


![image](https://user-images.githubusercontent.com/59546818/164391837-6a68f848-8a1c-438b-aa99-94c8ea5f23a3.png)
