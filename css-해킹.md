# 1. From the DOM tree to the final rendering

![pixel pipe line1](https://user-images.githubusercontent.com/66206572/89120770-ce35df80-d4f3-11ea-8de6-e454b3dc0f34.png)

![pixel pipe line2](https://user-images.githubusercontent.com/66206572/89120825-3389d080-d4f4-11ea-8069-7ceb7e36a308.png)

![pixel pipe line3](https://user-images.githubusercontent.com/66206572/89120829-38e71b00-d4f4-11ea-8690-ab186f94eae2.png)

     - javascript : 데이터 정렬, jQuery의 animate 함수, DOM 요소 추가등 시각적 변화를 일으키는 작업을 함
                    (단, 반드시 javascript로 시각적 변화를 트리거할 필요는 없음, 다른 api들이 많이 존재)
     - style : 어떤 css 규칙을 html의 어떤 요소에 적용할지 계산
     - layout calculation : 실제 style을 계산하는 단계로, 화면에서 얼마의 공간을 차지하고 어디에 배치되는지 계산
                            (이 프로세스는 브라우저에 상당한 영향을 줄 수 있음)
     - paint : 여러 layer들에 모든 시각적 부분을 그리는 작업으로, 그리기 호출 목록을 생성하고 픽셀을 채우는 프로세스
     - compositing(합성) : 페이지를 구성하는 여러 부분들이 여러 layer들로 그려졌기에, 페이지가 정확히 렌더링 되려면 정확한 순서를 지켜 화면에 그려져야 한다.  

# 2. content를 화면에 그리는 여러가지 방법

(참고: https://velog.io/@jakeseo_me/%EB%B8%8C%EB%9D%BC%EC%9A%B0%EC%A0%80%EC%97%90-%EA%B7%B8%EB%A6%BC%EC%9D%84-%EA%B7%B8%EB%A6%AC%EB%8A%94-%EB%B0%A9%EB%B2%95-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0-SVG-vs-Canvas)

     - 그림판, 포토샵에서 그려서 첨부

     - DOM 요소 사용 : 우리가 아는 일반적인 방법으로 html, css, javascript 사용하는 것, 브라우저에 화면에 표시 할 내용을 알려주는 그리기 지시에 불과하며, 결국 지시된 코드를 시각적으로 변환하는 것은 browser의 graphic API 에 의해 처리됨 (즉, 메모리 내에서 최종 출력 모양을 위한 모델을 만든 후, 브라우저가 이해하는 그리기 호출로 변경)

![](https://user-images.githubusercontent.com/66206572/89121184-b4969700-d4f7-11ea-9a69-74c452c39f9c.png)

     - canvas 요소 사용 : 즉각적인 모드, 자바스크립트 드로잉 API (자바스크립트에 익숙한 사람, 또는 콘솔 게임같이 사용자와 상호작용할때 사용)

![](https://user-images.githubusercontent.com/66206572/89121190-c710d080-d4f7-11ea-94e5-74d388f7a481.png)

     - SVG 요소 사용 : 해상도가 깨지지 않는 벡터 아트 구현

# 3. 화면에 대해서

### 3-1. viewport 란?

브라우저들은 viewport 로 알려진 **가상 window상에 페이지를 렌더링**하는데, 이때 viewport란 화면(Display) 상의 표시 영역을 의미

해상도란 얼마나 많은 픽셀로 이루어져 있는가를 의미한다. ex) 1920 x 1080이라고 하면 가로 1920개의 픽셀 , 세로 1080개의 픽셀이 있음을 의미

아래의 모든 width와 height들은 meter 같은 길이 개념이 아니다. 얼마나 많은 CSS pixels 로 이뤄져 있는가를 의미한다.

(the inner width of the window is measured in CSS pixels)

![viewport 데스크톱, 모바일 차이](https://user-images.githubusercontent.com/66206572/89156237-47d9d600-d5a5-11ea-92f0-78ce85a374ac.png)

     1. 데크스톱의 브라우저

        : 페이지 크기는 그대로이고, 브라우저 창 조절에 따라 페이지에서 보여지는 부분이 변동
          
          사용자가 브라우저 창의 크기를 조절하면서 viewport의 크기도 조절할 수 있고, 웹페이지가 viewport보다 크면 스크롤을 하여 나머지 영역을 볼 수 있음

        (-> window.innerWidth는 창 틀을 제외한 content와 스크롤을 포함한 크기로, viewport(document.documentElement.clientWidth) 와 window.innerWidth는 동일)

![데스크톱 브라우저에서 screen, window outer/inner, viewport](https://user-images.githubusercontent.com/66206572/89160714-76a77a80-d5ac-11ea-9a92-8573c3268f32.png)

![데스크톱 브라우저 창 사이즈 조절에 따른 사이즈 변경](https://user-images.githubusercontent.com/66206572/89160812-a0f93800-d5ac-11ea-8fac-2dfadd058b54.png)

위 그림과 같이 데스크톱 브라우저에서 window inner와 viewport가 동일하다. 

     2. 스마트폰의 브라우저 

        : 브라우저 창 사이즈는 그대로이고, 확대/축소에 따라 페이지에서 보여지는 부분의 '배율이 변경'됨.(크기 변경 x)

          모바일의 viewport는 브라우저 창(visible area) 보다 크거나 작을수 있음

          상하좌우로 움직이거나, 더블탭, 줌인, 줌아웃을 통해 viewport의 배율을 변경할 수 있음 (크기 변경 x)

### 3-2. 단위 (Physical pixels, CSS pixels, dip, dpr, ppi, dpi)

![](https://user-images.githubusercontent.com/66206572/89248400-a311d400-d64a-11ea-83ee-3892b42708a8.png)

     1. Physical pixels (dp, device pixels)

     2. CSS pixels (dip, Device Independent Pixels)
        CSS 픽셀은 웹 페이지의 컨텐츠를 정확하게 측정하기 위해 브라우저에서 주로 사용되는 추상화 단위 
        일반적으로 CSS 픽셀을 장치 독립적 픽셀 (DIP)이라하며, 이름에서 알 수 있듯이 CSS 픽셀은 CSS를 작성할 때 사용하는 픽셀
        (참고)일반 화면에서 하나의 CSS 픽셀은 하나의 물리적 픽셀에 해당하고 Retina 화면에서 하나의 CSS 픽셀은 4 개의 물리적 픽셀에 해당.

     3. dpr (device pixel ratio)
        Device Pixel Ratio (dpr) = Physical Pixel (dp) / Device Independent Pixel (dip)

     4. ppi (pixel per inch)
        화면 픽셀 밀도 (ppi)는 디바이스 표면에 존재하는 픽셀 수를 의미하며, 일반적으로 인치당 픽셀 수를 계산.

     5. dpi (Dots Per Inch)

meta viewport 태그 : page(document)의 크기 및 배율을 제어하는 방법을 지시

screen, window(viewport), document(page)  

# 4. css 기본 문법과 박스 모델

**selector {property:value; property:value;}**

html 요소 (div, p, ...)들은 모두 box 이다. css는 이 box 들의 style을 지정하기 위한 문법이다.

(welcome to box world! 😂)

### 4-1. selector

selector 로 지정할수 있는 것은 아래와 같다. 
 

     - html 요소
     - id
     - class
     - group (우의 selector들을 여러개 같이 사용하는 것, ','로 구분하여 연결)

### 4-2. box model

selector들은 모두 box이다. (어마무시한 박스들의 향연)

![gecko reflow visualiztion](https://user-images.githubusercontent.com/66206572/89114504-28b14a80-d4b8-11ea-9227-93a9096322a7.png)

![css box model](https://user-images.githubusercontent.com/66206572/89114626-a6c22100-d4b9-11ea-9f2b-b44610859ab0.png)

     - 내용(content) : 텍스트나 이미지가 들어있는 박스의 실질적인 내용
     - 패딩(padding) : 내용과 테두리 사이의 간격, 패딩은 눈에 보이지 않음
     - 테두리(border) : 내용와 패딩 주변을 감싸는 테두리
     - 마진(margin) : 테두리와 이웃하는 html 요소 사이의 간격, 마진은 눈에 보이지 않음

### 4-3. box 가 가질수 있는 속성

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

... 계속 수정 중


참고 : http://tcpschool.com/css/css3_transform_2Dtransform
https://hahahoho5915.tistory.com/31

css 단위 : https://webdesign.tutsplus.com/ko/articles/7-css-units-you-might-not-know-about--cms-22573

부트스트랩 https://maczniak.github.io/bootstrap/scaffolding.html