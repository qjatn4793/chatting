# chatting

<p align="center">
  <img src="docs/banner.png" alt="Chatting App Banner" width="700"/>
</p>

1:1·그룹 채팅, 친구 요청, 파일 전송, 방 안의 AI 에이전트까지 붙인 실시간 채팅 서비스입니다.
메시지를 DB에 저장한 뒤 RabbitMQ를 거쳐 WebSocket으로 퍼뜨리는 구조를 직접 만들어 보려고 시작했습니다.

- 기간: 2024.12 – 2025.10 (개인 프로젝트)
- 백엔드: Java 17, Spring Boot 3.5, Spring Security(JWT), Spring WebSocket(STOMP), Spring AMQP, Spring Data JPA, MySQL 8, Redis
- 프론트엔드: React 18, TypeScript, Vite, STOMP.js + SockJS
- 인프라: Docker Compose (MySQL, RabbitMQ, Redis, 백엔드, 프론트엔드)

---

## 메시지가 전달되는 경로

```mermaid
sequenceDiagram
    actor U as 보낸 사람
    participant API as RoomsController
    participant DB as MySQL
    participant MQ as RabbitMQ
    participant BR as ChatEventBridge
    participant WS as STOMP(simple broker)
    actor M as 같은 방 멤버

    U->>API: POST /api/rooms/{roomId}/send
    API->>DB: chat_messages 저장 (messageId는 서버가 UUID로 생성)
    API-->>U: 저장된 메시지 응답
    API->>MQ: chatExchange / chat.message.room.{roomId} (비동기)
    MQ->>BR: chat.ws-bridge 큐 소비
    BR->>WS: /topic/rooms/{roomId} 브로드캐스트
    BR->>DB: 보낸 사람 제외 unread_count +1
    BR->>WS: /topic/chat-notify/{userId} 개인 알림
    WS-->>M: 메시지·알림 수신
```

- 저장이 끝난 뒤 발행합니다. 저장 트랜잭션(`MessageService.createUserMessage`)이 끝나고 나서 컨트롤러가 브로커로 보내므로, 롤백된 메시지가 전송되는 일은 없습니다.
- 브로커 발행은 별도 스레드풀(`chatExecutor`)에서 처리해 전송 API 응답을 막지 않습니다.
- 안 읽은 수는 방 멤버 행의 `unread_count`를 UPDATE 한 번으로 올리고, 방에 들어가면 0으로 돌립니다. (`ChatRoomMemberRepository.bumpUnread`, `resetUnread`)

## 기능

| 기능 | 구현 위치 |
|---|---|
| 회원가입(프로필 이미지 포함)·로그인, JWT 인증 | `AuthController`, `JWTAuthenticationFilter`, STOMP 연결 시 `JwtStompInterceptor` |
| 1:1·그룹 방 생성, 초대, 식별자로 DM 열기 | `RoomsController` |
| 메시지 기록 조회 (커서 기반, 최대 200건) | `MessageService.history` |
| 방 목록의 최신 메시지를 한 번에 조회 | `GET /api/rooms/last-messages` |
| 안 읽은 메시지 수·알림 | `RoomReadController`, `UnreadQueryController`, `ChatEventBridge` |
| 친구 요청·수락·거절·취소 | `FriendController` (요청 도착은 `/topic/friend-requests/{userId}`로 실시간 알림) |
| 이미지·파일 업로드 (로컬 저장소, 크기 제한) | `FileController`, `LocalStorageService` |
| 방에 AI 에이전트 초대, `@ai` 멘션 시 응답 | `RoomAiInviteController`, `AiChatService`, `OpenAIClient` |
| AI 호출 제한 (방·에이전트별 2.5초 간격, 하루 200회) | `AiUsageLimiter` (메모리 기반) |
| 프론트 WebSocket 재연결 | `chatting-front-vite/src/lib/ws.ts` |

## DB

<p align="center">
  <img src="docs/erd.png" alt="Database ERD" width="700"/>
</p>

```java
// ChatMessage: 방별 최신순 조회와 messageId 단건 조회용
@Index(name = "ix_chat_messages_room_created", columnList = "room_id, created_at")
@Index(name = "ix_chat_messages_message_id", columnList = "message_id", unique = true)

// ChatRoomMember: 같은 사용자가 같은 방에 두 번 들어가지 않도록
@UniqueConstraint(name = "uk_room_user", columnNames = {"room_id", "user_id"})
```

## 직접 확인한 문제 (아직 고치지 않음)

| 문제 | 위치 | 영향 |
|---|---|---|
| 서버를 2대 이상 띄우면 메시지가 일부 사용자에게만 감 | `RabbitConfig`, `WebSocketConfig` | WebSocket은 서버 메모리 안의 simple broker를 쓰고, RabbitMQ 큐 `chat.ws-bridge`는 서버들이 나눠 소비합니다. 메시지를 받은 서버에 붙은 사용자만 받게 됩니다. 서버별 큐(fanout)나 STOMP broker relay로 바꿔야 합니다. |
| 같은 메시지가 다시 소비되면 안 읽은 수가 또 오름 | `ChatEventBridge.onMessage` | 처리한 messageId를 기록하지 않아 재전달 시 `unread_count`가 두 번 오릅니다. |
| 같은 전송 요청이 두 번 오면 메시지가 두 개 저장됨 | `RoomsController.send` | messageId를 서버에서 새로 만들기 때문에, 클라이언트 재시도를 구분할 키가 없습니다. |
| AI 에이전트별 병렬 응답이 실제로는 순차 실행 | `AiChatService.respondWithAgent` | 같은 클래스 안에서 `@Async` 메서드를 호출해 프록시를 거치지 않습니다. |
| 단일 세션 검사가 동작하지 않음 | `JWTAuthenticationFilter`, `RedisSessionStore` | 검사 코드는 있지만 로그인 시 `sid`를 발급·저장하지 않습니다. |
| 테스트 없음 | - | 기본 생성 테스트만 있습니다. 위 문제들을 재현하는 테스트부터 붙일 계획입니다. |

## 실행

```bash
# 전체 (MySQL, RabbitMQ, Redis, 백엔드, 프론트엔드)
docker compose up -d
# 프론트엔드 http://localhost:5173, 백엔드 http://localhost:8080
# RabbitMQ 관리 화면 http://localhost:25672

# 백엔드만 로컬에서
cd chatting-back
./gradlew bootRun

# 프론트엔드만 로컬에서
cd chatting-front-vite
npm install
npm run dev
```

- AI 에이전트를 쓰려면 `OPENAI_API_KEY` 환경 변수가 필요합니다. 없으면 AI 응답만 동작하지 않습니다.

## 화면

| 로그인 | 친구 목록 |
|---|---|
| <img src="docs/screenshot-login.png" alt="Login Page" width="100%"/> | <img src="docs/screenshot-friends.png" alt="Friends Page" width="100%"/> |

| 채팅 목록 | 채팅방 |
|---|---|
| <img src="docs/screenshot-chat.png" alt="Chat List" width="100%"/> | <img src="docs/screenshot-chatRoom.png" alt="Chat Room" width="100%"/> |
