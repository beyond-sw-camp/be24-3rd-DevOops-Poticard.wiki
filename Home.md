# 🗂️ Poticard Wiki

환영합니다! 본 위키는 Poticard (포티카드) 프로젝트의 백엔드 시스템 아키텍처, 기술 스택, 핵심 도메인 모델 및 기능 명세에 대한 상세한 가이드를 제공합니다.

---
## 🛠 시스템 아키텍처
<img width="668" height="545" alt="시스템 아키텍처 drawio" src="https://github.com/user-attachments/assets/eeb9a8cd-cc44-42ed-aaaa-fc0835bd06f2" />

---
## 💻 기술 스택 (Tech Stack)

* **Language & Framework**: Java 17+, Spring Boot 3.x
* **Database**: MariaDB, Spring Data JPA, Hibernate
* **Security & Auth**: Spring Security, JWT, OAuth2 (Google, Kakao)
* **Real-time & Messaging**: WebSocket (STOMP), Server-Sent Events (SSE), WebPush
* **Cloud & Storage**: AWS S3
* **External API**: 
  * **결제**: PortOne API
  * **AI**: Google Gemini API
* **Monitoring & Tracing**: Prometheus, Grafana, OTLP (Jaeger)

---

## 🏗 보안 및 실시간 통신망

### 🔐 보안 및 인증 아키텍처 (Security & Auth)
* **JWT 기반 인증**: 로그인 성공 시 엑세스 토큰(`ATOKEN`)을 HttpOnly Cookie로 발급하여 클라이언트 측의 보안 위협(XSS)을 방지합니다.
* **OAuth2 소셜 로그인**: 구글 및 카카오 로그인을 지원하며, `OAuth2AuthorizationRequestRepository`를 커스텀하여 인증 요청 정보를 AES256으로 암호화해 쿠키에 임시 저장합니다.
* **이메일 인증**: 로컬 회원가입 시 JavaMailSender를 통해 이메일 인증 링크(UUID 방식)를 발송하여 계정을 활성화(`enable=true`)합니다.

### 📡 실시간 통신 파이프라인 (Real-time Communication)
* **WebSocket & STOMP**: `/ws` 엔드포인트를 통해 연결하며, `JwtHandshakeInterceptor`를 통해 소켓 연결 시점에도 JWT 유효성을 검증합니다.
* **SSE (Server-Sent Events)**: 클라이언트가 채팅방에 접속해 있지 않을 때도 실시간 알림을 받을 수 있도록 `/sse/subscribe` 엔드포인트를 제공합니다.
* **WebPush**: 브라우저 백그라운드 상태에서도 알림을 수신할 수 있도록 VAPID 키 기반의 WebPush(`nl.martijndwars.webpush`)를 구현했습니다.

---

## 🛠 핵심 도메인 및 서비스 명세

Poticard 프로젝트의 핵심 비즈니스 로직을 담당하는 주요 도메인 서비스입니다. 각 도메인은 독립적인 역할을 수행하며, 유기적으로 연결되어 통합된 플랫폼 경험을 제공합니다.

### 👤 1. User (사용자 계정 및 인증)
> **플랫폼의 기반이 되는 사용자 관리 및 보안 도메인입니다.**

* **권한 분리**: 일반 유저(`ROLE_USER`)와 기업 유저(`ROLE_COMPANY`)로 역할을 명확히 구분하여 맞춤형 서비스를 제공합니다.
* **보안 및 인증**: JWT(JSON Web Token) 기반의 안전한 인증 시스템을 구축하였으며, Google 및 Kakao OAuth2 소셜 로그인과 이메일 인증 기반의 로컬 회원가입을 모두 지원합니다.
* **프로필 관리**: 가입 시 DiceBear API를 활용한 기본 아바타가 제공되며, 사용자의 연락처, 소속, 경력 등의 세부 정보를 유연하게 관리할 수 있습니다.

### 🪪 2. Namecard (디지털 명함)
> **사용자의 핵심 아이덴티티와 기술 스택을 한눈에 보여주는 디지털 명함 서비스입니다.**

* **1:1 맞춤형 명함**: 사용자당 1개의 고유한 명함을 보유하며, 개인의 개성을 살릴 수 있도록 테마, 색상, 레이아웃 커스터마이징을 지원합니다.
* **핵심 정보 압축**: GitHub, 블로그 등의 대표 링크와 주로 사용하는 기술 스택 키워드를 직관적으로 배치하여 네트워킹의 효율성을 높입니다.

### 📇 3. Portfolio & Section (포트폴리오 관리 및 AI 첨삭)
> **사용자의 작업물과 상세 이력을 구조화하여 보여주는 공간입니다.**

