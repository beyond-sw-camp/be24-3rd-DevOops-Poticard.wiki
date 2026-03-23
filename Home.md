제공해주신 사이드바 구조를 바탕으로, 프로젝트의 진입점 역할을 할 깔끔하고 체계적인 Wiki 홈(Home) 페이지 초안을 구성했습니다. 각 모듈에 대한 간단한 설명을 덧붙여 프로젝트를 처음 접하는 팀원들도 전체 구조를 쉽게 파악할 수 있도록 작성했습니다.

바로 복사해서 Home.md 파일이나 위키 메인 페이지에 적용하실 수 있습니다.
🏠 Welcome to the Poticard Project Wiki

환영합니다! 이 문서는 Poticard 프로젝트의 전체 아키텍처와 주요 모듈에 대한 가이드를 제공하는 공식 위키입니다. 왼쪽 사이드바 또는 아래의 인덱스를 통해 각 서비스의 상세 설계 및 API 명세를 확인할 수 있습니다.
🚀 Project Overview

Poticard는 사용자의 디지털 명함 및 포트폴리오를 관리하고, 다양한 사용자 간의 네트워킹을 지원하는 통합 플랫폼입니다. 본 위키는 도메인 중심 설계(DDD)를 기반으로 나뉜 각 모듈의 역할과 책임을 문서화하고 있습니다.
🛠 Core Modules

프로젝트의 핵심 비즈니스 로직을 담당하는 도메인 서비스입니다.

    [[💬 Chat & Notification|Chat-and-Notification]]: 사용자 간의 실시간 메시징 및 시스템 알림 처리 메커니즘

    [[👤 User Management|User-Management]]: 회원가입, 인증/인가(Security), 프로필 관리 등 전반적인 사용자 라이프사이클 관리

    [[📇 Portfolio Service|Portfolio-Service]]: 사용자의 이력 및 결과물을 보여주는 디지털 포트폴리오 생성 및 관리 기능

    [[🏢 Company Service|Company-Service]]: 기업 회원 관리 및 B2B 네트워킹을 위한 특화 서비스

    [[👪 Community|Community]]: 사용자 간의 소통, 게시글 작성 및 피드백 공유 공간

    [[🪪 Namecard|Namecard]]: 디지털 명함(Layout, Theme, Keywords) 생성 및 사용자 1:1 매핑 관리

    [[💳 Plans|Plans]]: 플랫폼 이용을 위한 구독 모델 및 플랜 등급(Free, Pro 등) 관리

🧩 Sub Modules

핵심 비즈니스 로직을 보조하거나 특정 기능을 독립적으로 수행하는 서비스입니다.

    [[🧩 Section Service|Section]]: 포트폴리오나 명함 내의 개별 섹션(블록) 구성 요소 및 데이터 관리

    [[☁️ Upload|Upload]]: 프로필 사진, 첨부 파일 등 AWS S3 기반의 클라우드 파일 업로드 처리

    [[🛒 Orders|Orders]]: 플랜 결제, 구독 갱신 등 주문 라이프사이클 및 결제 트랜잭션 관리

🏗 Infrastructure

시스템 전반에서 공통으로 사용되는 설정 및 유틸리티 패키지입니다.

    [[⚙️ Configuration|Configuration]]: Spring Security, WebMvc, DB, Redis 등 전역 환경 설정

    [[📦 Common Modules|Common Modules]]: BaseResponse, 전역 예외 처리(Global Exception Handler), 공통 Enum 등 도메인 간 공유되는 리소스

    [[🛠️ Utils|Utils]]: 날짜 포맷팅, 문자열 파싱, 암호화 등 공통 유틸리티 클래스 모음

🔌 External Resources

개발 및 협업을 위한 외부 리소스 링크입니다.

    [📜 Swagger API Docs](http://api.poticard.kro.kr/swagger-ui/index.html) - 실시간 REST API 테스트 및 명세 확인

    [suspicious link removed] - 데이터베이스 테이블 구조 및 관계도