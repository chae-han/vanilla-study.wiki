# 1. From the DOM tree to the final rendering



# 2. css 기본 문법과 박스 모델

**selector {property:value; property:value;}**

html 요소 (div, p, ...)들은 모두 box 이다. css는 이 box 들의 style을 지정하기 위한 문법이다.

(welcome to box world! 😂)

### 1-1. selector

selector 로 지정할수 있는 것은 아래와 같다. 
 

- html 요소
- id
- class
- group (우의 selector들을 여러개 같이 사용하는 것, ','로 구분하여 연결)

### 1-2. box model

selector들은 모두 box이다. (어마무시한 박스들의 향연)

![gecko reflow visualiztion](https://user-images.githubusercontent.com/66206572/89114504-28b14a80-d4b8-11ea-9227-93a9096322a7.png)

![css box model](https://user-images.githubusercontent.com/66206572/89114626-a6c22100-d4b9-11ea-9f2b-b44610859ab0.png)

- 내용(content) : 텍스트나 이미지가 들어있는 박스의 실질적인 내용
- 패딩(padding) : 내용과 테두리 사이의 간격, 패딩은 눈에 보이지 않음
- 테두리(border) : 내용와 패딩 주변을 감싸는 테두리
- 마진(margin) : 테두리와 이웃하는 html 요소 사이의 간격, 마진은 눈에 보이지 않음

### 1-3. box 가 가질수 있는 속성

box 에 대해 생각해보자.

* **다른 box를 넣어서 배치할수 있는 큰 box와 다른 box를 넣을수 없을정도로 작은 box가 존재한다.**

     - 큰 box : display 속성이 block 인 요소를 의미한다. 언제나 새로운 line 에서 시작하여, 그 line의 모든 너비를 차지한다. (ex) div, h1, p, ul, ol, form)
     - 작은 box : display 속성이 inline 인 요소를 의미한다. 새로운 line에서 시작하지 않으며, 너비도 내용물 content 만큼만 차지한다. (ex) span, a, img)
     - 위와 같이 html 모든 요소들은 각자 자신의 기본 display property 값을 가지고 있고, 이 property는 변경 가능
       (block, inline, inline-block)
     
* **box모델은 포장한 선물박스와 같다. html 요소를 감싸는 포장박스 같은 '사각형의 border' 와,  그 포장 안에는 실제 내용물인 '사각형의 content'가 있다.** 

     - content(html 요소) 는 사각형으로 높이과 너비 값을 가진다. 그리고 그 값은 단위가 있다. 
     - border 는 포장박스의 두께, 스타일 등을 정의할수 있다. 
     - border와 content간의 관계를 정의해야 한다. (padding)
     - 여러 box들간의 관계도 정의해야한다. (margin)

* **box는 크기는 그대로 존재하면서 안보여지게 하거나(레이아웃에 영향), 아예 숨길수도 있다.**



참고 : http://tcpschool.com/css/css3_transform_2Dtransform
https://hahahoho5915.tistory.com/31

css 단위 : https://webdesign.tutsplus.com/ko/articles/7-css-units-you-might-not-know-about--cms-22573

부트스트랩 https://maczniak.github.io/bootstrap/scaffolding.html