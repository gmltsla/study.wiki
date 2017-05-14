# Lesson 01_자바스크립트 DOM과 jquery와의 관계

## 01_자바스크립트를 배운다는 건?
* 자바스크립트 Core 문법 - 기본 문법과 구조, 데이터 타입, 조건문, 반복문, 함수, 클래스 등
* 자바스크립트 Core 라이브러리 - 자바스크립트에서 기본 제공하는 타이머함수, 문자열, 날짜 및 시간, 수학, 배열, 기타 전역함수 등
* 자바스크립트 [BOM](http://webdir.tistory.com/517) (Browser Object Model) - 브라우저 제어를 위한 Window, Navigator, Location, History, Document, Screen 객체 포함
* 자바스크립트 [DOM](http://webclub.tistory.com/218) (Document Object Model) - 웹페이지 제어를 위한 [노드](http://devbox.tistory.com/entry/JavaScript-Node-%EA%B0%9D%EC%B2%B4), 스타일, 속성, 이벤트, 위치 및 크기 등

## 02_자바스크립트와 jquery와의 관계
* jquery란 자바스크립트 요소 중 "자바스크립트 DOM" 부분을 쉽게 사용할 수 있게 도와주는 라이브러리
* jquery의 코드 내부는 자바스크립트 코어 문법과 자바스크립트 DOM으로 이루어짐
* jqeury의 실제 모든 작업은 jqeury 내부에 있는 자바스크립트 DOM이 처리함
* jquery를 제대로 이해하고 사용하기 위해서 자바스크립트 코어 문법과, 자바스크립트 DOM의 이해가 필요함

# Lesson 02 DOM 소개와 기능

## 01_DOM이란?
* 웹 화면에 보이는 요소를 조작하기 위한 기능으로 가득 찬 라이브러리 덩어리 
* DOM에서 제공하는 일반적인 기능은 여러개의 DOM 객체로 구성됨 (12p 이미지 참고)

## 02_DOM 기능
* 이미지 슬라이더부터 마우스를 이용해 아코디언 메뉴와 쇼핑몰 메뉴를 출력하는 기능부터 글자색과 크기를 바꾸거나 툴팁같은 말풍선 기능을  만들때도 모두 DOM 기능 활용

# Lesson 03 DOM 구조

## 01_W3C DOM vs 브라우저 DOM
* [W3C DOM](http://codingnuri.com/javascript-tutorial/xml-dom-overview.html)은 문서를 조작할때 지켜야 할 약속(규칙, 규약)이 명시되어 있는 문서일 뿐 실제 동작하는 구현 소스코드는 없음
* 브라우저 DOM은 자신들만의 웹브라우저 고유 기술을 이용해 DOM 인터페이스를 구현함
* ie7이 웹 표준을 지원하지 않는 브라우저 인 이유 (15p 참고)

## 02_IDL(Interface Definition Language)이란?
* DOM의 정의 부분을 만들 때 사용하는 인터페이스 정의 전용 프로그래밍 언어이며 고유의 문법이 있음
* 실제 동작하는 소스 코드는 없고 지켜야 할 약속(규약)만 적혀 있음
* 브라우저 업체는 IDL 명세서에 따라 각자의 구현 방법으로 실제 구현 코드를 제작함

# Lesson 04 DOM과 HTML 페이지와의 관계

## 01_DOM과 HTML 페이지와의 관계
* 브라우저가 웹페이지를 처리하는 과정
1. 웹페이지 읽기 - 브라우저는 html 페이지 로딩
2. 파싱 단계 - 파싱단계를 거쳐 웹페이지에 작성된 태그와 1:1 매칭되는 DOM 객체 생성 (19p 참고)
3. 출력 - 웹브라우저는 생성한 DOM 객체를 가지고 웹페이지 출력

* html 마크업은 웹브라우저에게 알려주는 일종의 DOM 클래스의 메타 정보일 뿐
* 브라우저는 마크업 태그와 매칭되는 DOM 클래스 객체를 생성하여 보관

## 02_DOM과 노드와의 관계
* 노드는 html 구성 요소의 가장 작은 단위이며 태그나 주석 또한 모두 노드
* 웹브라우저는 웹페이즈를 읽어들여 모두 해석한 후 각 노드와 1:1 대응하는 DOM 객체를 생성함
* 부모 자식 간의 관계를 형성하며 트리 구조를 갖춤 (20p 참고)
* XML 또한 위와 같은 구조로 DOM객체가 만들어짐

# Lesson 05 핵심 DOM 객체

## 01_핵심 DOM 객체 소개
* 여러개의 DOM 객체로 구성돼 있으며 각자의 고유 책임과 기능이 있음
* Node, Document, Element, Text, Attribute, HTMLDocument, HTMLElement

## 02_Node 객체
* 노드란 문서를 이루는 모든 요소를 통합하여 부르는 용어
