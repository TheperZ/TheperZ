## 안녕하세요, 백엔드 개발자 TheperZ입니다 👋

Java·Spring으로 서비스를 만들고 배포·운영해 온 백엔드 개발자입니다. 기능을 만드는 것에서 끝내지 않고, 성능과 데이터 정합성 문제를 측정해서 근거를 갖고 해결하려 합니다.

## 🛠 Projects

### Tripot: 여행 기록 공유 앱
[저장소](https://github.com/MNC-TEAM/Tripot_backend) · App Store 출시 후 운영(현재 종료) · 2024.10 ~ 2025.07 · 백엔드 2명

**맡은 일**: 인프라·CI/CD와 무중단 배포, 카카오·애플 소셜 로그인과 JWT 인증, 축제 데이터 수집과 지도 기반 조회 API, 관리자·신고 기능

**주요 문제 해결**
- **지도 축제 조회 쿼리 개선 (복합 인덱스)**
  지도를 확대·축소할 때마다 위·경도 범위 조회 쿼리가 반복됩니다. 위도·경도에 단일 인덱스를 각각 걸면 옵티마이저가 하나만 써서 효과가 거의 없었고, (위도, 경도) 복합 인덱스로 인덱스만 읽고 처리하게 바꿔 **평균 응답 시간을 51ms → 9ms로 줄였습니다.**
  (축제 데이터 약 5만 건, 200 스레드·10초 부하)
- **EC2 1대에서 Blue/Green 무중단 배포**
  비용을 줄이려고 EC2 1대에 Nginx 리버스 프록시와 운영 컨테이너 2개를 두고 Blue/Green 배포를 구성했습니다. 두 서버가 세션을 공유하지 않아 배포 직후 로그인 사용자가 403을 받는 문제를 피하려고, 세션 대신 **JWT + Redis Refresh Token** 방식을 골랐습니다.

### 구구모: 구기종목 모집·매칭 서비스
[저장소](https://github.com/MNC-TEAM/gugumo_backend) · [서비스](https://gugumo.vercel.app/) · 2024.04 ~ 2024.09 MVP 개발, 이후 2025.05까지 기능 추가·유지보수 · 백엔드 2명

**맡은 일**: 댓글·대댓글, 북마크, FCM 댓글 푸시 알림, 모집 마감 스케줄러, 추천 게시글

**주요 문제 해결**
- **댓글 수 반정규화와 동시성 문제**
  게시글 조회마다 댓글 수를 조인으로 세서, 게시글 20만·댓글 80만 건에서 평균 589ms가 걸렸습니다. 게시글 테이블에 댓글 수를 저장하는 반정규화로 **276ms로 줄였습니다.**
  그러자 동시에 댓글을 쓰면 갱신이 사라지는 Lost Update가 생겼습니다(20개 작성, 댓글 수는 13). 낙관적 락, REPEATABLE READ + 재시도, 비관적 락을 측정해 비교했고, 요청이 많을수록 차이가 커져(100 스레드 평균: 낙관적 락 392ms, 비관적 락 201ms) **비관적 락**으로 해결했습니다.
- **북마크 게시글 조회 N+1 → fetch join**
  지연 로딩 때문에 게시글·모임 조회 쿼리가 N번씩 더 나가던 것을 fetch join으로 한 번에 가져오게 바꿔 **평균 응답 시간을 581ms → 19.6ms로 줄였습니다.**
  (각 테이블 100만 건, 100 VU·10초 부하)

### 🚧 진행 중: live-auction
수만 명이 동시에 입찰하는 상황을 가정한 라이브 경매 백엔드에서, 대규모 트래픽 문제를 직접 찾아 해결하는 개인 프로젝트입니다. MVP 완성 후 공개 예정입니다.

Java 21 · Spring Boot 4.1 · MySQL 8.4 · Testcontainers

### 그 밖의 프로젝트
- [꿈나무 한입](https://github.com/SunEom/a-Dream-Leaf): 꿈나무 카드 가맹점 안내 앱 (팀 프로젝트, 백엔드 참여)

## ⚙️ Tech Stack
- **Backend**: Java, Spring Boot, Spring Data JPA, QueryDSL, Spring Security, JUnit 5
- **Database**: MySQL, PostgreSQL, Redis
- **Infra**: AWS EC2, Docker, Nginx, GitHub Actions

## 📝 Blog · 📫 Contact
- Blog: [runawayfromlazy.tistory.com](https://runawayfromlazy.tistory.com)
- Email: ckdgh7884@gmail.com
