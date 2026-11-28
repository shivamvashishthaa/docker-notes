# Docker Production Concepts – Healthchecks, depends_on, Restart Policies & Graceful Shutdown

Production mein sirf container start kar dena sufficient nahi hota. Humein ye bhi ensure karna hota hai ki application healthy hai, dependencies ready hain, container failure ke baad recovery ho sakti hai aur shutdown gracefully execute hota hai.

Is section mein Docker ke four important concepts cover karenge:

1. Healthchecks
2. depends_on with Conditions
3. Restart Policies
4. Graceful Shutdown

---

## 1 Healthchecks

### Healthcheck kya hota hai?

Healthcheck Docker ko batata hai ki container ke andar application actually healthy hai ya nahi.

Sirf container ka `Running` hona sufficient nahi hai.

Example:

- Container running hai.
- Spring Boot process running hai.
- Lekin application database connection establish nahi kar paa rahi.
- Orders API requests fail ho rahi hain.

Aise case mein container running hone ke bawajood application unhealthy ho sakti hai.

Docker Healthcheck container ki health ko monitor karne mein help karta hai.

### Dockerfile mein Healthcheck

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
```

**Options explanation:**

| Option | Meaning |
|---|---|
| `--interval=30s` | Har 30 seconds mein healthcheck run hoga |
| `--timeout=5s` | Check ko complete hone ke liye maximum 5 seconds |
| `--start-period=10s` | Application startup ke liye grace period |
| `--retries=3` | Consecutive failures ke baad unhealthy mark hoga |
| `CMD` | Healthcheck command execute karega |

**Important:** Is example mein `curl` container ke andar available hona chahiye aur `/health` endpoint bhi application mein configured hona chahiye.

Spring Boot Actuator use kar rahe ho toh health endpoint commonly `/actuator/health` hota hai, provided Actuator dependency aur endpoint exposure configured ho.

### Docker Compose mein Healthcheck

```yaml
services:
  web:
    image: myapp

    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      start_period: 10s
      retries: 3
```

### Healthcheck Status Inspect Karna

```bash
docker inspect --format='{{.State.Health.Status}}' <container>
```

Possible statuses:

| Status | Meaning |
|---|---|
| `starting` | Startup grace period ya initial checks chal rahe hain |
| `healthy` | Healthcheck successful |
| `unhealthy` | Required consecutive checks fail ho gaye |

All containers:

```bash
docker ps
```

`STATUS` column mein `(healthy)` ya `(unhealthy)` status dikh sakta hai, agar healthcheck configured hai.

### Important Production Insight

Healthcheck fail hone par Docker container ko automatically restart nahi karta.

Healthcheck sirf container ko `unhealthy` mark karta hai.

Restart policy aur healthcheck alag concepts hain. Standard Docker restart policies sirf `unhealthy` status ke basis par container restart nahi karti.

---

## 2 depends_on with Conditions

### depends_on kya hai?

Docker Compose mein `depends_on` services ke startup order aur dependency readiness control karne mein help karta hai.

Simple `depends_on` sirf dependency container ke start hone ka wait karta hai, application ready hone ka nahi.

### Simple depends_on – Short Syntax

```yaml
services:
  web:
    image: myapp
    depends_on:
      - db
```

Iska matlab:

- Pehle `db` service start karne ki koshish hogi.
- Uske baad `web` service start hogi.
- Lekin `db` application ready hone ka wait nahi hoga.

Example:

PostgreSQL container start ho gaya, lekin database abhi connections accept karne ke liye ready nahi hua. Is situation mein Spring Boot application database connection failure face kar sakti hai.

### Long Syntax with Conditions

```yaml
services:
  web:
    image: myapp
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
```

### Available Conditions

| Condition | Meaning |
|---|---|
| `service_started` | Dependency container start ho gaya |
| `service_healthy` | Dependency ka healthcheck pass ho gaya |
| `service_completed_successfully` | Dependency ka one-shot task exit code 0 ke saath complete hua |

### Real Example – Web + Database

```yaml
services:

  db:
    image: mysql:8

    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 3s
      retries: 10

  web:
    build: .

    depends_on:
      db:
        condition: service_healthy
