# 🔌 API Endpoints

### 💬 Chat & Message
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/chat/room/create/{email}` | 상대방 이메일로 채팅방 생성 |
| `GET` | `/chat/room/list` | 내 채팅방 목록 (최신 메시지/안읽은 개수 포함) |
| `GET` | `/chat/room/{idx}/messages` | 대화 내역 조회 및 읽음 처리 |
| `POST` | `/chat/room/{idx}/upload/{type}` | 파일(이미지/문서) 업로드 |

### 🔔 Notification & SSE
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/push/sub` | Web Push 구독 정보 등록/업데이트 |
| `GET` | `/sse/subscribe/{userId}` | SSE 실시간 알림 구독 시작 |

### 🔌 WebSocket (STOMP)
* **Subscribe**: `/sub/chat/room/{roomIdx}`
* **Publish**: `/pub/chat/message`
* **WebRTC**: `/pub/{roomIdx}/webrtc` -> `/sub/webrtc`