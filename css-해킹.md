# 1. css 기본 문법과 박스 모델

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

