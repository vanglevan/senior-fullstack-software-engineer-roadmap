# Day 45 — Realtime: WebSocket & Server-Sent Events

## 🎯 Mục tiêu hôm nay

- Phân biệt WebSocket vs SSE vs Long Polling — chọn đúng tool
- Implement WebSocket với Spring Boot 4 (STOMP) cho TaskFlow notifications
- Implement SSE cho activity feed (đơn giản hơn)
- Auth WebSocket (JWT trong handshake)
- Frontend Angular: connect, reconnect logic, signals integration
- Scaling considerations: sticky session, Redis pub/sub

**Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (60 min)

### Khi nào dùng cái gì?

| Tech | Direction | Protocol | Khi nào |
|---|---|---|---|
| **WebSocket** | Bi-directional | TCP (ws://, wss://) | Chat, collaborative editing, game |
| **SSE** | Server → Client | HTTP/1.1 + HTTP/2 | Notifications, dashboards, log tail, AI streaming |
| **Long Polling** | Server → Client | HTTP | Fallback khi proxy không hỗ trợ WS/SSE |
| **HTTP/2 push** | DEPRECATED | — | Không dùng nữa |

**Rule of thumb**:
- Cần client gửi event lên server liên tục → **WebSocket**
- Server push một chiều → **SSE** (đơn giản, dùng HTTP, retry built-in)
- Hỗ trợ env hạn chế → **Long Polling**

### STOMP frame protocol (over WS)

```
SEND
destination:/app/chat
content-type:application/json

{"text":"hello"}
^@
```

Spring Boot dùng STOMP để có pub/sub semantics: `/topic/...` (broadcast), `/queue/...` (point-to-point), `/app/...` (server-side handling).

---

## 🧪 Code-along Backend (Spring Boot 4) — 90 min

### 1. WebSocket config

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws")
            .setAllowedOriginPatterns("https://app.taskflow.com", "http://localhost:4200")
            .withSockJS(); // fallback nếu không có WS support
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic", "/queue");
        config.setApplicationDestinationPrefixes("/app");
        config.setUserDestinationPrefix("/user");
    }
}
```

**Production scaling**: thay `enableSimpleBroker` bằng `enableStompBrokerRelay` trỏ tới RabbitMQ/ActiveMQ để multiple Spring instances share state.

### 2. JWT auth trong WS handshake

```java
@Component
@RequiredArgsConstructor
public class JwtChannelInterceptor implements ChannelInterceptor {

    private final JwtService jwt;

    @Override
    public Message<?> preSend(Message<?> message, MessageChannel channel) {
        var accessor = StompHeaderAccessor.wrap(message);
        if (StompCommand.CONNECT.equals(accessor.getCommand())) {
            String token = accessor.getFirstNativeHeader("Authorization");
            if (token != null && token.startsWith("Bearer ")) {
                var claims = jwt.parse(token.substring(7));
                accessor.setUser(new UsernamePasswordAuthenticationToken(
                    claims.getSubject(), null,
                    ((List<String>) claims.get("roles")).stream()
                        .map(SimpleGrantedAuthority::new).toList()
                ));
            } else {
                throw new MessagingException("Missing JWT");
            }
        }
        return message;
    }
}

// Register vào config:
@Override
public void configureClientInboundChannel(ChannelRegistration registration) {
    registration.interceptors(jwtChannelInterceptor);
}
```

### 3. Notification controller

```java
@Controller
@RequiredArgsConstructor
public class NotificationController {

    private final SimpMessagingTemplate messaging;

    // Server-initiated push
    public void notifyUser(UUID userId, NotificationDto dto) {
        messaging.convertAndSendToUser(
            userId.toString(),
            "/queue/notifications",
            dto
        );
    }

    public void broadcastProjectEvent(UUID projectId, ProjectEventDto dto) {
        messaging.convertAndSend("/topic/projects/" + projectId, dto);
    }

