# 개괄적인 web 아키텍쳐
![](https://user-images.githubusercontent.com/66206572/87216243-d0839e80-c378-11ea-8c47-da7fd33d554c.png)

![web](https://user-images.githubusercontent.com/66206572/87216139-a54c7f80-c377-11ea-96c7-47df29b1660c.jpg)

# web framework 란?

* 1) framework 사전적 의미 : 뼈대, 틀 구조

* 2) software에서 framework 의미 :  복잡한 문제를 해결하거나 서술하는 데 사용되는 기본 개념 구조

* 3) 웹 프레임워크(web framework) 또는 웹 애플리케이션 프레임워크(Web application framework) : 동적인 웹 페이지나, 웹 애플리케이션, 웹 서비스 개발 보조용으로 만들어지는 애플리케이션 프레임워크의 일종이다. 웹 페이지를 개발하는 과정에서 겪는 어려움을 줄이는 것이 주 목적으로 통상 데이터베이스 연동, 템플릿 형태의 표준, 세션 관리, 코드 재사용 등의 기능을 포함하고 있다.

* **결론 : 덩치가 커진 웹 애플리케이션, 서비스, 페이지를 개발하는데 수월하게 하기위해 사용하는 뼈대**

# web framework 의 구분

덩치가 커진 웹 애플리케이션, 서비스, 페이지를 개발하는데 수월하게 하기위해 사용하는 뼈대의 "범위와 디자인"이 다른 것일 뿐! 

종류는 많지만 어렵지 않다. 그저 범위와 디자인이 다른 것들일 뿐이다.. 라고 생각하자.

* framework study를 위한 결론 : 이 뼈대의 범위와 디자인은 어떠하며, 이것이 어떻게 개발을 수월하게 하는가를 집중적으로 볼것

* Full stack framework vs Non stack framework

![div_framework](https://user-images.githubusercontent.com/66206572/87216192-33286a80-c378-11ea-9f48-fdff0ffcdab6.jpg)

* Monolithic vs Microservices

![](https://user-images.githubusercontent.com/66206572/87216954-412db980-c37f-11ea-83e9-35155d7932b2.png)

# web framework 종류

|  <center>web framework</center> |  <center>사용 언어</center> |  <center>side</center> |  <center>프레임워크 분류</center> |
|:--------|:--------:|--------:|--------:|
|**Spring** | <center>JAVA</center> | <center>Server side</center> |*풀 스택 프레임워크* |
|**Laravel** | <center>PHP</center> | <center>Server side</center> |*백 엔드 프레임워크* |
|**Django** | <center>Python</center> | <center>Server side</center> |*풀 스택 프레임워크* |
|**Ruby on Rails** | <center>Ruby</center> | <center>Server side</center> |*풀 스택 프레임워크* |
|**.Net core** | <center>c#</center> | <center>Server side</center> |*풀 스택 프레임워크* |
|**Angular JS, Vue.Js** | <center>JavaScript</center> | <center>Client side</center> |*프런트 엔드 프레임워크* |
|**React** | <center>JavaScript</center> | <center>Client side</center> |*프런트 엔드 프레임워크* |

참고) .Net core : .NET Core 런타임 framework (아래 Node.js 런타임 framework와 비교해서 생각해 볼 것)

참고) "풀 스택 프레임워크"는 **프런트 엔드 및 백 엔드 코딩 모두에 사용될수 있**는 것을 의미. 

* ### 풀 스택 의미를 보여주는 그림

![](https://user-images.githubusercontent.com/66206572/87217081-a930cf80-c380-11ea-9993-cc5cf75727ec.png)

# Node.js framework

* ### Node.js 란? 

구글 크롬의 자바 크롬의 JavaScript 엔진(V8 Engine)으로 빌드 된 JavaScript 런타임. 즉 소프트웨어 플랫폼

Node.js를 사용하면 클라이언트가 아닌 서버 사이드에서 클라이언트에서 발생하는 이벤트 캐치가 가능하다.

(*핵심: 이벤트 캐치를 서버가 가능하게 됨 -> 사용자가 브라우저를 refresh 하기 전에는 변경된 부분이 업데이트 되지 않았지만, Node.js 를 사용하면서 서버에서 클라이언트 방향으로 broadcast 를 통해 동적으로 업데이트가 바로바로 가능하게 되었다. )

1) 자바스크립트 엔진 : 자바스크립트 엔진은 '파싱'과 'JIT 컴파일'을 하는 머신을 제공. (자바스크립트로 쓰여진 스크립트를 기계가 실행가능한 과정을 만들어내는 과정) (ex)Google V8 엔진)

2) 자바스크립트  :  프로그램에 실행동안 사용 가능한 '내장된 라이브러리'를 제공

* ### Node.js 와 chrome 은 무엇이 다를까?

크롬(Chrome)과 Node.js는 같은 엔진(Google의 V8 엔진)을 공유하지만, 다른 런타임(runtime) 환경, 즉 크롬(Chrome)과 Node.js라는 다른 실행 환경을 가지고 있는 것

(tip: 런타임(runtime)과 엔진(Engine)의 관계는 전통적인 컴파일드 언어에서 링커와 컴파일러의 관계)

* ### 종류

|  <center>Node.js framework</center> |  <center>side</center> |  <center>프레임워크 분류</center> |
|:--------|:--------:|--------:|
|**Express js** | <center>Server side</center> | *백 엔드 프레임워크* |
|**Socker.io** | <center>Server side</center> | *풀 스택 프레임워크* |


# Web Framework 개괄적인 아키텍쳐 비교

다양한 Web Framework 들 중 

* 프런트 엔드 프레임 워크인 angular js

* 파이썬 기반의 풀 스택 프레임 워크인 django

* Client side web 개발을 JavaScript가 아니라 서버 쪽 언어로 개발 가능하게 Blazor가 포함된 asp.net core

이 세 프레임워크를 개괄적으로 비교해 보면 아래와 같다.

![](https://user-images.githubusercontent.com/66206572/87262716-eff40600-c4f5-11ea-9830-ef932b00c30c.png)
