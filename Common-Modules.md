🏗️ Common (공통 모듈 및 전역 처리)

Poticard 서비스 전체에서 공통으로 사용되는 API 응답 규격, 전역 예외 처리, JPA 엔티티 감사(Auditing) 속성, 그리고 전역 상수를 관리하는 핵심 모듈입니다.
🌟 주요 기능 (Key Features)
1. 📤 통일된 API 응답 (Global Response Format)

    모든 API 응답은 BaseResponse<T> 객체로 래핑되어 반환됩니다.

    응답 데이터는 항상 isSuccess(성공 여부), code(커스텀 상태 코드), message(응답 메시지), data(실제 페이로드) 구조를 유지하여 프론트엔드에서 일관된 데이터 처리가 가능합니다.

    응답 상태(코드 및 메시지)는 BaseResponseStatus Enum을 통해 중앙에서 관리됩니다.

        2000번대: 성공 응답 (예: SUCCESS).

        3000번대: 클라이언트 입력 오류, 인증/인가 오류 등 (예: JWT_EXPIRED, SIGNUP_DUPLICATE_EMAIL).

        5000번대: 서버 내부 오류 (예: AWS_UPLOAD_FAIL).

2. 🚨 전역 예외 처리 (Global Exception Handling)

    비즈니스 로직 중 발생하는 예외는 커스텀 예외 클래스인 BaseException을 통해 던져집니다. 이 예외는 내부에 BaseResponseStatus를 포함합니다.

    @RestControllerAdvice가 적용된 GlobalExceptionHandler가 애플리케이션 전역의 예외를 감지하고 가로챕니다.

    감지된 예외의 커스텀 에러 코드를 분석하여, 3000번대 오류는 HTTP 상태 코드 400(Bad Request)으로, 5000번대 오류는 500(Internal Server Error)으로 자동 매핑한 후 정형화된 BaseResponse.fail 형식으로 클라이언트에 반환합니다.

3. ⏱️ 공통 엔티티 시간 관리 (Base Entity Auditing)

    BaseEntity는 모든 테이블에서 공통으로 필요한 시간 추적용 필드(createdAt, updatedAt)를 제공하는 @MappedSuperclass입니다.

    JPA 엔티티 리스너(AuditingEntityListener.class)와 생명주기 콜백(@PrePersist, @PreUpdate)을 활용하여, 데이터가 DB에 처음 저장되거나 수정될 때 현재 시간을 자동으로 기록합니다.

4. 📌 전역 상수 (Constants)

    Constants.java 클래스에 서비스 전반에서 사용되는 정적 불변 값들을 정의하여 유지보수성을 높였습니다.

    기본 사용자 권한(ROLE_USER, ROLE_COMPANY) 및 최초 가입 시 할당되는 기본 프로필 이미지 URL 체계(Dicebear API)를 관리합니다.