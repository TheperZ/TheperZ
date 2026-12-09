# TheperZ | Java·Spring 백엔드 개발자

팀 프로젝트 두 개의 백엔드를 맡아 배포와 운영까지 했고, 인덱스, 반정규화, 락 방식 같은 선택은 부하 테스트로 비교해서 정해 왔습니다.

[블로그](https://runawayfromlazy.tistory.com) · ckdgh7884@gmail.com

## Projects

**Tripot** · 여행 기록 공유 iOS 앱 · 백엔드 2인 · 2024.10 ~ 2025.07 (App Store 출시, 현재 운영 종료)
- 지도 축제 조회에 (위도, 경도) 복합 인덱스 적용, 평균 응답 51ms에서 9ms로 단축 (5만 건, 200 스레드)
- EC2 한 대에 Nginx와 컨테이너 2개로 Blue/Green 무중단 배포 구성
- 배포 중 로그인이 풀리지 않도록 세션 대신 JWT + Redis Refresh Token 채택
- 카카오·애플 소셜 로그인, GitHub Actions + Docker CI/CD, 관리자·신고 기능

`Java` `Spring Boot` `MySQL` `Redis` `Docker` `Nginx` · [저장소](https://github.com/MNC-TEAM/Tripot_backend)

**구구모** · 구기종목 모집·매칭 웹 서비스 · 백엔드 2인 · 2024.04 ~ 2024.09 MVP, 2025.05까지 유지보수
- 게시글에 댓글 수를 저장하는 반정규화로 게시글 조회 평균 589ms에서 276ms로 단축 (게시글 20만, 댓글 80만 건)
- 그 뒤 동시 댓글 작성에서 생긴 Lost Update를 낙관적 락, 재시도, 비관적 락으로 측정 비교한 뒤 비관적 락으로 해결
- 북마크 조회 N+1을 fetch join으로 제거, 평균 581ms에서 19.6ms로 단축 (테이블별 100만 건)
- FCM 댓글 푸시 알림, 모집 마감 스케줄러

`Java` `Spring Boot` `PostgreSQL` `QueryDSL` `FCM` · [저장소](https://github.com/MNC-TEAM/gugumo_backend) · [서비스](https://gugumo.vercel.app/)

**live-auction** · 개인 프로젝트 · 진행 중
- 수만 명 동시 입찰을 가정한 라이브 경매 백엔드에서 트래픽 문제를 찾아 해결하는 중, MVP 완성 후 공개 예정

`Java 21` `Spring Boot 4.1` `MySQL 8.4` `Testcontainers`

그 밖에: [꿈나무 한입](https://github.com/SunEom/a-Dream-Leaf) (꿈나무 카드 가맹점 안내 앱, 팀 프로젝트 백엔드 참여)

## Tech Stack
- Backend: Java, Spring Boot, Spring Data JPA, QueryDSL, Spring Security, JUnit 5
- Database: MySQL, PostgreSQL, Redis
- Infra: AWS EC2, Docker, Nginx, GitHub Actions
