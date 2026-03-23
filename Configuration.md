Poticard 프로젝트의 전역 설정 및 인프라 코드를 바탕으로 작성한 Github Wiki 초안입니다. 프로젝트 저장소 위키에 바로 적용하실 수 있습니다.
⚙️ Infrastructure & Configuration (인프라 및 전역 설정)

Poticard 프로젝트의 보안 정책, 실시간 통신(WebSocket), 외부 API 연동(결제) 및 전역 설정을 관리하는 도메인입니다.
🌟 핵심 설정 분류 (Key Configurations)
1. 🛡️ 보안 및 인증 (Security & Authentication)

    Spring Security 전역 설정

        JWT 기반의 Stateless(무상태) 세션 정책을 사용하여 서버 부하를 줄였습니다.

        REST API 특성에 맞춰 CSRF, HTTP Basic Auth, 폼 로그인을 비활성화했습니다.

        프론트엔드(http://localhost:5173)와의 원활한 통신을 위해 자격 증명(Credentials)을 포함한 모든 헤더와 HTTP 메서드를 허용하는 CORS 정책을 전역으로 설정했습니다.

        로그인, 회원가입, 웹소켓 등 특정 경로를 제외한 모든 요청에 JWT 인증 필터를 적용합니다.

    JWT 인증 필터 (JwtFilter)

        매 HTTP 요청마다 실행되어 ATOKEN 쿠키에 저장된 JWT를 검증합니다.

        토큰 만료(ExpiredJwtException) 시 즉시 해당 쿠키를 삭제 처리하고 클라이언트에 예외를 발생시킵니다.

    OAuth 2.0 소셜 로그인

        소셜 로그인 인가 요청 상태를 AES256으로 암호화하여 쿠키(OAUTH2_REQUEST)에 임시 보관합니다.

        성공적으로 로그인이 완료되면 JWT를 발급하여 ATOKEN 쿠키에 담고 프론트엔드로 리다이렉트합니다.

2. 💬 실시간 통신 및 웹소켓 (WebSocket & STOMP)

    WebSocket 엔드포인트 및 브로커 설정

        /ws 엔드포인트를 개방하고 클라이언트 호환성을 위해 SockJS를 지원합니다.

        내장 메세지 브로커를 활성화하여 메세지 발행(/pub), 구독(/sub), 그리고 특정 사용자 대상(/user) 경로를 분리했습니다.

    철저한 보안 인터셉터

        Handshake 검증: HTTP 연결이 웹소켓으로 업그레이드될 때 ATOKEN 쿠키의 JWT를 먼저 검증하고, 인증된 유저 정보를 웹소켓 세션 속성에 저장합니다.

        Subscribe 검증: 특정 채팅방(/sub/chat/room/{roomIdx})을 구독할 때, 핸드쉐이크 단계에서 저장한 유저 정보를 기반으로 실제 해당 채팅방의 참여자인지 철저히 검증(chatRoomService.isParticipant)합니다.

3. 💳 외부 API 연동 (External Integrations)

    PortOne(포트원) 결제 연동

        시크릿 키를 기반으로 PortOneClient를 빈(Bean)으로 초기화 및 등록하여, PRO 요금제 결제 내역 검증과 관리에 사용합니다.

4. 📝 문서화 및 데이터 감사 (Docs & Auditing)

    Swagger (OpenAPI)

        "PotiCard Spring API" 명세서를 자동 생성하여 백엔드 API 테스트 및 프론트엔드 개발자와의 원활한 협업을 지원합니다.

    JPA Auditing

        @EnableJpaAuditing 어노테이션을 통해 모든 주요 엔티티의 생성일(createdAt) 및 최근 수정일(updatedAt)을 데이터베이스에 자동 기록합니다.