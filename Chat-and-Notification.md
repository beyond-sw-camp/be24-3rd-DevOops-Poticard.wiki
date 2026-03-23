# 💬 Chatting & Notification System Specification

Poticard의 실시간 소통 인프라는 **WebSocket(STOMP)**을 통한 저지연 메시징과 **SSE/Web Push**를 활용한 고가용성 알림 시스템이 유기적으로 결합되어 있습니다.

---

## 1. 실시간 메시징 아키텍처 (STOMP)

### **1.1 Pub/Sub 통신 모델**
* **메시지 발행 (Publish)**: 클라이언트는 `/pub/chat/message` 엔드포인트로 메시지를 전송합니다. 
* **메시지 구독 (Subscribe)**: 사용자가 특정 채팅방에 진입하면 `/sub/chat/room/{roomIdx}` 채널을 구독하여 실시간으로 메시지를 수신합니다.
* **보안**: `StompHeaderAccessor`를 통해 WebSocket 핸드쉐이크 시점에 인증된 사용자인지 검증합니다.

### **1.2 지능형 읽음 처리 (Read Receipt Logic)**
데이터 정합성과 실시간 상태 반영을 위해 다음과 같은 프로세스를 거칩니다.

1. **송신 시 상태 판별**: 
   * `SimpUserRegistry`를 조회하여 수신자가 현재 해당 채팅방 채널을 **구독(Subscribed)** 중인지 확인합니다.
   * 구독 중이라면 즉시 `isRead = true`로 저장, 아닐 경우 `false`로 저장 후 알림 모듈을 트리거합니다.
2. **수신 시 상태 갱신**: 
   * 사용자가 대화 내역을 조회(`GET /messages`)하는 시점에 본인에게 온 미확인 메시지를 일괄 `UPDATE` 합니다.
3. **상태 동기화**: 
   * 읽음 처리가 완료되면 `/sub/chat/room/{roomIdx}` 채널로 `READ_RECEIPT` 이벤트를 발행하여, 상대방 화면에서도 즉시 '안 읽음' 표시가 사라지도록 처리합니다.

---

## 2. 실시간 화상 채팅 및 미디어 공유 (WebRTC)

Poticard는 텍스트를 넘어선 대면 소통을 위해 **WebRTC** 표준을 활용한 저지연 화상 채팅 기능을 제공합니다.

### **2.1 하이브리드 시그널링 (Signaling over STOMP)**
별도의 시그널링 서버를 구축하는 대신, 기존의 **STOMP 브로커**를 시그널링 채널로 재활용합니다.
* **엔드포인트**: `/pub/{roomIdx}/webrtc`
* **교환 데이터**: Peer 간 연결 수립을 위한 **SDP(Offer/Answer)** 및 **ICE Candidates** 정보를 JSON 형태로 교환합니다.

### **2.2 미디어 스트림 제어 (`VideoChat.vue`)**
* **멀티 스트림**: `getUserMedia`를 통한 카메라/마이크 제어와 `getDisplayMedia`를 통한 **실시간 화면 공유**를 지원합니다.
* **유연한 UI**: 
    * 로컬 영상을 확대/축소할 수 있는 **PIP(Picture-in-Picture)** 인터페이스를 제공합니다.
    * 화상 대화 중 상대방의 `partnerInfo`(프로필, 커리어)를 실시간으로 노출합니다.
* **자원 최적화**: 컴포넌트 해제 시 미디어 트랙을 정지하고 PeerConnection을 명시적으로 종료하여 리소스 누수를 방지합니다.

---

## 3. 하이브리드 알림 시스템 (SSE & Web Push)

사용자가 앱을 보고 있지 않거나 채팅방 밖에 있을 때 메시지를 놓치지 않도록 이중 알림 구조를 채택합니다.

### **3.1 SSE (Server-Sent Events)**
* **용도**: 웹소켓보다 가벼운 실시간 이벤트 전달 통로 (예: 새로운 채팅방 생성 알림, 읽음 확인 등).
* **연결 관리**: `ConcurrentHashMap`을 사용하여 유저별 `SseEmitter`를 관리하며, 타임아웃 발생 시 안전하게 맵에서 제거하여 자원을 회수합니다.
* **안정성**: 최초 연결 시 503 Service Unavailable 에러를 방지하기 위해 더미 `connect` 이벤트를 발송합니다.

### **3.2 Web Push (VAPID)**
* **용도**: 브라우저가 닫혀 있거나 백그라운드 상태일 때 OS 레벨의 푸시 알림 전송.
* **보안**: VAPID 공인 키 암호화 방식을 사용하여 `p256dh`, `auth` 키를 통해 수신자 기기를 식별합니다.

---

## 4. 미디어 및 데이터 생명주기

### **4.1 파일 첨부 및 유효성 검사**
* **지원 타입**: `IMAGE`(jpeg, png 등), `DOC`(pdf, docx 등).
* **처리 흐름**: 
  1. 클라우드 스토리지 업로드 후 고유 URL 생성.
  2. `ChatAttachments` 엔티티 생성 및 파일 메타데이터(크기, 이름, 타입) 저장.
  3. `ChatMessage`와 연동하여 실시간 전송.

### **4.2 데이터 자동 정리 (Cleanup)**
개인정보 보호와 DB 최적화를 위해 참여자가 없는 데이터를 자동 관리합니다.
* **Soft Leave**: 유저가 방을 나갈 때 해당 참여자 필드(`hostUser` 또는 `guestUser`)만 `null`로 변경하여 기록을 유지합니다.
* **Hard Delete**: 두 사용자 모두 방을 나가 참여 인원이 0명이 되면, `CascadeType.ALL` 설정에 의해 해당 방과 연결된 **모든 메시지 및 첨부파일 데이터가 물리적으로 완전 삭제**됩니다.

---

## 🛠 핵심 로직 흐름도 (Sequence)

1. **Message Send**: Client ➔ `/pub/chat/message`
2. **Subscription Check**: Server (Is Opponent in Room?)
3. **Persistence**: Save Message (with `isRead` flag)
4. **Push/SSE Alert**: If Opponent is Offline ➔ Send Notification
5. **Real-time Delivery**: If Opponent is Online ➔ Send via WebSocket