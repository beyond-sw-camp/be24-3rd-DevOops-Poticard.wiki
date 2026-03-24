# 🗂️ Poticard Wiki

환영합니다! 본 위키는 Poticard (포티카드) 프로젝트의 백엔드 시스템 아키텍처, 기술 스택, 핵심 도메인 모델 및 기능 명세에 대한 상세한 가이드를 제공합니다.

---

## 🛠 Core Modules
프로젝트의 핵심 비즈니스 로직을 담당하는 도메인 서비스입니다.

### 👤 User 💬
사용자는 일반 유저(ROLE_USER)와 기업 유저(ROLE_COMPANY)로 구분됩니다.

### 🪪 Namecard
사용자의 대표적인 아이덴티티를 나타내는 디지털 명함입니다.

### 📇 Portfolio & Section
사용자의 작업물과 이력을 관리하는 공간입니다. PRO 요금제 사용자를 위한 AI 첨삭 기능이 구현되어 있습니다.

### 🏢 Company
기업 유저가 채용 공고를 올리고, 일반 유저가 지원할 수 있는 도메인입니다.

### 👪 Community
개발자 간의 지식 공유 및 소통 공간입니다.

### 🪪 Namecard
사용자와 사용자, 혹은 지원자와 기업 간의 1:1 실시간 채팅을 지원합니다.

### 💳 Plans
Poticard 플랫폼 이용을 위한 구독 모델을 담당합니다. Free, Pro 등 다양한 플랜 등급에 따른 권한 및 혜택을 제어합니다.

---

## 🧩 Sub Modules
핵심 비즈니스 로직을 보조하거나 특정 기능을 독립적으로 수행하는 서비스입니다.

### 🧩 Section Service
포트폴리오나 명함을 구성하는 내부의 개별 섹션(블록) 요소들의 데이터를 구조화하고 조립하는 역할을 합니다.

### ☁️ Upload
사용자의 프로필 사진이나 포트폴리오 첨부 파일 등, AWS S3와 같은 클라우드 스토리지를 활용한 파일 업로드 및 다운로드 처리를 전담합니다.

### 🛒 Orders
플랜 결제, 구독 갱신 등 시스템 내에서 발생하는 주문의 라이프사이클과 결제 트랜잭션을 안전하게 관리합니다.

---

## 🏗 Infrastructure
시스템 전반에서 공통으로 사용되는 기반 설정 및 유틸리티 패키지입니다.

### ⚙️ Configuration
Spring Security, WebMvc, Database, Redis, 외부 API 연동 등 애플리케이션의 전역 환경 설정 코드를 모아둡니다.

### 📦 Common Modules
`BaseResponse`, 전역 예외 처리(`Global Exception Handler`), 공통 Enum 등 여러 도메인에서 중복으로 사용되는 리소스와 인터페이스를 제공합니다.

### 🛠️ Utils
날짜 및 시간 포맷팅, 문자열 파싱, 암호화 등 시스템 전반에서 자주 쓰이는 순수 공통 유틸리티 클래스들의 모음입니다.

---

## 🔌 External Resources
개발 및 협업을 위한 외부 리소스입니다.

### 📜 Swagger API Docs
실시간 REST API 테스트 및 엔드포인트 명세를 확인할 수 있는 공식 API 문서입니다. ( [API 문서 바로가기](http://api.poticard.kro.kr/swagger-ui/index.html) )

### 🎨 System ERD
데이터베이스의 테이블 구조 및 엔티티 간의 관계(연관관계)를 시각화한 다이어그램입니다. ( [Lucidchart 바로가기](https://lucid.app/...) )

---
*Last Updated: 2026-03-23*