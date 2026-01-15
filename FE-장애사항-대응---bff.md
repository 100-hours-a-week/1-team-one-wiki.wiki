### 예상 문제에 대응

1. catch-all 프록시를 검토했지만, 실제로는 Content-Length / body 전달(멀티파트/리다이렉트/스트리밍) 같은 운영 이슈가 발생할 수 있음을 확인 (https://mattburgess.medium.com/the-problem-with-nextjs-e44fd4c99d20)
    - **해결**:
        - 업스트림 요청에서 **`content-length` 및 hop-by-hop 헤더 제거**
        - body는 필요하면 **복제(arrayBuffer)**, 리다이렉트는 **manual**로 예외 케이스 축소
2. 요청 폭주로 업스트림(백엔드) 장애 전파
    
    BFF는 들어오는 요청을 그대로 업스트림에 전달해서, 트래픽 스파이크 때 업스트림이 429/5xx/타임아웃 → 재시도/동시 요청 증가로 악순환
    
- **해결(Backpressure)**:
    - 민감 엔드포인트만 동시성 제한/레이트리밋 + bounded queue(상한)
        - bff 내부에서 호출하는 토큰 갱신 (/refresh) 엔드포인트는 모든 api 호출과 관련이 있는, 장애 가능 지점이기 때문에 해당 엔드포인트에만 선제적으로 적용하기로 한다.
- 비고 :
이를 위해 p-queue 라이브러리를 사용하고자 한다. 
p-queue는 문서에서 `onRateLimit()`을 backpressure 용도로 명시하고, `onSizeLessThan()`로 큐 성장을 제어할 수 있어 선택했다.