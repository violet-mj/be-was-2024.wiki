## index.html 반환 하기
- java Concurrent
  - 기존 Java Thread 모델
    - 스레드가 필요할 때 마다 생성하고 제거한다.
    - 스레드를 생성하는 비용은 매우 크다.
  - Concurrent 패키지
    - 스레드 풀을 만들어 스레드를 관리한다.
    - 스레드를 만들어 놓고 가져다 쓰기만 하면 되므로 스레드 생성, 제거 비용이 들지 않음
  - 자바의 스레드 모델
    - 자바는 os thread와 platform thread(java에서 만든 스레드)가 일대일로 매칭된다. 
    - 이는 os가 thread를 스케쥴링 하기 때문에 효율이 낮다.
      - os 스레드는 스레드 생성 유지 비용이 비싸기 때문에 효율이 좋지 않음
      - 컨텍스트 스위칭 비용이 비싸다.
  - virtual thread
    - JVM위에서 스케쥴링 되는 경량화 스레드를 말함.
    - Virtual Thread는 flatform thread 안에서 컨텍스트 스위칭 하므로 매우 빠르다. 
- BufferedInputStream
  - InputStream은 보통 1Byte씩 읽는다.
  - 이런 과정이 반복되면 많은 오버헤드가 발생할 수 있다.
  - Buffer를 만들어 중간에서 데이터를 모아서 보내도록 하자.

## 2. 다양한 MimeType 지원하기

### 확장자에서 MimeType으로 변환

1. 우선 경로에서 파일 확장자를 분리한다.

```java
public class PathParser {
    public String fileExtExtract(String fileName) {
        int pointPos = fileName.lastIndexOf(".");
        if(pointPos == -1) {
           throw new IllegalArgumentException("파일 확장자가 존재하지 않는 파일 이름입니다.");
        }
        return fileName.substring(pointPos);
    }
}
```

1. HashMap을 이용하여 파일 이름과 MimeType을 매핑하였다.

```java
public class MimeTypeMapper {
    private Map<String, MimeType> mimeTypeMapper;

    public MimeTypeMapper() {
        mimeTypeMapper = new HashMap<>() {{
            put(".html", MimeType.HTML);
            put(".css", MimeType.CSS);
            put(".js", MimeType.JAVASCRIPT);
            put(".svg", MimeType.SVG);
            put(".ico", MimeType.ICO);
            put(".png", MimeType.PNG);
            put(".jpg", MimeType.JPG);
        }};
    }

    public MimeType getMimeType(String ext) {
        if(mimeTypeMapper.containsKey(ext)) {
            return mimeTypeMapper.get(ext);
        }
        throw new IllegalArgumentException("확장자와 매핑되는 mimeType이 없습니다.");
    }
}
```

1. response의 `content-type` 헤더에 MimeType을 작성해주었다.

```java
dos.writeBytes("Content-Type: " + mimeType + "\r\n");
```

- 구현 방법
    1. Enum을 이용하여 구현하기
        - MimeType을 원시 값으로 나두는 것이 아니라 변수로 가질 수 있어 가독성이 좋다.
        - 모든 MimeType을 순회해야 된다는 단점이 있음
    2. HashMap을 이용하여 구현하기
        - 해싱을 하는 비용이 발생할 수 있음
    3. switch문을 이용하여 구현하기
        - 지원하는 `Content-Type` 이 늘어난다면 코드가 너무 길어질 가능성이 존재

### MimeType

- 미디어 타입이란 문서, 파일 또는 바이트 집합의 성격과 형식
- `type/subtype` 처럼 슬래시로 구분된 두 부분으로 구성됩니다.
    - type: 데이터 타입이 속하는 일반 카테고리
    - subtype: 정확한 종류의 데이터
- `type/subtype;parameter=value` 처럼 매개변수를 추가할 수 있습니다.
    - `charset` : 문자에 사용되는 문자 세트
    - `q` : client가 선호하는 mimeType의 우선순위

### Accept Header

- 클라이언트가 이해 가능한 컨텐츠 타입이 무엇인지를 알려줍니다.
- 콘텐츠 협상을 통해, 서버는 제안 중 하나를 선택하고 사용하며 `Content-Type` 응답 헤더로 클라이언트에게 선택된 타입을 알려줍니다.
    - 콘텐츠 협상
        - 클라이언트에게 적합한 자원을 제공하는 것
        - 클라이언트와 함께 서로의 입장 차이를 줄여나가며 거래할 자원을 결정한다.

### Content-Type

- 리소스의 media type을 나타내기 위해 사용됩니다.
- 반환된 컨텐츠의 컨텐츠 유형이 실제로 무엇인지를 알려줍니다.

### Enum Map vs Hash Map

- HashMap
    - 해싱을 하는 과정이 있으므로 추가적인 연산이 존재
    - 해시 충돌이 일어나는 과정에서 성능이 저하할 수 있다.
- EnumMap
    - 내부적으로 Array를 사용함.
        - enum을 선언한 순서대로 저장
        - oridinal()을 이용하여 순서를 반환 받을 수 있다.
    - get 함수
        - 배열을 통해 직접적으로 접근할 수 있다.
    
    ```java
        public V get(Object key) {
            return (isValidKey(key) ?
                    unmaskNull(vals[((Enum)key).ordinal()]) : null);
        }
    ```
    

- Http의 `Accept` 와 `Content-Type`에 대해 공부하는 시간이 되었다.
- 확장자와 MimeType을 매핑하는 기능을 구현하며 다른 분들과 다른 방식의 구현을 보고 어떤 장단점이 있을지 고민해보는 계기가 되었다.
- `HashMap` 과 `EnumMap` 를 비교해보는 시간을 가질 수 있었다.


## GET으로 회원가입

- Request 생성자안에 복잡한 로직을 넣지 말자
- unit test는 자세하게 작성하자
- 회원 가입 로직 작성 시 302 HttpCode 반환
- redirect 반환 시 location 헤더 추가 필요

## 피드백
- 커밋 메시지는 정확하고 상세하게 작성하자
- 변수 이름은 다른 사람이 잘 읽을 수 있게 정하자.
- .gitignore 작성하자.
  - .idea, gradle/wrapper와 같은 파일은 git에서 관리할 필요 없다.
- `System.out.println`을 코드안에 넣지 말자.
- HTTP 표준 문서(RFC)를 잘 살펴보자. 
  - Header는 항상 공백을 포함하지 않는다.
  - ": " 아닌 ":"으로도 response는 잘 작동한다.
- unit test는 예외 상황을 최대한 처리할 수 있도록 견고하게 작성해라
- String이 아닌 상수를 사용해서 작성하자. 사람은 완벽하지 않다.
- logger를 사용할 때 해당 클래스를 헷갈리지 말자. 

