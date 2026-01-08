모든 api 엔드포인트는 정해지지 않음

편의를 위해 프론트엔드에서 작성했음을 알립니다.

# 페이징 규격

무한스크롤 프론트엔드 전략 

- 첫페이지는 ssr + 그 후에 무한스크롤 (csr)
- 이를 위해서 ssr 데이터가 클라이언트 infinitequeyr 1페이지로 그대로 이어져야 한다.

page vs cursor 일지를 정해야 함 

fe 에서는 cursor 를 제안. ⇒ 이유 : 글이 계속 추가되는 피드이기 때문에, 데이터 변동에서 안정적임

request 

- limit - 페이지 크기
- cursor - 다음페이지 커서
- 태그 검색 정보

response

- 게시글 목록
- 다음 페이지 커서
- hasNext

cursor 적용 시 서버에서 구현해야 할 점들 

- `cursor`는 **opaque string**(내부적으로 `{createdAt, id}` 혹은 `{score, id}` 같은 위치정보)
- 서버는 `cursor`를 해석해 “다음 구간”을 조회:
    - `latest` 기준 예시:
        - 다음 페이지 조건:
            
            `(createdAt < cursor.createdAt) OR (createdAt = cursor.createdAt AND id < cursor.id)`
            
- 응답의 `nextCursor`는 “이번 응답의 마지막 아이템” 기준으로 생성

# 온보딩 페이지

이미 로그인 된 상황에 최초에만 띄워주는 페이지 

→ 로그인 된 상황에 온보딩 정보 있는지를 알려주는 필드 or api 가 필요

- get /me 필드에 추가
- 또는
- /onboarding/status api 호출하여 확인
    
    이때는 온보딩 완료 여부를 보내주도록 한다. 
    

완료 시 /onboarding/complete 같이 완료 상태를 보내주도록 한다. 

논의해야 할 사항 - 질문을 보여주는 형식

1. 프론트엔드에서 질문을 저장하도록 한다. 
    1. 정답만 complete post 시 전달하도록 한다.

# 메인/알림 설정

get /me 사용자 정보

잔디 일주일치 정보 

⇒ 

- 잔디는 날짜 범위 별로 조회할 수 있어야 한다.
- 잔디는 날짜마다 오늘 온 알림 중 성공한 횟수/ 오늘 온 전체 알림 수를 보여줄 수 있어야 한다.