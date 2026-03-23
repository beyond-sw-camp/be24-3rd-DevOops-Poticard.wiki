# 📁 File Attachment System

## 1. 파일 업로드 프로세스
1. 클라이언트가 `MultipartFile`과 함께 `/chat/room/{idx}/upload/{type}` 호출.
2. `CloudUploadService`를 통해 물리적 파일 업로드 후 URL 획득.
3. `ChatAttachments` 엔티티에 파일명, 타입, 사이즈, URL 저장.
4. 해당 정보를 포함한 `ChatMessage`를 생성하여 채팅방에 브로드캐스팅.

## 2. 데이터 구조 (ChatAttachments)
* **filePath**: 클라우드 저장소 내 접근 URL
* **fileType**: `IMAGE`, `DOC` (MIME 타입 체크 포함)
* **chatMessage**: 해당 파일이 속한 메시지 객체와 `@ManyToOne` 연관관계