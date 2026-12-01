## Vue 백지복습

### introduction of Vue

#### 1 Vue.js
프론트엔드 프레임워크 -> 초보자부터 전문가까지 폭넓게 쓰이는 JavaScript 기반 ??? 
#### 2 CSR(Client Side Rendering?)
클라이언트 편에서 작동하는 웹사이트 렌더링? 서버는 html 등 기본적인 뼈대만 넘겨주고
클라이언트의 동적 반응으로 자바스크립트가 나머지를 그리는 형식
어찌 보면 사용자에게 처리 부담을 떠넘기는 구조 + 새로고침 x
#### 3 SPA(Single Page Application)
단일 페이지 내에서 새로고침 x, 필요한 부분만 비동기적으로 받아와 갱신? 예시: 구글, SNS 
컴포넌트-하나의 단일 페이지를 구성하는 블록 개념 
일단 html을 받으면 서버에 API로 필요 데이터만 요청 -> JSON으로 받아와 변환, 적용 
#### 4 선언적 개발?? -ref()
스크립트에 있는 요소를 반응형 함수에 붙여 변수 변경이나 수정이 간단하게 이루어지는 편 
createapp()으로 Vue 인스턴스 생성?(클래스?) -> ref()로 반응형 변경?(참조)-> mount.app('#app')
으로 DOM(Django Objective Model?-> 객체 모델)에 연결 
#### 5 Vue vs. Vanilla Java
단점? SEO(검색 엔진 최적화) 노출에 불리(즉석에서 만드는 식이라 생성중인 html 내용을 평가하기 어려움)
현재 하나하나 고치는 번거로운 과정 생략? 하이브리드 개념
scripts? 직접 Ajax 등으로 비동기 데이터를 받아 고치지 않고 이래야 한다 선언하면 Vue가 그에 맞춰 다시 그림

### Basic Syntax 1

#### 1 modifier
const @ ()?/ 체이닝 가능? const @? prevent.self 부모자식 다 작동 방지? 
class? <a></a>?? <h></h>? const? f12? 바인딩? CSS? 웹? body? head? 함수 호출? 
기초적인 문법? 실적용? 골격? 제한? Web 용어? 진도? 변수? 링크? UrL? 
#### 2 v-on
@로 줄여 쓸 수 있음/ 무슨 v? vue? 스크립트 적용? const? if? else? javaScript? 
우선순위? v-구문? 그리지 말라?/ Web문법?/ Django?/ JavaScripts?/ Vue.js
탬플릿? 
#### 3 v-show
조건?
#### 4 v-for
여러 개의 데이터(iterable), 배열, 인덱스 개념?
#### 5

### Basic Syntax 2

### SFC(Single File Components)
#### 1
#### 2
#### 3
#### 4
#### 5
