# 🔔 Notification & SSE Service

## 1. Web Push (NotificationService)
* **기술 스택**: `nl.martijndwars.webpush` (VAPID 라이브러리)
* **동작**: 유저의 브라우저 구독 정보(Endpoint, Keys)를 저장하고, 채팅 메시지 수신자가 비접속 상태일 때 푸시 알림을 발송합니다.

## 2. SSE (Server-Sent Events)
* **Endpoint**: `GET /sse/subscribe/{userId}`
* **특징**: 
  * `ConcurrentHashMap`을 이용해 유저별 `SseEmitter` 관리.
  * 최초 연결 시 503 에러 방지를 위한 `connect` 이벤트를 전송합니다.
  * 웹소켓보다 가벼운 실시간 알림 창구로 활용됩니다.

## 3. 알림 페이로드 구조
```json
{
  "roomIdx": 1,
  "senderName": "홍길동",
  "contents": "안녕하세요!",
  "contentsTime": 1711123456789
}