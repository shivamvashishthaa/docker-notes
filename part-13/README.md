# 36. Docker Health Checks & Recovery

Production environment mein container ka `Running` hona aur application ka healthy hona dono alag cheezein hain.

Example:

MiniOrder ka Docker container start ho gaya, lekin Spring Boot application PostgreSQL se connect nahi kar paa rahi.

Container status:

```text
Up 10 minutes
```

Lekin API requests fail ho rahi hain.

Yahan Docker Health Check help karta hai.

**Health Check** periodically verify karta hai ki container ke andar application expected tarike se respond kar rahi hai ya nahi.

## 1. Docker Health Check Kya Hota Hai?

Docker Health Check ek mechanism hai jo container ke andar periodically health-check command execute karta hai.

Iska purpose application ki actual health verify karna hai, sirf container process running check karna nahi.

Example:

```text
Container State: running
Health Status: unhealthy
```

Matlab:

- Container ka main process abhi running hai.
- Lekin configured health-check command repeatedly fail ho rahi hai.
- Application expected tarike se respond nahi kar rahi ho sakti.

![image](../images/2.jpeg)

## 2. Docker Ke Health Status

Docker mein 3 important health statuses hote hain:

| Status | Meaning |
|---|---|
| `starting` | Health check initial startup stage mein hai |
| `healthy` | Health check successful hai |
| `unhealthy` | Required consecutive health checks fail ho chuke hain |

### Important Difference

Container state aur health status alag properties hain.

Example:

```text
Container State: running
Health Status: unhealthy
```

Iska matlab container process running hai, lekin application health check pass nahi kar rahi.

Health status tabhi available hota hai jab container ke liye HEALTHCHECK configured ho.

## 3. Dockerfile Mein HEALTHCHECK

Suppose MiniOrder Spring Boot application port `8080` par run karti hai.

Dockerfile:

```dockerfile
# Container ke andar health check configure karo.
HEALTHCHECK \
    --interval=30s \
    --timeout=5s \
    --start-period=60s \
    --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || exit 1
```

### Command Breakdown

| Option | Meaning |
|---|---|
| `--interval=30s` | Normally har 30 seconds mein check |
| `--timeout=5s` | Check 5 seconds mein complete nahi hua toh failure |
| `--start-period=60s` | Startup ke liye grace period |
| `--retries=3` | 3 consecutive failures ke baad unhealthy |
| `CMD` | Health-check command execute karna |

### Health Check Kaise Work Karta Hai?

```text
Docker Container
       |
       v
Health Check Execute
       |
       v
Spring Boot Actuator
       |
       v
/actuator/health
       |
       v
HTTP Response
       |
       +------ Success ------> HEALTHY
       |
       +------ Failure ------> Retry
                                  |
                                  v
                         Consecutive Failures
                                  |
                                  v
                              UNHEALTHY
```

Yahan Spring Boot Actuator ka health endpoint use ho raha hai.

### Important Requirements

1. Spring Boot project mein Actuator dependency configured honi chahiye.
2. `/actuator/health` endpoint application mein available hona chahiye.
3. Container image mein `curl` installed hona chahiye.
4. Health endpoint ko correct health information return karni chahiye.
5. Health endpoint ki security configuration bhi verify karni chahiye.

**Important:** Agar `curl` container image mein available nahi hai, toh health check fail ho sakta hai, chahe application healthy ho. Isliye image ke available tools ke according suitable command choose karo.

### Spring Boot Actuator Dependency

Maven project mein:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Example configuration:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health

  endpoint:
    health:
      probes:
        enabled: true
```

Production mein Actuator endpoints ko security ke saath expose karna chahiye. Sabhi management endpoints public expose karna recommended nahi hai.

## 4. Docker Compose Mein Health Check

Compose file mein bhi health check define kar sakte hain.

```yaml
services:
  miniorder-api:
    image: miniorder:1.0

    # Application health check.
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 60s
```

Is configuration mein:

- `test`: Health-check command.
- `interval`: Check ke beech ka interval.
- `timeout`: Maximum execution time.
- `retries`: Consecutive failures ki limit.
- `start_period`: Startup grace period.

Compose health check aur Dockerfile HEALTHCHECK dono use kiye ja sakte hain. Compose configuration image mein defined health check ko override kar sakti hai.

### Health Status Verify Karna

```bash
docker ps
```

Detailed health status:

```bash
docker inspect miniorder-api \
  --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}no-healthcheck{{end}}'