* **유연한 에디팅**: 여러 개의 포트폴리오를 목적에 맞게 생성할 수 있으며, `Section` 단위로 본문을 분할하고 순서를 자유롭게 재배치할 수 있습니다.
* **자동 키워드 추출**: 작성된 본문을 AI가 분석하여 사용된 프레임워크나 데이터베이스 등의 핵심 기술 스택을 자동으로 추출하고 태깅합니다.
* **✨ AI 스마트 어시스턴트 (PRO 전용)**:
  * **AI 첨삭**: Google Gemini API를 연동하여 사용자가 작성한 문장을 더욱 전문적이고 매끄러운 실무 언어로 교정해 줍니다.

### 🏢 4. Company (기업 채용 및 구인구직)
> **기업과 인재를 연결해 주는 맞춤형 채용 파이프라인입니다.**

* **상세 채용 공고**: 기업 유저는 기술 스택, 연봉, 원격 근무 여부 등 상세한 조건이 포함된 채용 공고를 등록할 수 있습니다.
* **지원 및 트래킹**: 일반 유저는 탭 한 번으로 자신의 포티카드(명함/포트폴리오)를 첨부하여 지원할 수 있으며, 기업은 지원자 목록을 효율적으로 관리할 수 있습니다.
* **스마트 추천**: 조회수와 즐겨찾기(스크랩) 데이터를 기반으로 유저에게 적합한 인기 채용 공고를 추천합니다.

### 👪 5. Community (개발자 소통 채널)
> **개발자 간의 지식 공유, 네트워킹, 문제 해결을 위한 커뮤니티 공간입니다.**

* **카테고리 분류**: 일반적인 네트워킹 게시글뿐만 아니라, 질문 및 답변(Q&A) 기능을 지원합니다.
* **문제 해결 트래킹**: Q&A 게시글의 경우 유효한 답변이 달리면 해결 완료 상태로 전환하여 정보의 품질을 높입니다.
* **인기글 시스템**: 좋아요 수, 댓글 수, 조회수 등의 인터랙션 지표를 종합하여 실시간 랭킹 및 인기글을 제공합니다.

### 💬 6. Chat (실시간 채팅 및 화상 통화)
> **유저 간, 혹은 지원자와 기업 간의 원활한 커뮤니케이션을 위한 실시간 통신 도메인입니다.**

* **실시간 텍스트 채팅**: WebSocket과 STOMP 프로토콜을 활용하여 지연 없는 1:1 채팅을 구현했습니다.
* **다양한 미디어 지원**: 텍스트뿐만 아니라 이미지, 문서 파일 등을 AWS S3와 연동하여 안전하게 첨부하고 공유할 수 있습니다.
* **영상 채팅 (WebRTC)**: 텍스트를 넘어선 깊이 있는 소통과 온라인 면접 등을 위해 1:1 실시간 화상 채팅 기능을 지원합니다.
* **스마트 알림**: 채팅방을 벗어나 있더라도 SSE(Server-Sent Events) 및 WebPush를 통해 즉각적인 알림을 수신할 수 있습니다.

### 💳 7. Plans (요금제 및 프리미엄 구독)
> **Poticard의 고급 기능을 잠금 해제하는 구독 결제 시스템입니다.**

* **안전한 결제 연동**: PortOne(포트원) API를 통해 신뢰도 높은 결제 시스템을 구축하였으며, 서버와 클라이언트 간의 교차 검증으로 결제 위변조를 차단합니다.
* **PRO 멤버십 혜택**: 결제 완료 시 즉시 AI 첨삭, 프리미엄 명함 테마 등 PRO 요금제 전용 기능에 대한 접근 권한이 부여됩니다.
---

## 🛠 인프라 및 설정 (Infrastructure)

* **AWS S3 연동**: `CloudUploadService`를 통해 프로필 이미지, 채팅 첨부파일, 포트폴리오 에디터 이미지 등을 년/월/일 폴더 구조로 업로드합니다.
* **Exception Handling**: `@RestControllerAdvice`와 커스텀 `BaseException`을 활용하여 성공/실패 응답을 통일된 `BaseResponse` 포맷으로 클라이언트에 전달합니다.
* **로깅 및 모니터링**: `application-dev.yml`에 Actuator 및 Prometheus 설정이 적용되어 있으며, OpenTelemetry(OTLP)를 통해 Jaeger로 분산 추적 데이터를 전송하도록 구성되어 있습니다.

---

## 🔌 External Resources
개발 및 협업을 위한 외부 리소스입니다.

### 📜 Swagger API Docs
실시간 REST API 테스트 및 엔드포인트 명세를 확인할 수 있는 공식 API 문서입니다. ( [API 문서 바로가기](http://api.poticard.kro.kr/swagger-ui/index.html) )

### 🎨 System ERD
데이터베이스의 테이블 구조 및 엔티티 간의 관계(연관관계)를 시각화한 다이어그램입니다. ( [Lucidchart 바로가기](https://lucid.app/...) )

---
*Last Updated: 2026-03-23*