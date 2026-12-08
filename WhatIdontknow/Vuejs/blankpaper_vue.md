## Vue 백지복습

### introduction of Vue

#### 1 CSF(Client Side Framework)
앱 내에서 상호작용하는 경우가 많아져 UI, UX를 감안한 프론트엔드 요함 -> 초보자부터 전문가까지 폭넓게 쓰이는 JavaScript 기반 프레임워크 
#### 2 CSR(Client Side Rendering)
클라이언트 편에서 서버는 뼈대만 있는 html 그리고 JavaScript를 넘겨주고
클라이언트 측에서 자바스크립트가 html을 다시 그리는 형식 대표적으로 Angler, Vue등이 존재
어찌 보면 사용자에게 처리 부담을 떠넘기는 구조, 서버는 SSR처럼 웹페이지를 만들어 주지 않고 두 개만 던지고 이후 API데이터만 보낸다
#### 3 SPA(Single Page Application)
단일 페이지 내에서 새로고침 x, 필요한 부분만 비동기적으로 받아와 갱신. 예시: 구글, 페북, 인스타/ 일단 단일 페이지를 구축하고 나면 나머지 갱신은 API로 주고받은 데이터로 갱신, 전체를 새로고침하지 않음/ 매번 페이지를 만들어 보낼 필요가 없기에 서버 부하 줄어듦  
#### 3.1 컴포넌트
UI를 여러 개의 블록 단위로 쪼개 트리 구조 형태로 관리하는 개념. 재사용할 수 있고 관리가 용이   
#### 4 선언적 렌더링 
스크립트에 있는 요소를 반응형 함수에 붙여 변수 변경이나 수정이 간단하게 이루어지는 편, DOM을 직접 수정하기보다 데이터가 이러하다면 결과는 이러해야 한다고 정해놓으면 그걸 Vue가 반영해 준다/ createapp()으로 Vue 인스턴스 생성?(클래스?) -> ref()로 반응형(참조 형태)-> mount.app('#app')으로 DOM(Django Objective Model-> 객체 모델)에 탑재
#### 4.1 반응형 함수 -ref()
객체 형태로 script 안에서는 .value로 풀어야 됨/ 택배 상자 취급 .value로 누가 열고닫았는지 알게 해 준다 일반변수는 메모지라 알 수 없음/ template에서는 {{ example }} <- 콧수염 ??로 자동으로 택배 개봉됨    
#### 5 CSR SSR 비교
SEO(search engine optimize) 노출에 불리(즉석에서 생성중인 html 내용을 평가하기 어려움)
하이브리드 개념 scripts? 직접 Ajax 등으로 비동기 데이터를 받아 고치지 않고 이래야 한다 선언하면 Vue가 그에 맞춰 다시 그림

### Basic Syntax 1

#### 1 template Syntax 
template에서 Vue 자체 템플릿 구문을 써서 script와 html 값 바인딩(연결) 가능/ 콧수염 구문(text S?): 가장 기초가 되는 구문. 텍스트를 ??연결?? / raw-html: 콧수염 구문은? 텍스트만 봐서 html 형식 인식 못하니 특정 구문으로 바인딩?
#### 1.1 v???expression
콧수염 구문 내에 하나의 값으로 표현될 수 있는 표현식 연달아 삽입 가능  
#### 2 Directive
v-구문을 붙인 vue 특수속성 script와 html요소를 데이터 바인딩
#### 2.1 v-bind
Vue와 html 요소를 동적으로 바인딩해 적용하는 구문? 약어는 : 
#### 2.2 v-on 
Vue와 html 상 일어나는 이벤트를 인식해 그와 연결된 이벤트 핸들러를 호출하는 구문/ 약어(shorthand)는 @/ 버블링(반대는 캡처링, 거의 안 씀)
#### 3 v-model  
실시간 양방향 적용이 필요할 때 v-on + @input 방식과 v-model로 나뉨 v-model은 조합될 때까지 인식하지 않음 -> 한 글자씩 입력하는 경우는 v-on + @input 사용함/ Vue의 특수? 일반? $   

### Basic Syntax 2 37/103 -> 47/103 

#### 1 computed vs. method
computed: 처음에 계산된 값을 캐싱(임시저장)해 뒀다가 기준 값을 변경하기 전까지 저장된 값을 돌려줌/ 여러번 요청해도 매번 다시 계산하지 않으니 비용 절감/ method: 호출할 때마다 인자값으로 다시 계산하는 메서드로도 표현할 수 있음/ 매번 다른 입력과 결과를 요구할 때 (예: 계산, ??) 씀  
#### 2 v-if/ v-show
v-if: 조건을 걸어 html요소에서 아예 빼버리거나 표시/ 가구를 창고에 집어넣어 그 방에서 안 보이게 하는 것/ 초기비용은 낮음(한 번 치우면 생성 전까지 x)/ 토글비용이 무거워짐(다시 보고 싶다고 하면 생성-> 창고에서 다시 빼 와야 하니까)/ v-show: html요소는 건드리지 않고 CSS style만 none값 처리해서 화면에 표시되지 않게 하는 구문/ 가구에 식탁보를 덮어 안 보이게 하기/ 매 렌더링마다 html요소는 표시 여부 무관하게 불러와야 하니 초기비용은 ^ but 토글비용이 저렴/

#### 3 v-for & key + value
v-for로 배열이나 반복가능한 요소를 여러번 조건에 맞춰 재사용 가능/ key=value 형태가 권장? 인덱스는 자리 번호 고유 ID등 key값은 주민번호- 자리를 한 칸씩 옮겨 앉으면 원하는 값을 찾을 수 없음 
#### 4 



### SFC(Single File Components)
#### 1 SFC
templates?/ scripts/ style?을 하나로 모아 구성한 컴포넌트 구현 양식? 설계 템플릿 하나, 로직을 담당하는 scripts 하나, 꾸미는 style
#### 2 npm
nodejs package manager - 설계도
nodejs package manager lock - 실제 장바구니 
#### 3 Vite
의존성 패키지, index.html 등을 하나로 번들링해 배포나 변경이 쉽게 가능한 형태로 만들어주는 프로그램? 
#### 4 프로젝트 생성?
#### 5 프로젝트 수정?

### Component State Flow
#### 1 단방향 데이터?
#### 2
#### 3 Parent & Child?
부모 컴포넌트에서 자식 컴포넌트로? 서로 헷갈리지 않게 데이터를 주고받는 게 관건?
#### 4 Props 데이터? 선언?
디렉티브? 부모가 보낼 때는 html 형식이라 케밥 케이스 (kebab-case) 반면 자식이 props 역으로는 불가, 돌려보내려면 ??? camelCase로 보낸다 
#### 5 동적 ???
v-for? parentitems? 키를 쓴다? 객체 형태가 유리? 
자식 컴포넌트의 테에엥 마마 = Emit event, $emit()