```

Health-check history:

```bash
docker inspect miniorder-api \
  --format '{{json .State.Health.Log}}'
```

Isse recent health-check attempts aur unke results investigate kar sakte hain.

## 5. Restart Policies

Ab maan lo application crash ho gayi.

Docker ko batana padega ki container ko dobara start karna hai ya nahi.

Iske liye Restart Policies hoti hain.

| Policy | Behaviour |
|---|---|
| `no` | Automatically restart nahi karega |
| `on-failure` | Non-zero exit par restart |
| `always` | Container exit hone par restart |
| `unless-stopped` | Explicitly stopped na kiya ho toh restart |

### Example

```bash
docker run -d \
  --name miniorder-api \
  --restart unless-stopped \
  miniorder:1.0
```

### Command Breakdown

| Part | Meaning |
|---|---|
| `docker run` | Container create aur start karna |
| `-d` | Background mode |
| `--name` | Container ka naam |
| `--restart unless-stopped` | Restart policy configure karna |
| `miniorder:1.0` | Image name aur tag |

Production mein `unless-stopped` useful ho sakta hai, especially server reboot ke baad container automatically start karne ke liye.

### Existing Container Ki Restart Policy Check

```bash
docker inspect miniorder-api \
  --format '{{.HostConfig.RestartPolicy.Name}}'
```

Restart policy update karne ke liye:

```bash
docker update --restart unless-stopped miniorder-api
```

Ye existing container ki restart policy update karta hai; container recreate karne ki zaroorat nahi hoti.

## 6. Health Check vs Restart Policy

Ye difference bahut important hai.

| Health Check | Restart Policy |
|---|---|
| Application healthy hai ya nahi check karta hai | Container process exit hone par restart behaviour decide karta hai |
| `starting`, `healthy`, `unhealthy` status deta hai | Restart behaviour control karta hai |
| Periodically command execute karta hai | Container exit events par react karta hai |
| Unhealthy hone par automatically restart nahi karta | Unhealthy status alone restart trigger nahi karta |

### Senior Engineer Insight

Agar container `unhealthy` ho gaya, toh Docker ki normal restart policy usse automatically restart nahi karegi.

Example:

```text
Container State: Running
Health Status: Unhealthy
Restart Policy: Unless-stopped
```

Is situation mein container unhealthy hi reh sakta hai.

Recovery ke liye following options ho sakte hain:

- Application-level retry aur connection recovery.
- External monitoring aur recovery automation.
- Container orchestrator jaise Kubernetes.
- Root cause fix karna.

**Important:** Unhealthy container ko automatically restart karne ke liye custom automation banayi ja sakti hai, lekin bina root cause samjhe restart loop create karna production mein risky hai.

## 7. Readiness, Liveness Aur Startup Probes

Ye concepts Kubernetes mein aur important ho jaate hain.

### A. Liveness Probe

Question:

Application zinda hai aur kaam kar sakti hai?

Agar liveness probe repeatedly fail hoti hai, toh Kubernetes container restart kar sakta hai.

Example:

```text
MiniOrder Application
        |
        v
Liveness Check
        |
        v
Application Responding?
        |
        +---- Yes ----> Continue
        |
        +---- No -----> Restart Container
