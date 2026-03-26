# 💬 실시간 소통 및 알림 인프라 (Chatting & Notification)

Poticard의 실시간 소통 인프라는 **WebSocket(STOMP)**을 통한 저지연 메시징과 **SSE/Web Push**를 활용한 고가용성 알림 시스템이 유기적으로 결합되어 있습니다.

---

## 🛠 기술 스택 채택 근거 (Implementation Rationale)

### 1. STOMP (Messaging Protocol)
* **구현 편의성**: Raw WebSocket 대비 표준화된 `pub/sub` 구조를 제공하여 메시지 라우팅 로직을 직관적으로 구축했습니다.
* **브로커 확장성**: 현재는 인메모리 방식을 사용하지만, 추후 대규모 트래픽 처리가 필요할 경우 **Redis나 Apache Kafka** 등 외부 메시지 브로커로 최소한의 코드 수정만으로 전환할 수 있는 유연한 구조를 설계했습니다.

### 2. WebRTC P2P & Signaling
* **P2P(Mesh) 방식**: 1:1 소통이 주를 이루는 서비스 특성상, 서버 부하가 없고 지연 시간(Latency)이 가장 짧은 P2P 방식이 최적이라고 판단했습니다.
* **인프라 통합**: 별도의 시그널링 서버를 구축하지 않고 기존 STOMP 채널을 시그널링 통로로 재활용함으로써 관리 포인트를 단일화했습니다.

### 3. Web Push API (VAPID)
* **서드파티 의존성 탈피**: FCM(Firebase) 등 특정 외부 서비스에 의존하지 않는 웹 표준 기술을 사용하여 프로젝트의 독립성과 유지보수 범위를 확보했습니다.
* **웹 표준 지향**: 브라우저 네이티브 기술과 VAPID 인증을 활용하여 추가 SDK 없이 보안성이 검증된 알림 환경을 구축했습니다.

### 4. SSE (Server-Sent Events)
* **실시간성 보완**: 사용자가 브라우저 알림 권한을 거부하여 Web Push가 작동하지 않는 상황에서도 서비스 내 실시간 데이터(안 읽음 상태 등) 동기화를 보장합니다.
* **리소스 최적화**: 양방향 통신이 필요 없는 알림은 HTTP 기반의 경량 프로토콜인 SSE로 분리하여 서버와 클라이언트의 부하를 최소화했습니다.

### 5. WebSocket & SSE 이원화 운영
* **장애 격리(SoC)**: 데이터 양이 많은 메시징(WebSocket)과 가벼운 알림(SSE) 통로를 분리하여 특정 모듈의 장애가 전체 인프라로 전파되는 것을 차단했습니다.
* **클라이언트 효율 관리**: 채팅방 밖에서는 무거운 WebSocket 연결 대신 SSE만 유지하게 하여 사용자 기기의 자원 소모를 제어합니다.

---

## 1. 실시간 메시징 아키텍처 (STOMP)

### 1.1 Pub/Sub 통신 모델
* **메시지 발행 (Publish)**: 클라이언트는 `/pub/chat/message` 엔드포인트로 메시지를 전송합니다.
* **메시지 구독 (Subscribe)**: 특정 채팅방 진입 시 `/sub/chat/room/{roomIdx}` 채널을 구독하여 실시간 메시지를 수신합니다.
* **보안**: `StompHeaderAccessor`를 통해 WebSocket 핸드쉐이크 시점에 유효한 사용자인지 검증합니다.

### 1.2 지능형 읽음 처리 (Read Receipt Logic)
* **송신 시 상태 판별**: `SimpUserRegistry`를 조회하여 수신자가 현재 해당 채팅방 채널을 구독(Subscribed) 중인지 확인합니다. 구독 중이면 `isRead = true`, 아닐 경우 `false`로 저장 후 알림 모듈을 트리거합니다.
* **수신 시 상태 갱신**: 사용자가 대화 내역 조회(GET) 시 본인에게 온 미확인 메시지를 일괄 `UPDATE`합니다.
* **상태 동기화**: 읽음 처리가 완료되면 `/sub/chat/room/{roomIdx}` 채널로 `READ_RECEIPT` 이벤트를 발행하여 상대방 화면의 '안 읽음' 표시를 즉시 제거합니다.

