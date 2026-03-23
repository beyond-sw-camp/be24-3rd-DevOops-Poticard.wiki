☁️ Upload (클라우드 파일 업로드 관리)

Poticard 서비스 내에서 프로필, 포트폴리오 에디터 이미지 등 다양한 첨부 파일을 클라우드 스토리지(AWS S3)에 안전하게 업로드하고 관리하는 공통 모듈입니다.
🌟 주요 기능 (Key Features)

    AWS S3 연동 업로드: Spring Cloud AWS 라이브러리의 S3Operations를 활용하여 Amazon S3 버킷에 파일을 직접 업로드합니다.

    체계적인 경로 및 고유 파일명 생성: 파일을 업로드하는 당일 날짜(yyyy/MM/dd)를 기준으로 폴더 경로를 동적으로 생성하여 파일을 체계적으로 분류합니다. 또한, 중복 파일명으로 인한 덮어쓰기 충돌을 방지하기 위해 원본 파일명 앞에 고유한 UUID를 결합하여 저장합니다.

    단일 및 다중 파일 지원: 단일 파일 업로드를 위한 saveFile 메서드와 여러 개의 파일을 한 번에 처리하는 upload 메서드를 모두 지원하여 상황에 맞게 사용할 수 있습니다.

🛠️ 인터페이스 및 구현체 (Interface & Implementation)
1. UploadService (인터페이스)

업로드 기능의 확장성과 다형성을 고려하여 설계된 인터페이스입니다.

    여러 개의 파일(List<MultipartFile>)을 입력받아 업로드된 파일들의 URL 목록(List<String>)을 반환하는 upload 메서드의 명세를 정의하고 있습니다.

2. CloudUploadService (구현체)

UploadService의 실제 AWS S3 구현체입니다.

    application.yml 등의 환경 설정 파일에서 주입받은 버킷 이름(spring.cloud.aws.s3.bucket)을 사용하여 업로드할 대상 버킷을 지정합니다.

⚙️ 주요 비즈니스 로직 흐름 (Workflows)
단일 파일 업로드 흐름 (saveFile)

    다른 컨트롤러나 서비스에서 전달받은 MultipartFile 객체가 null이거나 비어있는지(empty) 1차적으로 검증합니다. 비어있다면 null을 반환하여 불필요한 클라우드 요청을 방지합니다.

    검증을 통과한 파일은 현재날짜/UUID_원본파일명 형태의 S3 저장 경로(filePath)를 할당받습니다.

    s3Operations.upload() 메서드를 통해 지정된 버킷의 해당 경로로 파일의 바이트 스트림(getInputStream())을 전송합니다.

    업로드가 성공적으로 완료되면 생성된 S3 자원(S3Resource)의 절대 접근 URL(getURL().toString())을 문자열로 반환하여 데이터베이스에 저장할 수 있도록 합니다.

다중 파일 업로드 흐름 (upload)

    클라이언트로부터 List<MultipartFile> 형태의 파일 목록을 전달받습니다.

    내부적으로 반복문(for-each)을 돌며 각 파일에 대해 saveFile() 메서드를 순차적으로 호출합니다.

    업로드 중 오류가 발생하더라도 전체 프로세스가 중단되지 않도록 예외 처리(try-catch)가 되어 있으며, 정상적으로 업로드되어 URL을 반환받은 파일들만 결과 리스트에 담아 최종 반환합니다.