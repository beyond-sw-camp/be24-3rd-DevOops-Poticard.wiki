🛠️ Utils (공통 유틸리티)

Poticard 서비스 전반에서 공통으로 사용되는 토큰 관리, 암/복호화, 데이터 변환, 그리고 로컬 파일 경로 관리 기능을 제공하는 유틸리티 모듈입니다.
🌟 주요 유틸리티 클래스 (Key Utilities)
1. 🔑 JwtUtil (JWT 생성 및 검증)

인증 및 인가 프로세스의 핵심인 JSON Web Token(JWT)을 다루는 컴포넌트입니다.

    idx(사용자 식별자), email, role(권한), nickname 정보를 토큰의 Claim(Payload)에 담아 발행(createToken)합니다.

    환경 변수에서 주입받은 시크릿 키(jwt.secret)를 Base64로 디코딩한 후 HMAC SHA 알고리즘을 적용하여 서명용 암호화 키를 생성(getEncodedKey)합니다.

    클라이언트로부터 전달받은 토큰의 유효성을 검증하고, 파싱을 통해 idx(getUserIdx), 이메일(getUsername), 권한(getRole) 데이터를 안전하게 추출합니다.

2. 🔐 Aes256 (양방향 암호화)

민감한 정보를 안전하게 보호하기 위해 AES-256 알고리즘 기반의 암호화 및 복호화 기능을 제공합니다.

    AES/CBC/PKCS5Padding 암호화 방식을 사용합니다.

    암호화(encrypt): 보안 강화를 위해 매 작업마다 SecureRandom을 이용해 랜덤한 16바이트 IV(초기화 벡터)를 생성합니다. 생성된 IV와 암호문을 합친 후 최종적으로 Base64로 인코딩하여 반환합니다.

    복호화(decrypt): Base64로 디코딩된 바이트 배열에서 앞의 16바이트를 IV로 분리해내고, 나머지 바이트를 원본 데이터로 복원합니다.

3. 🔄 StringListConverter (JPA 데이터 타입 변환)

JPA 엔티티의 컬렉션 타입을 데이터베이스 컬럼에 맞춰 자동으로 변환해주는 커스텀 컨버터(AttributeConverter)입니다.

    데이터베이스에 저장할 때(convertToDatabaseColumn), 엔티티의 List<String> 데이터를 쉼표(,)를 구분자로 사용하는 단일 String으로 결합합니다.

    데이터베이스에서 엔티티로 읽어올 때(convertToEntityAttribute), 쉼표로 연결된 문자열을 다시 분리(split)하여 List<String> 형태로 복원합니다.

4. 📁 UploadUtil (로컬 파일 시스템 관리)

클라우드가 아닌 로컬 환경에 파일을 업로드할 때, 저장될 디렉토리 경로를 체계적으로 관리합니다.

    현재 날짜를 기준으로 yyyy/MM/dd 포맷의 폴더 경로 문자열을 생성합니다.

    환경 변수(project.upload.path)로 설정된 기본 업로드 경로 하위에 해당 날짜 폴더가 존재하는지 확인하고, 없다면 즉시 디렉토리를 생성(makeFolder)하여 반환합니다.