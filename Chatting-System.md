# 🏗 Chatting System Specification

## 1. 실시간 메시징 아키텍처
* **Protocol**: STOMP over WebSocket
* **Pub/Sub**: `SimpMessagingTemplate`을 사용하여 특정 방(`/sub/chat/room/{idx}`)을 구독 중인 유저에게 메시지 전달

## 2. 메시지 읽음 처리 (Read Receipt)
* **발송 시점**: 상대방이 `/sub` 채널을 구독 중이면 `isRead = true`로 저장, 아닐 경우 `false`로 저장 후 알림 발송.
* **갱신 시점**: 유저가 대화 내역 조회 시 본인에게 온 미확인 메시지를 일괄 업데이트하고, 상대방에게 `READ_RECEIPT` 이벤트를 전송하여 실시간으로 UI를 갱신합니다.

## 3. 채팅방 생명주기
* **Soft Leave**: 유저가 퇴장 시 `hostUser` 또는 `guestUser` 필드를 `null`로 변경.
* **Hard Delete**: 참여자가 모두 퇴장하여 두 필드가 모두 `null`이 되면 해당 방과 모든 `ChatMessage`, `ChatAttachments`를 물리적으로 삭제(Cascade)합니다.