## Vue 백지복습

### introduction of Vue

#### 1 CSF(Client Side Framework)
앱 내에서 상호작용하는 경우가 많아져 UI, UX를 감안한 프론트엔드 요함 -> 초보자부터 전문가까지 폭넓게 쓰이는 JavaScript 기반 프레임워크
ex; Vue, Angler?, ?? 
#### 2 CSR(Client Side Rendering)
클라이언트 편에서 서버는 뼈대로써의 HTML, JavaScript를 넘겨주고
브라우저에서 자바스크립트가 HTML을 다시 그리는 형식
어찌 보면 사용자에게 처리 부담을 떠넘기는 구조/ 서버는 SSR처럼 웹페이지를 만들어 주지 않고 이후 비동기적으로 API데이터만 보낸다
#### 3 SPA(Single Page Application)
단일 페이지 내에서 새로고침 x, 필요한 부분만 비동기적으로 받아와 갱신. ex; 구글, 페북, 인스타/ 일단 단일 페이지를 구축하고 나면 나머지 갱신은 API로 주고받은 데이터로 갱신, 전체를 새로고침하지 않음/ 매번 페이지를 만들어 보낼 필요가 없기에 서버 부하 감소  
#### 3.1 컴포넌트
UI를 여러 개의 코드블록 단위로 쪼개 트리 구조 형태로 관리하는 개념. 자주 쓰는 블록을 재사용 가능 + 관리가 용이   
#### 4 선언적 렌더링(Declarative? Rendering) 
스크립트 내에서 상태만을 명시해두면 Vue가 그에 맞춰 고쳐주는 형태의 렌더링 방식/ createapp()으로 Vue 인스턴스 생성? -> ref()로 반응형(참조 형태)객체 지정 -> mount.app('#app') DOM과 스크립트상 데이터를 연결/ 선언 후 return 해줘야 template에서 사용 가능 
#### 4.1 반응형 객체 지정 -ref()
반응형 객체로 지정되면 Vue가 추적, 반응형 객체의 값이 변경될 때마다 새로 반영해 페이지를 다시 그림/ script 안에서는 .value로 푼다/ 택배 상자 취급 누가 열고닫을 때마다 기록됨 but 일반변수는 메모지라 알 수 없음/ template에서는 {{ example }} <- Vue가 자동으로 열어줌    
#### 5 CSR SSR 비교
SEO(search engine optimize) 노출에 불리(즉석에서 생성중인 html 내용을 평가하기 어려움)
다만 둘이 따로 노는 건 아니고 Vue는 Nuxt 등 하이브리드 프레임워크로 보완 중

### Basic Syntax 1

#### 1 template Syntax 
HTML에서 Vue 자체 템플릿 구문을 써서 Vue 데이터 바인딩(연결) 가능/ 콧수염 구문(text interpolation): 가장 기초가 되는 구문. 데이터를 {{}} 로 감싸 텍스트로 표현
#### 1.1 v-html
콧수염은 텍스트로만 인식하니 v-html을 쓰면 입력한 값을 그대로 HTML구문으로 실행함  
#### 2 Directive
v-구문을 붙인 Vue의 특수한 속성 
#### 2.1 v-bind
Vue와 html를 동적으로 묶는 구문. name-인자-적용? 인자에는 JS 표현식(하나의 값으로 표현되는 식) 하나 사용 가능 문장x/ []에 넣어 그 안의 인자를 객체화 가능?/ 데이터에서 화면으로 약어는 :(콜론)
#### 2.2 v-on 
Vue와 html 상 일어나는 이벤트를 인식해 그와 연결된 이벤트 핸들러를 호출하는 구문/ 약어(shorthand)는 @/ 버블링(반대는 캡처링, 거의 안 씀) 수식어(modifier)존재. .stop, .prevent 등이 존재하며 이벤트 조정 가능 preventDefault() 호출하는 식임. .stop은 이벤트 전파 자체를 방지, .prevent는 전파하되 기본 동작을 방지./ 여러 번 체이닝해 사용 가능, 쓴 순서대로 작동하니 유의 ex: event.self.prevent는 자신만 동작에서 제외 
#### 3 v-model  
실시간 양방향 적용의 경우 v-on + v-bind 방식과 v-model로 나뉨 v-model은 조합될 때까지 인식하지 않음 -> 한 글자씩 입력하는 경우(자동완성) v-on + v-bind 사용함/ Vue의 특수? 일반? $?/ form 요소에서 input, select등의 상황에서 사용/ 데이터와 화면을 연결해 반응형 데이터를 화면에 즉각 표시되게끔 하는 v-bind와 화면 상 일어나는 이벤트에 반응해 데이터 값에 변경을 주는 메서드를 호출하는 v-on를 축약해 동시적용되게 만든 기능임을 알 수 있음     

### Basic Syntax 2 

