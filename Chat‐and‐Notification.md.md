# 💬 Chatting & Notification System

본 문서는 Poticard의 실시간 소통 및 유저 알림 시스템에 대한 통합 기술 명세를 다룹니다.

---

## 🏗 1. System Architecture
실시간성 확보와 데이터 정합성을 위해 WebSocket과 SSE를 혼합하여 사용합니다.

* **Messaging**: WebSocket (STOMP) 기반 Pub/Sub 모델
* **Push**: VAPID 기반 Web Push (비접속 시 알림)
* **Real-time Event**: SSE (Server-Sent Events) 기반 가벼운 이벤트 전달
* **Storage**: JPA (MySQL) + Cloud File Storage

---

## 💬 2. Chatting Detail

### **2.1 실시간 메시징 및 읽음 확인**
1.  **메시지 전송**: 사용자가 `/pub/chat/message`로 메시지를 전송합니다.
2.  **구독 상태 확인**: `SimpUserRegistry`를 통해 수신자가 현재 채팅방 채널을 구독 중인지 확인합니다.
3.  **읽음 처리**: 
    * 구독 중이면 `isRead = true`로 저장 후 메시지 전송.
    * 비접속 시 `isRead = false`로 저장 후 알림 모듈 호출.
4.  **읽음 알림(Read Receipt)**: 유저가 방에 진입 시 미확인 메시지를 일괄 업데이트하고, 상대방에게 읽음 완료 이벤트를 발행합니다.

### **2.2 파일 첨부 (Attachments)**
* **ContentsType**: `IMAGE`, `DOC` 타입을 지원합니다.
* **업로드 로직**: 클라우드 스토리지에 업로드 후 URL을 `ChatAttachments`에 저장하고, 이를 메시지 엔티티와 연동하여 브로드캐스팅합니다.

### **2.3 채팅방 관리**
* **퇴장 로직**: 호스트/게스트 중 한 명이 나가면 해당 필드를 `null` 처리합니다.
* **자동 삭제**: 참여자가 0명이 되면 방과 모든 메시지, 첨부파일 메타데이터를 물리적으로 삭제합니다.

---

## 🔔 3. Notification & SSE Detail

### **3.1 Web Push (VAPID)**
* 상대방이 채팅방에 접속하지 않았을 때, 브라우저 알림을 통해 메시지 내용을 전달합니다.
* `NotificationService`에서 유저별로 저장된 `endpoint` 및 `keys`를 조회하여 전송합니다.

### **3.2 SSE (Server-Sent Events)**
* **Endpoint**: `GET /sse/subscribe/{userId}`
* 웹소켓 연결 전이나, 채팅방 밖에서 발생하는 가벼운 알림(예: 새로운 채팅방 초대 등)을 처리하기 위해 사용합니다.
* `ConcurrentHashMap`을 통해 서버 메모리에서 유저별 커넥션을 관리합니다.

---

## 🔌 4. API & Endpoint Reference

### **HTTP API**
| Category | Method | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **Chat** | `POST` | `/chat/room/create/{email}` | 채팅방 생성 |
| | `GET` | `/chat/room/list` | 내 채팅방 목록 조회 |
| | `GET` | `/chat/room/{idx}/messages` | 대화 내역 조회 |
| | `POST` | `/chat/room/{idx}/upload/{type}` | 파일 업로드 |
| **Push** | `POST` | `/push/sub` | Web Push 구독 정보 등록 |
| **SSE** | `GET` | `/sse/subscribe/{userId}` | SSE 실시간 알림 구독 |

### **WebSocket (STOMP)**
* **Publish**: `/pub/chat/message`
* **Subscribe**: `/sub/chat/room/{roomIdx}`
* **Signaling**: `/pub/{roomIdx}/webrtc`