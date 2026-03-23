# 💬 Poticard Chatting & Notification System
Poticard 서비스의 실시간 소통 및 유저 알림 시스템에 대한 통합 기술 명세입니다.

## 🚀 주요 기능 (Core Features)
* **Real-time Messaging**: WebSocket(STOMP) 기반 실시간 채팅 및 읽음 확인
* **Smart Notification**: 유저 상태(구독 여부)에 따른 Web Push 및 SSE 알림 발송
* **File Management**: 이미지 및 문서 파일 업로드와 채팅 내 미리보기 지원
* **WebRTC Support**: 화상/음성 채팅 연동을 위한 시그널링 엔드포인트 구축

## 📂 시스템 구성
1. **Chat Module**: 채팅방 생성, 메시지 영속화, 참여자 관리
2. **Notification Module**: VAPID 기반 Web Push 및 SSE 구독 관리
3. **Attachment Module**: 클라우드 저장소 연동 및 파일 메타데이터 관리