```

### B. Readiness Probe

Question:

Application request receive karne ke liye ready hai?

Agar readiness probe fail hoti hai:

- Kubernetes application ko ready nahi maanta.
- Kubernetes Service ke through us Pod ko normal traffic dena band kar deta hai.
- Container necessarily restart nahi hota.

Example: Application running hai, lekin database connection pool abhi initialize nahi hua.

### C. Startup Probe

Question:

Application ko startup complete karne ke liye sufficient time mila hai?

Example:

MiniOrder application start hone mein 45 seconds leti hai.

Startup probe ensure karti hai ki Kubernetes application ko early startup failure samajhkar liveness check ki wajah se prematurely restart na kare.

### Comparison

| Probe | Purpose | Failure Behaviour |
|---|---|---|
| Startup | Startup complete hua ya nahi | Startup probe failure threshold exceed hone par container restart |
| Liveness | Application alive hai ya nahi | Failure threshold exceed hone par container restart |
| Readiness | Application traffic receive karne ke liye ready hai ya nahi | Pod Service traffic ke liye unavailable ho jata hai |

**Important:** Docker HEALTHCHECK aur Kubernetes probes same feature nahi hain. Kubernetes apne orchestration-level probes aur recovery mechanisms provide karta hai.

## 8. Production Failure Scenario

Suppose:

- Black server restart hua.
- Docker container automatically start ho gaya.
- Spring Boot application PostgreSQL unavailable hone ki wajah se healthy nahi hai.

### Investigation

**Step 1 – Container Status**

```bash
docker ps -a
```

Container running hai ya stopped, check karo.

**Step 2 – Health Status**

```bash
docker inspect miniorder-api \
  --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}no-healthcheck{{end}}'
```

Check karo application healthy hai ya unhealthy.

**Step 3 – Application Logs**

```bash
docker logs --tail 100 miniorder-api
```

Startup errors aur database connection failures investigate karo.

**Step 4 – PostgreSQL Container**

```bash
docker ps -a
```

PostgreSQL container ka status check karo.

**Step 5 – PostgreSQL Logs**

```bash
docker logs --tail 100 miniorder-db
```

Database startup aur connection errors inspect karo.

**Step 6 – Network Connectivity**

Application aur PostgreSQL containers same Docker network par hain ya nahi, verify karo.

```bash
docker inspect miniorder-api \
  --format '{{json .NetworkSettings.Networks}}'
```

```bash
docker inspect miniorder-db \
  --format '{{json .NetworkSettings.Networks}}'
```

Dono containers ke network names compare karo.

**Step 7 – Root Cause Fix Aur Recovery Verification**

- PostgreSQL availability restore karo.
- Database connectivity verify karo.
- Application connection recovery check karo.
- Health status dobara inspect karo.
- Actual API endpoint se request test karo.

### Important Production Learning

Restart policy database dependency ko magically solve nahi karti.

Application mein proper retry, timeout aur connection recovery strategy bhi honi chahiye.

Agar application startup ke time database unavailable hone par exit kar jaati hai, toh restart policy recovery mein help kar sakti hai. Lekin agar application running rehti hai aur database connection fail hota rehta hai, toh restart policy alone help nahi karegi.

## 9. Important Production Practices

- Health endpoint lightweight aur reliable rakho.
- Startup ke liye appropriate grace period configure karo.
- Health-check command container image mein available hona chahiye.
- Readiness aur liveness ke objectives alag rakho.
- Restart policies ko application recovery strategy ke saath use karo.
- Database connectivity failures ke liye retry aur timeout configure karo.
- Recovery ke baad actual API request se application verify karo.
- Unnecessary restart loops avoid karo.
- Health status ko monitoring aur alerting system se correlate karo.

---

## Quick Revision

| Concept | Important Point |
|---|---|
| Docker Health Check | Application health periodically verify karta hai |
| `starting` | Initial health-check phase |
| `healthy` | Health check successful |
| `unhealthy` | Consecutive health checks fail |
| Restart Policy | Container exit hone par restart behaviour |
| Liveness Probe | Application alive hai ya nahi |
| Readiness Probe | Application traffic receive karne ke liye ready hai ya nahi |
| Startup Probe | Application startup complete hone ka wait |
| Recovery | Root cause fix karke service restore karna |

**Golden Rule:** Container ka `Running` hona application health prove nahi karta. Health check, restart policy aur application-level recovery ko alag-alag samjho aur production mein ek coordinated recovery strategy use karo.
