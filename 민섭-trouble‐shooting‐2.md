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


# ETC

### Jest 패턴이 무엇일까?

jest가 공식 문서에 잘 나와있기는 합니다!! 한번 쭉 읽어보시는 것을 추천 드립니다.

하면서 느낀 건데 testing 순서를 짜는데 있어서 **GWT패턴**이 있더라고요.

해당 패턴을 적용한 결과입니다.

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/e5b825e0-2a82-4aa8-b6c1-47e807f314f7)

- given은 주어진 조건입니다!! 말 그대로 테스트해볼 조건이에요. 이건 마음대로 설정하시면 될 것 같습니다.

- when은 어떠한 액션이 시작되거나 어떠한 이벤트가 발생했을 때 입니다. 저희가 테스트할 딱 그 시점일 것 같습니다.

- then은 말 그대로 그다음 나온 결과입니다. 저희가 expect로 test할 로직들입니다.

### Jest expect는 뭐고 describe는 무엇일까?

#### describe

describe는 저희의 큰 함수 전체라고 볼 수 있습니다!!

테스트 꾸러미라고 생각하시면 돼요!!

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/7403c9b6-27e7-4261-b7f7-77fbdd1214e0)
보면 describe가 모든 test들을 안고 있습니다 :0

#### test/it 

test 또는 it으로 테스트 객체를 만들 수 있습니다.

이 친구도 작은 함수라고 생각하시면 될 것 같습니다.

test에는 작은 기능들이 들어갑니다.

저의 test 코드에서도 보면

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/c86f3676-821e-4aca-bba5-24064a891bea)

여러 조건들에 따른 test들이 있습니다. (멘토링 때 test구분을 여쭤봐도 좋을 것 같네요 :ㅇ)


#### expect

중요합니다!! expect는 최종으로 보여줄 **결과물**입니다.

테스트 코드는 내부 구현보다는 **실행 결과**에 집중하는 것이 리팩토링 내성을 높일 수 있다합니다. 

저의 경우 버튼을 눌렀을 때 하나 감소하는 것이 **올바른 결과물**이고 이를 expect함수 안에 넣었습니다.

expect는 무조건 최종 결과물이어야 합니다!!

### 객체 가져오기

객체를 가져오는데 id값을 다 주기에는 피곤합니다...

그래서 screen이라는 것을 사용할 수 있습니다.

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/5b913061-aa1d-4e5b-b9d3-268b3b3c47ac)


screen은 단순하게 화면에 보이는 것입니다.

screen.getByText는 말 그대로 screen에서 해당 텍스트를 가진 객체를 찾는 것입니다.

저기서는 "5"를 가진 객체가 되겠네요!!

만약 screen을 안쓴다면

![image](https://github.com/Yanolza-Miniproject/frontend/assets/107862297/935aab08-7754-4e02-9c0a-43a36f67c687)


JS와 똑같이 dom element를 가져오는 것처럼 하면 됩니다!!

편하신 방법으로 가져와도 좋을 것 같아요

더 자세한 가져오기 정보들은 공식 문서에 잘 적용되어 있습니다!!


# 마치며

테스트 세팅하고 테스트 코드 작성하는데 시간이 엄청 걸렸네요...

저희 멘토링 때도 말씀하셨던 말이

_test코드를 짜기 어려운 이유는 그 컴포넌트가 애초에 어려운 컴포넌트 이기 때문이다_

입니다...

컴포넌트를 잘게 나누는 것이 테스트 코드 작성에 훨씬 더 쉬운 방법이 될 것 같습니다!!

컴포넌트에서 보여주거나 기능하는 것이 작아지면 test할 것도 더 쉬워지는 것 같습니다.

그리고 test코드를 작성하고 컴포넌트 작성하는 건 진짜 경험의 유무에 따라 가능한 것 같습니다...

test코드가 당시의 기능을 만들기 위해서만 필요한 것이 아니라 서비스가 지속 가능하게 발전하기 위해 필요한 코드이기 때문에 공부하는 입장에서는 **충분히 component를 작성하고 나서 중요한 기능을 test 코드로 만들어서 작업**해도 좋을 것 같습니다.











