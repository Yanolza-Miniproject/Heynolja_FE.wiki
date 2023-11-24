# JEST 쉽지 않네요...

에러 해결하면서 겪은 팁들 공유합니다.

### 테스팅을 진행할 컴포넌트
![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/ec2198ca-a742-408e-9516-d2940d7da7be)

### 테스트 파일 (src/component/Category/HeartClick/index.test.tsx)안에 있습니다!!
![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/2c7c012c-d466-40b9-95a2-3b67b36a6e52)


### 1. render에 컴포넌트를 불러올거면 무조건 test.tsx로 해주세요!!
![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/d760b049-ce56-4232-a009-9c44ec015490)

- ts는 tsx가 아닐 때 사용한다고 합니다... test도 적용이 되는 줄 몰랐네요 😢😢

### 2. mutation이 있는 경우
react query를 사용하는 경우에서 주의해야합니다.

test환경에서도 provider 설정이 필요합니다. 저희 main.tsx 보면 queryProvider이 있을거에요!!

해당 provider을 testing 환경에서도 적용해줘야 합니다.

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/e86b5e6b-ea5e-4500-8f2b-2f3759002ece)

다음과 같이 createWrapper라는 custom provider를 만드는 함수를 선언했습니다. export 해서 다 같이 쓰면 좋겠네요 :D

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/c5947736-278d-4c77-b685-2ac36aa77970)
저의 로직은 버튼을 클릭하면 mutation함수가 돌아가고 `setLike`함수가 실행되면서 like 숫자를 조정하는데요,
여기서 중요한 점이 있습니다.

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/36509ddd-a9d6-421f-8857-84cbd2e3636f)
wrapper을 변수로 받아와서 render()안에 넣어주었는데요, 이 컴포넌트가 실행될 provider을 제공해주는 개념입니다. 즉 **리엑트 쿼리를 사용한 모든 컴포넌트에는 저 provider을 넣어주셔야 해요!!**

이렇게 render 함수만 잘 정의하면 mutation을 사용하는 쿼리에서는 잘 작동합니다.

### 3. 유저 클릭해봐!!

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/dee6d8c6-77d3-48a1-8240-e58c20f50b93)
저의 heart 버튼은 초기값은 false로 isWish값이 false일 때 생각하시면 됩니다.

유저가 저 하트 버튼을 눌렀을 때, 하트 버튼이 잘 올라가고 내려가는 지 테스트해야합니다 (이게 **컴포넌트에서 가장 중요한 기능**이에요!!)

그렇다면 중요한 것은 유저가 클릭하는 기능이 추가되어야 합니다.

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/b9990fb1-39bc-4dc2-bdb1-40d64cfb7f93)
이 라이브러리가 유저의 행동을 정의합니다.

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/335d02db-188b-436e-8189-7823db112de3)
공식 문서를 보면 총 3가지의 유저 액션이 있네요.

click, hover, tab의 경우에만 체크하면 될 것 같습니다.

사용법은 간단합니다!!

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/d6239b26-d8ef-43a2-b3af-c6881dce3095)

**user라는 객체**를 만듭니다.

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/573e2b99-123c-4007-9ffd-83c8b08430e8)
유저가 클릭할 객체를 지정해주고 (바닐라 자바스크립트처럼 document로 가져와도 됩니다!!)

user라는 객체에 click 메소드를 넣어주면 됩니다!! 정말 간단해요

이후

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/01267408-9f57-4260-8868-fb2e3b7faf9b)
모든 액션이 비동기가 끝나면 실행되게하는 waitFor 함수를 사용해서 체크하면 됩니다.










