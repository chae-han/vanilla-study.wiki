### * SOA 와 ROA

    1) SOA : service oriented architecture, 서비스 지향 아키텍쳐

        업무상 일처리에 해당하는 소프트웨어 기능 == 서비스로 판단

        이 서비스를 네트워크상에 연동해, 시스템 전체를 구축해 나가는 방법론

    2) ROA : resource oriented architecture, 자원 지향 아키텍쳐

        자원의 형태로 소프트웨어를 설계, 개발하기 위한 아키텍처와 프로그래밍 패러다임의 스타일

        ex) 한 리소스는 다른 용도로 재사용 될수 있는 소프트웨어의 구성 요소이다.
        

### * soap 과 rest

    1) soap : simple object access protocol

        http, https, smtp 등을 통해 xml 기반의 메시지를 네트워크상에서 교환하는 프로토콜

        **SOA 개념을 실현하기 위한 프로토콜**

        a) 데이터 및 관련 동작 (서비스 단위) 들을 WSDL로 정의 (WSDL(Web Services Description Language의 약자)은 웹 서비스 기술언어 또는 기술된 정의 파일의 총칭으로 XML로 기술)

        b) UDDI 라는 전역 서비스 저장소에 등록 (UDDI(Universal Description, Discovery and Integration)는 웹 서비스 관련 정보의 공개와 탐색을 위한 표준) 

        c) 서비스를 필요로 하는 자는 UDDI 에서 서비스를 찾음

        d) 서비스 요청자와 서비스 제공자 간에 soap을 이용하여 서비스를 호출하고 결과를 돌려받음  

![](https://user-images.githubusercontent.com/66206572/87867556-0a802080-c9c9-11ea-8afb-f6a3cf5c2906.png)

    2) rest : representational state transfer

        월드 와이드 웹과 같은 분산 하이퍼미디어 시스템을 위한 소프트웨어 아키텍쳐의 한 형식

        **ROA 개념의 아키텍쳐**

        rest는 http 프로토콜로 데이터를 전달하는 프레임워크로, rest 구조에서는 리소스는 그들만의 고유한 uri를 가지고, http의 기본 메소드인 get/put/post/delete만으로 접근할 수 있다. 

        soap과 달리 uddi 같은 중간 매체없이 고유 url로 직접 바로 전송하기 때문에 단순하고 빠름

        a) HTTP URL을 통해 자원을 명시

        b) HTTP Method(POST, GET, DELETE, PUT)를 통해 요청

        c) 해당 자원에 대한 CRUD(CREATE, READ, UPDATE, DELETE) 오퍼레이션을 적용

![](https://user-images.githubusercontent.com/66206572/87867557-1370f200-c9c9-11ea-8008-0add609df61b.png)

### * rest
