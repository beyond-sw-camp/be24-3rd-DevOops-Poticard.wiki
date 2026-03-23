🏠 Welcome to the Poticard Project Wiki

환영합니다! 이 문서는 Poticard 프로젝트의 전체 아키텍처와 주요 모듈에 대한 가이드를 제공하는 공식 위키입니다. 아래의 각 섹션을 통해 도메인 중심 설계(DDD)를 기반으로 나뉜 서비스들의 역할과 책임을 확인할 수 있습니다.
🛠 Core Modules

프로젝트의 핵심 비즈니스 로직을 담당하는 도메인 서비스입니다.
💬 Chat & Notification

사용자 간의 실시간 메시징을 지원하고, 서비스 내 주요 이벤트 발생 시 시스템 알림을 처리하는 메커니즘을 담당합니다.
👤 User Management

회원가입, 로그인, Spring Security 기반의 인증 및 인가 처리를 수행하며, 사용자의 프로필 등 전반적인 라이프사이클을 관리합니다.
📇 Portfolio Service

사용자가 자신의 이력, 기술 스택, 결과물 등을 매력적으로 보여줄 수 있도록 디지털 포트폴리오를 생성하고 관리하는 기능을 제공합니다.
🏢 Company Service

일반 사용자가 아닌 기업 회원을 위한 특화 서비스로, B2B 네트워킹 및 기업 정보 관리를 지원합니다.
👪 Community

사용자들이 서로 소통하고 지식을 나눌 수 있는 공간으로, 게시글 작성, 댓글, 피드백 공유 등의 기능을 포함합니다.
🪪 Namecard

개인의 개성을 담은 디지털 명함을 생성합니다. 테마, 레이아웃, 키워드 등을 설정할 수 있으며 각 명함은 사용자와 1:1로 매핑되어 관리됩니다.
💳 Plans

Poticard 플랫폼 이용을 위한 구독 모델을 담당합니다. Free, Pro 등 다양한 플랜 등급에 따른 권한 및 혜택을 제어합니다.
🧩 Sub Modules

핵심 비즈니스 로직을 보조하거나 특정 기능을 독립적으로 수행하는 서비스입니다.
🧩 Section Service

포트폴리오나 명함을 구성하는 내부의 개별 섹션(블록) 요소들의 데이터를 구조화하고 조립하는 역할을 합니다.
☁️ Upload

사용자의 프로필 사진이나 포트폴리오 첨부 파일 등, AWS S3와 같은 클라우드 스토리지를 활용한 파일 업로드 및 다운로드 처리를 전담합니다.
🛒 Orders

플랜 결제, 구독 갱신 등 시스템 내에서 발생하는 주문의 라이프사이클과 결제 트랜잭션을 안전하게 관리합니다.
🏗 Infrastructure

시스템 전반에서 공통으로 사용되는 기반 설정 및 유틸리티 패키지입니다.
⚙️ Configuration

Spring Security, WebMvc, Database, Redis, 외부 API 연동 등 애플리케이션의 전역 환경 설정 코드를 모아둡니다.
📦 Common Modules

BaseResponse, 전역 예외 처리(Global Exception Handler), 공통 Enum 등 여러 도메인에서 중복으로 사용되는 리소스와 인터페이스를 제공합니다.
🛠️ Utils

날짜 및 시간 포맷팅, 문자열 파싱, 암호화 등 시스템 전반에서 자주 쓰이는 순수 공통 유틸리티 클래스들의 모음입니다.
🔌 External Resources

개발 및 협업을 위한 외부 리소스입니다.
📜 Swagger API Docs

실시간 REST API 테스트 및 엔드포인트 명세를 확인할 수 있는 공식 API 문서입니다. ( [API 문서 바로가기](http://api.poticard.kro.kr/swagger-ui/index.html) )
🎨 System ERD

데이터베이스의 테이블 구조 및 엔티티 간의 관계(연관관계)를 시각화한 다이어그램입니다. ( [의심스러운 링크 삭제됨] )

Last Updated: 2026-03-23