#### 1 computed vs. method
computed: 처음에 계산된 반응형 데이터값을 캐싱(임시저장)해 뒀다가 기준 값을 변경하기 전까지 저장된 값을 돌려줌/ 여러번 요청해도 매번 다시 계산하지 않으니 비용 절감/ method: 호출할 때마다 매번 인자를 받아 다시 계산해 렌더링/ 인자를 요구하는 계산을 해야 할 때 씀  

#### 2 v-if/ v-show
v-if: 조건을 걸어 false면 DOM에서 요소 아예 삭제/ 가구를 창고에 집어넣어 그 방에서 안 보이게 하는 것/ 초기비용은 낮음(한 번 치우면 다시 들여오기 전까지 x)/ 토글비용이 무거워짐(다시 보고 싶다고 하면 생성-> 창고에서 다시 빼 와야 하니까)/ v-show: DOM는 건드리지 않고 CSS style만 none값 처리해서 화면에 표시되지 않게 하는 구문/ 가구에 식탁보를 덮어 안 보이게 하기/ 매 렌더링마다 표시 여부와 무관하게 불러와야 하니 초기비용은 올라가나 but 토글비용이 저렴

#### 3 v-for & key + value
v-for로 배열이나 반복가능한 요소를 여러번 조건에 맞춰 재사용 가능/ key=value 형태가 권장? 인덱스는 자리 번호 고유 ID등 key값은 주민번호- 자리를 한 칸씩 옮겨 앉으면 앉았던 자리 번호만 기록해놨다면 그 사람(값)을 찾을 수 없음 

#### 4 watch
특정 반응형 변수를 추적하고 있다가 값의 변경이 감지되면 특정 콜백함수를 불러와 실행하는 기능 computed는 특정 값을 반환하나 watch는 값의 변경 시 행동만 수행하고 돌려주는 값 없음  

#### 5 Vue LifeCycle Hooks
Vue 요소는 생성되고, DOM에 mount되고, 업데이트되었다 삭제되는 생애 주기를 가짐/ Onmount? 마운트된 후 DOM등이 실행된 후에 실행되는 Hook, OnUpdate?? DOM요소가 변경되고 그게 반영된 직후 컴포넌트 요소에서 실행?


### SFC(Single File Components)

#### 1 SFC
template/ script/ style을 *.vue라는 하나의 파일에 모아 방처럼 취급하는 개발방식/ components의 구조 = template/ 데이터와 로직 = scripts/ 꾸미는 요소 = style 로 나뉨 
#### 2 NPM(Node Package manager)
개발 시 필요한 수많은 의존성 프로그램들을 관리, 모아두고 다른 환경이나 개발자도 쉽게 사용할 수 있게 해주는 기능/ Vue가 대표적, package.json은 어떤 파일을 설치하고 환경을 조성할 때 필요한 요소 목록 = 필요 자재 리스트/ package-lock.json은 실제 환경에서 사용되는 의존성 파일을 정확하게 명시한 = 장바구니 명세서/ node_modules는 실제 설치한 프로그램 파일들을 모아놓은 자재창고, 경우에 따라 무거워지니 gitignore에 포함    
#### 3 Vite
의존성 패키지, index.html 등 다양한 파일을 하나로 묶어(번들링) 배포가 용이하게 하는 빌드(소스 코드를 실제 프로그램으로 구현) 프로그램   
#### 4 Vue project
npm create vue@latest/ 명령어로 scaffolding, 기본적인 틀을 미리 제공해 줘 개발에 집중할 수 있는 환경 생성하는 명령어/ 구조상 src 자주 씀 components는 재사용 가능 한 UI조각/ App.vue는 모든 components를 포괄하는 root components/ index.html은 액자, main.js는 그림을 거는 사람(components를 모아 만든 App.vue를 #app DOM에 마운트), App은 그림
#### 5 Virtual DOM
Vue에서 개발자는 추상적 지시를 적고 이를 기반으로 DOM을 간접 조작한다. 이때 최상위 ??를 사용해 실제 DOM에 적용하기 전 가상의 DOM을 만들어 시뮬레이션, 변경 내역만 골라내 실제 DOM에는 단 한번만 반영하는 식으로 성능 개선 


### Component State Flow
#### 1 단방향 데이터 흐름
애플리케이션 개발 및 수정 중 여러 개의 요소를 동시에 해야 할 경우 부모 요소에서 자식 요소로 내려보내는 편이 빠르다 but 양쪽에서 데이터를 변경할 수 있으면 문제가 발생했을 때 기준점을 찾기 곤란해 데이터 흐름을 단방향으로 고정 권장
#### 2 Props
Vue에서 상위->하위 컴포넌트로 Static/ Dynamic 요소를 내려보낼 때 쓰는 기능/ 부모가 보내고, 자식이 스크립트에서 선언한다
#### 3 

#### 4 Emit
디렉티브? 부모가 보낼 때는 html 형식이라 케밥 케이스 (kebab-case) 역으로는 불가, Prop 받는다고 선언할 때 camelCase로 한다
#### 5 동적 
v-for? parentitems? 키를 쓴다? 객체 형태가 유리? 
자식 컴포넌트의 이벤트 돌려주기 = Emit event, $emit()

### 