    // Client-initiated message (chat-like)
    @MessageMapping("/chat/{projectId}")
    @SendTo("/topic/chat/{projectId}")
    public ChatMessage chat(@DestinationVariable UUID projectId,
                            ChatMessage msg,
                            Principal principal) {
        msg.setSender(principal.getName());
        msg.setTimestamp(Instant.now());
        return msg;
    }
}
```

### 4. Tích hợp với business logic (event-driven)

```java
@Service
@RequiredArgsConstructor
public class TaskService {
    private final ApplicationEventPublisher events;

    public Task createTask(CreateTaskRequest req, UUID userId) {
        var task = ...; // save
        events.publishEvent(new TaskCreatedEvent(task, userId));
        return task;
    }
}

@Component
@RequiredArgsConstructor
public class TaskWsListener {
    private final NotificationController notifications;

    @EventListener
    @Async
    public void onTaskCreated(TaskCreatedEvent event) {
        var dto = new NotificationDto("TASK_CREATED", event.task().getTitle());
        notifications.notifyUser(event.assigneeId(), dto);
        notifications.broadcastProjectEvent(event.task().getProjectId(),
            new ProjectEventDto("TASK_ADDED", event.task().getId()));
    }
}
```

### 5. SSE alternative (đơn giản hơn nếu chỉ cần server→client)

```java
@RestController
@RequestMapping("/api/stream")
@RequiredArgsConstructor
public class SseController {

    private final Map<UUID, Sinks.Many<ServerSentEvent<Object>>> sinks = new ConcurrentHashMap<>();

    @GetMapping(value = "/notifications", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<Object>> stream(@AuthenticationPrincipal Jwt jwt) {
        UUID userId = UUID.fromString(jwt.getSubject());
        var sink = sinks.computeIfAbsent(userId,
            k -> Sinks.many().multicast().onBackpressureBuffer());

        return sink.asFlux()
            .doOnCancel(() -> sinks.remove(userId))
            .mergeWith(Flux.interval(Duration.ofSeconds(30))
                .map(i -> ServerSentEvent.<Object>builder().comment("keepalive").build()));
    }

    public void push(UUID userId, Object data) {
        var sink = sinks.get(userId);
        if (sink != null) {
            sink.tryEmitNext(ServerSentEvent.<Object>builder()
                .id(UUID.randomUUID().toString())
                .event("notification").data(data).build());
        }
    }
}
```

> ⚠️ Single-instance pattern. Production multi-node → cần Redis pub/sub bridge.

---

## 🧪 Code-along Frontend (Angular 21) — 60 min

### WebSocket service với reconnect logic

```typescript
@Injectable({ providedIn: 'root' })
export class RealtimeService {
  private auth = inject(AuthService);
  private client?: Client;

  private _connected = signal(false);
  private _notifications = signal<Notification[]>([]);

  readonly connected = this._connected.asReadonly();
  readonly notifications = this._notifications.asReadonly();

  connect() {
    this.client = new Client({
      brokerURL: 'wss://api.taskflow.com/ws',
      connectHeaders: {
        Authorization: `Bearer ${this.auth.accessToken()}`
      },
      reconnectDelay: 5000,
      heartbeatIncoming: 10000,
      heartbeatOutgoing: 10000,
      onConnect: () => {
        this._connected.set(true);
        this.subscribeUserChannel();
      },
      onDisconnect: () => this._connected.set(false),
      onStompError: f => console.error('Broker error', f.headers['message'])
    });
    this.client.activate();
  }

  private subscribeUserChannel() {
    this.client?.subscribe('/user/queue/notifications', (msg) => {
      const dto: Notification = JSON.parse(msg.body);
      this._notifications.update(list => [dto, ...list].slice(0, 50));
    });
  }

  subscribeProject(projectId: string, handler: (event: ProjectEvent) => void) {
    return this.client?.subscribe(`/topic/projects/${projectId}`, msg =>
      handler(JSON.parse(msg.body))
    );
  }

  send(destination: string, body: any) {
    this.client?.publish({ destination, body: JSON.stringify(body) });
  }

  disconnect() {
    this.client?.deactivate();
  }
}
```

### SSE client (native, simpler)

```typescript
@Injectable({ providedIn: 'root' })
export class SseService {
  private auth = inject(AuthService);
  private es?: EventSource;
  private _events = signal<NotificationDto[]>([]);
  readonly events = this._events.asReadonly();