```

Is example mein:

1. MySQL container start hoga.
2. MySQL healthcheck execute hoga.
3. Healthcheck successful hone ke baad `web` service start hogi.

**Important:**

`service_healthy` use karne ke liye dependency par healthcheck define hona zaroori hai.

`depends_on` startup orchestration ke liye hai. Ye guarantee nahi karta ki database application ke poore runtime mein healthy rahega. Application ko runtime database failures bhi handle karne chahiye.

---

## 3 Restart Policies

### Restart Policy kya hoti hai?

Restart policy define karti hai ki container exit hone par Docker usse restart kare ya nahi.

### Docker Run Example

```bash
docker run --restart=always nginx
```

### Docker Compose Example

```yaml
services:
  web:
    image: nginx
    restart: unless-stopped
```

### Restart Policies

| Policy | Meaning |
|---|---|
| `no` | Container automatically restart nahi hoga; default policy |
| `always` | Container exit hone par restart hoga; daemon restart par bhi |
| `on-failure[:max]` | Non-zero exit code par restart; optional retry limit |
| `unless-stopped` | `always` jaisa, lekin manually stopped container daemon restart ke baad bhi stopped rahega |

### Examples

**Maximum 5 retries:**

```yaml
restart: on-failure:5
```

**Unless stopped:**

```yaml
restart: unless-stopped
```

**Always restart:**

```yaml
restart: always
```

### Restart Policy Behaviour

| Situation | `always` | `unless-stopped` |
|---|---|---|
| Application crashes | Restart | Restart |
| Docker daemon restarts | Restart | Restart, unless manually stopped |
| Container manually stopped | Stop rahega until manually started or daemon restarts | Stop rahega |

### Production Best Practices

- Long-running application services ke liye `unless-stopped` ya `always` use case ke according choose kar sakte hain.
- One-shot jobs ke liye `on-failure` useful ho sakta hai.
- Restart policy application bug ko fix nahi karti.
- Repeated restarts ke root cause ko logs aur metrics se investigate karna chahiye.

**Important:** Healthcheck unhealthy hone se standard Docker restart policy automatically trigger nahi hoti.

---

## 4 Graceful Shutdown

### Graceful Shutdown kya hota hai?

Container stop karte waqt process ko abruptly kill karne ke bajaye cleanup aur shutdown ke liye sufficient time dena Graceful Shutdown kehlata hai.

Application ko ye opportunity milni chahiye:

- Ongoing requests complete karne ki.
- New requests accept karna band karne ki.
- Database connections release karne ki.
- Resources cleanup karne ki.
- Logs aur pending operations flush karne ki.

### Docker ka Default Stop Behaviour

```bash
docker stop <container>
```

Default Linux Docker behaviour mein:

1. Docker container ke main process (PID 1) ko `SIGTERM` bhejta hai.
2. Default grace period generally 10 seconds hota hai.
3. Agar process grace period ke andar exit nahi karta, toh Docker `SIGKILL` bhejta hai.

### Grace Period Change Karna

```bash
docker stop --time=30 <container>
```

`--time=30` ka matlab maximum 30 seconds wait karna before force kill.

### Dockerfile mein STOPSIGNAL

```dockerfile
STOPSIGNAL SIGTERM
```

Ye specify karta hai ki container stop karte waqt kaunsa signal send kiya jayega.

### Docker Compose mein Graceful Shutdown

```yaml
services:
  web:
    image: myapp
    stop_grace_period: 30s
    stop_signal: SIGTERM