---

## 2. 실시간 화상 채팅 및 미디어 공유 (WebRTC)

### 2.1 하이브리드 시그널링 (Signaling over STOMP)
* 별도의 서버 없이 기존 STOMP 브로커를 시그널링 채널로 활용합니다.
* **엔드포인트**: `/pub/{roomIdx}/webrtc`
* **교환 데이터**: Peer 간 연결 수립을 위한 SDP(Offer/Answer) 및 ICE Candidates 정보를 JSON 형태로 교환합니다.

### 2.2 미디어 스트림 제어
* **멀티 스트림**: `getUserMedia`(카메라/마이크)와 `getDisplayMedia`(실시간 화면 공유)를 동시에 지원합니다.
* **유연한 UI**: 로컬 영상을 조절할 수 있는 PIP(Picture-in-Picture) 인터페이스를 제공하며, 통화 중 상대방의 `partnerInfo`를 실시간으로 노출합니다.
* **자원 최적화**: 컴포넌트 해제(`onUnmounted`) 시 미디어 트랙을 정지하고 PeerConnection을 명시적으로 종료하여 리소스 누수를 방지합니다.

---

## 3. 하이브리드 알림 시스템 (SSE & Web Push)

사용자가 앱을 보고 있지 않거나 채팅방 밖에 있을 때 메시지를 놓치지 않도록 이중 알림 구조를 채택합니다.

### 3.1 SSE (Server-Sent Events)
* **용도**: 웹소켓보다 가벼운 실시간 이벤트 전달 통로 (예: 새로운 채팅방 생성 알림, 읽음 확인 등).
* **연결 관리**: `ConcurrentHashMap`을 사용하여 유저별 `SseEmitter`를 관리하며, 타임아웃 발생 시 안전하게 맵에서 제거하여 자원을 회수합니다.
* **안정성**: 최초 연결 시 503 에러 방지를 위해 더미 `connect` 이벤트를 발송합니다.

### 3.2 Web Push (VAPID)
* **용도**: 브라우저가 닫혀 있거나 백그라운드 상태일 때 OS 레벨의 푸시 알림 전송.
* **보안**: VAPID 공인 키 암호화 방식을 사용하여 수신자 기기를 식별합니다.

---

## 4. 미디어 및 데이터 생명주기

### 4.1 파일 첨부 및 유효성 검사
* **지원 타입**: IMAGE(jpeg, png 등), DOC(pdf, docx 등).
* **처리 흐름**: 클라우드 스토리지 업로드 ➔ 고유 URL 생성 ➔ `ChatAttachments` 엔티티 생성 및 메타데이터 저장 ➔ `ChatMessage`와 연동하여 실시간 전송.

### 4.2 데이터 자동 정리 (Cleanup)
* **Soft Leave**: 유저가 방을 나갈 때 해당 참여자 필드(`hostUser` 또는 `guestUser`)만 `null`로 변경하여 기록을 유지합니다.
* **Hard Delete**: 두 사용자 모두 방을 나가 참여 인원이 0명이 되면, `CascadeType.ALL` 설정에 의해 해당 방과 연결된 모든 메시지 및 첨부파일 데이터가 물리적으로 완전 삭제됩니다.

---

## 🛠 핵심 로직 흐름도 (Sequence)

1. **Message Send**: Client ➔ `/pub/chat/message`
2. **Subscription Check**: Server (상대방이 현재 채팅방에 접속 중인가?)
3. **Persistence**: 메시지 저장 (접속 여부에 따른 `isRead` 플래그 포함)
4. **Push/SSE Alert**: 상대방이 오프라인일 경우 ➔ 알림 전송 (Web Push/SSE)
5. **Real-time Delivery**: 상대방이 온라인일 경우 ➔ 웹소켓(STOMP) 채널을 통해 즉시 전송