  connect() {
    // EventSource KHÔNG support custom headers → pass token qua query (dùng ngắn hạn)
    const url = `/api/stream/notifications?token=${this.auth.accessToken()}`;
    this.es = new EventSource(url);

    this.es.addEventListener('notification', (e: MessageEvent) => {
      this._events.update(list => [JSON.parse(e.data), ...list]);
    });

    this.es.onerror = () => {
      // EventSource tự reconnect mặc định (nếu close non-fatal)
      console.warn('SSE error, browser sẽ tự retry');
    };
  }

  disconnect() { this.es?.close(); }
}
```

> 💡 Trick: Nếu SSE token qua query không an toàn (logging) → dùng cookie httpOnly hoặc proxy nginx thêm Authorization header.

---

## 🟢 Bài tập cơ bản (45 min)

1. **Notification** khi task được assign cho user → push WS → toast hiện ở browser của user đó.
2. Reload tab → verify reconnect tự động (stomp client `reconnectDelay`).
3. **SSE chat tail**: server gửi log line mỗi 1s → FE hiển thị scrolling, autoscroll khi user ở đáy.

## 🟡 Bài tập trung bình (75 min)

**Collaborative cursor**:
- Multiple users đang xem cùng `/projects/{id}/board`
- Mỗi user gửi tọa độ chuột qua `/app/cursor/{projectId}` mỗi 50ms (throttle)
- Server broadcast lên `/topic/cursors/{projectId}`
- FE render avatar nhỏ tại tọa độ của user khác

**Throttle ở FE**:
```typescript
fromEvent<MouseEvent>(canvas, 'mousemove').pipe(
  throttleTime(50),
  map(e => ({ x: e.clientX, y: e.clientY }))
).subscribe(pos => realtime.send('/app/cursor/' + projectId, pos));
```

## 🔴 Bài tập nâng cao (90 min)

**Multi-instance scaling với Redis pub/sub**:
- 2 Spring Boot instances chạy load-balanced
- Khi instance A nhận task event → publish lên Redis channel `events`
- Cả A và B subscribe channel → đẩy ra WS clients đang connect tới mỗi instance
- Verify với `docker compose up --scale api=2` + nginx WS sticky session

```java
@Configuration
class RedisPubSubConfig {
    @Bean
    RedisMessageListenerContainer container(RedisConnectionFactory factory,
                                            MessageListener listener) {
        var c = new RedisMessageListenerContainer();
        c.setConnectionFactory(factory);
        c.addMessageListener(listener, new ChannelTopic("events"));
        return c;
    }
}
```

---

## 🤖 AI Pair Programming Task (mandatory)

**Prompt**:
> "Implement chat feature E2E cho TaskFlow:
> - BE: WebSocket endpoint `/app/chat/{projectId}`, lưu chat history vào Postgres
> - FE: Chat component với signal-based state, realtime update, optimistic UI
> - Test: Playwright open 2 browser contexts (user A, B), A gửi message → B nhận trong < 1s
>
> Bắt đầu bằng plan trước khi code (plan-first prompt). Constraint: tổng < 500 LOC."

---

## ✅ Self-check

- [ ] Phân biệt khi nào dùng WS, SSE, polling
- [ ] Hiểu STOMP destinations (`/app`, `/topic`, `/queue`, `/user`)
- [ ] Auth WebSocket qua JWT đúng cách (không qua URL params trừ khi bắt buộc)
- [ ] Frontend reconnect tự động + UI báo trạng thái connection
- [ ] Hiểu rằng single-instance broker không scale ngang

## 📎 References

- [Spring WebSocket STOMP Docs](https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html)
- [SSE MDN](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [HTML Living Standard — EventSource](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [@stomp/stompjs (TypeScript client)](https://stomp-js.github.io/api-docs/latest/)

## 📝 Daily journal

> Realtime feature thêm complexity lớn (state sync, race condition, reconnection). List 3 bug subtle dễ gặp khi triển khai realtime (hint: duplicate event, ordering, lost reconnection state).