```

| Property | Meaning |
|---|---|
| `stop_grace_period` | Process ko graceful shutdown ke liye maximum time |
| `stop_signal` | Stop karte waqt send hone wala signal |

### Application Side Signal Handling – Node.js Example

```javascript
process.on('SIGTERM', () => {
  console.log('SIGTERM received, shutting down gracefully...');

  server.close(() => {
    db.close();
    process.exit(0);
  });
});
```

Is example mein application `SIGTERM` receive hone par server close karti hai aur database cleanup ke baad exit karti hai.

### Java Spring Boot Perspective

MiniOrder Spring Boot application mein graceful shutdown enable karne ke liye:

```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s
```

**Meaning:**

- `server.shutdown: graceful` – Spring Boot server shutdown ke time graceful behaviour use karega.
- `timeout-per-shutdown-phase: 25s` – Spring lifecycle shutdown phase ko complete hone ke liye 25 seconds tak wait karne ki configuration.

Docker Compose mein corresponding grace period:

```yaml
services:
  miniorder:
    build: .
    stop_grace_period: 30s
    stop_signal: SIGTERM
```

Grace period ko application ke shutdown timeout aur maximum expected request duration ke according configure karna chahiye.

---

## 5 PID 1, Init Process & Signal Handling

Container ke andar PID 1 special process hota hai.

Docker stop ke time signal container ke main process ko bheja jata hai.

Agar shell process PID 1 par hai aur actual application uske child process ke roop mein chal rahi hai, toh signal forwarding aur child process cleanup problematic ho sakta hai.

### Best Practice – Exec Form

Shell form:

```dockerfile
CMD npm start
```

Exec form:

```dockerfile
CMD ["node", "server.js"]
```

Exec form prefer karna chahiye, kyunki ismein application directly container ka main process ban sakti hai.

### Init Process – Tini

Process management ke liye `tini` jaise lightweight init process ka use kar sakte hain.

Dockerfile example:

```dockerfile
ENTRYPOINT ["tini", "--"]
CMD ["node", "server.js"]
```

Alternative:

```bash
docker run --init nginx
```

`--init` container ke andar lightweight init process provide karta hai.

Ye signals aur orphaned child processes handle karne mein help karta hai.

### Graceful Shutdown Best Practices

1. PID 1 par proper application process ya init process use karo.
2. Exec form prefer karo.
3. Application mein `SIGTERM` handling properly implement karo.
4. Database connections aur other resources release karo.
5. Grace period application ke shutdown requirements ke according rakho.
6. Normal shutdown ke liye `docker kill` avoid karo.

`docker kill` default behaviour mein `SIGKILL` bhejta hai, isliye application ko graceful cleanup ka opportunity nahi milta.

---

## 6 Graceful Shutdown – Complete Flow

```text
       docker stop
            |
            v
        SIGTERM
            |
            v
    Application receives signal
            |
            v
     Stop accepting new requests
            |
            v
     Complete ongoing requests
            |
            v
     Close DB connections
            |
            v
        Exit 0
```

Agar configured grace period ke andar application shutdown complete nahi karti:

```text
       Grace Period Expired
                |
                v
             SIGKILL
                |
                v
        Forceful termination
```

---

## 7 Interview Quick Revision

| Concept | Important Point |
|---|---|
| Healthcheck | Container application health track karta hai |
| `healthy` | Healthcheck successful |
| `unhealthy` | Required consecutive healthchecks fail |
| `depends_on` | Service startup dependency control |
| `service_healthy` | Dependency healthcheck pass hone ka wait |
| `service_completed_successfully` | One-shot task successful completion |
| Restart Policy | Container exit ke baad restart behaviour |
| `unless-stopped` | Manually stopped container stopped hi rahega |
| Graceful Shutdown | Application ko cleanup ke liye time dena |
| `SIGTERM` | Graceful termination request |
| `SIGKILL` | Forceful termination |
| PID 1 | Container ka main process |

**Golden Rule:** Production-ready container sirf running nahi hona chahiye; uski health monitor honi chahiye, dependencies properly handle honi chahiye, failures ke liye recovery strategy honi chahiye aur shutdown graceful hona chahiye.
