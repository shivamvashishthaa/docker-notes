# 34. Docker Logging & Log Management

Production environment mein logs application ki internal activities, errors aur failures investigate karne ke liye bahut important hote hain.

MiniOrder application mein agar customer order create nahi kar pa raha, toh logs ki help se hum identify kar sakte hain ki failure API, business logic ya database connection mein hua hai.

## 1. Docker Logging Kya Hoti Hai?

Suppose MiniOrder application mein customer order create karta hai.

Request flow:

```text
Client / Postman
       |
       v
Spring Boot API
       |
       v
Order Service
       |
       v
PostgreSQL
       |
       v
Application Logs
```

Application kuch is tarah ke logs generate kar sakti hai:

```text
2026-11-27 17:30:10 INFO  OrderController - Create order request received
2026-11-27 17:30:10 INFO  OrderService - Processing order: 101
2026-11-27 17:30:11 INFO  OrderService - Order created successfully
```

Agar database connection fail ho:

```text
2026-11-27 17:31:10 ERROR OrderService - Database connection failed
```

In logs se production engineer ko samajhne mein help milti hai ki application ke andar kya hua.

## 2. Docker Logs Command

Docker container ke STDOUT aur STDERR output ko access karne ke liye:

```bash
docker logs miniorder-api
```

Important commands:

| Command | Purpose |
|---|---|
| `docker logs miniorder-api` | Container logs display karna |
| `docker logs -f miniorder-api` | Live logs follow karna |
| `docker logs --tail 100 miniorder-api` | Last 100 lines display karna |
| `docker logs --since 1h miniorder-api` | Last 1 hour ke logs |
| `docker logs --since 10m miniorder-api` | Last 10 minutes ke logs |
| `docker logs -t miniorder-api` | Timestamp ke saath logs |

### `-f` ka Meaning

```bash
docker logs -f miniorder-api
```

`-f` ka matlab `follow` hai.

Jaise hi application naya log generate karegi, terminal mein output aata rahega.

Production incident investigate karte waqt ye useful hai.

Live log monitoring band karne ke liye:

```text
Ctrl + C
```

**Important:** `docker logs` tab useful hota hai jab application logs STDOUT/STDERR par write kar rahi ho. Agar application sirf kisi internal file mein logs likh rahi hai, toh Docker logs mein woh automatically nahi dikhenge.

## 3. Docker Logging Driver

Docker logging driver decide karta hai ki container ke logs collect aur store kaise honge.

Common logging drivers:

| Driver | Purpose |
|---|---|
| `json-file` | JSON format mein local log files |
| `local` | Docker ka optimized local logging format |
| `journald` | systemd journal mein logs |
| `syslog` | Syslog service ko logs forward karna |
| `fluentd` | Fluentd logging system ko logs forward karna |
| `none` | Docker logging driver disable karna |

Docker Engine installation aur configuration ke hisaab se default driver differ kar sakta hai. Common default `json-file` hota hai.

### Default Logging Driver Check

```bash
docker info --format '{{.LoggingDriver}}'
```

Ye Docker daemon ka default logging driver show karta hai.

### Specific Container Ka Logging Driver

```bash
docker inspect miniorder-api \
  --format '{{.HostConfig.LogConfig.Type}}'
```

Ye particular container ka configured logging driver show karega.

**Important:** Daemon ka default driver aur already created container ka configured driver alag ho sakta hai.

## 4. json-file Driver

Suppose Docker container ka logging driver `json-file` hai.

Docker logs ko JSON format mein local files mein store kar sakta hai.

Illustrative log entry:

```json
{
  "log": "Order created successfully\n",
  "stream": "stdout",
  "time": "2026-11-27T12:00:00.000000000Z"
}
```

### Problem: Unlimited Log Growth

Suppose application har second 100 log lines generate kar rahi hai.

Agar log rotation configured nahi hai, toh log files continuously grow kar sakti hain.

Illustrative disk usage:

| Day | Log Size |
|---|---:|
| Day 1 | 500 MB |
| Day 5 | 2.5 GB |
| Day 10 | 5 GB |

Actual log growth application ke log volume aur retention policy par depend karegi.

Agar logs continuously grow karte rahe, toh server ka disk full ho sakta hai.

Isse doosri services bhi impact ho sakti hain:

- Spring Boot application
- PostgreSQL
- Redis
- Docker Engine
- Operating System

## 5. Log Rotation

Log rotation ka purpose old logs ko manage karna aur disk usage control karna hai.

Docker daemon configuration ka example:

File:

```text
/etc/docker/daemon.json
```

Configuration:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

Explanation:

| Configuration | Meaning |
|---|---|
| `log-driver` | JSON file logging use karna |
| `max-size: 10m` | Individual log file approximately 10 MB hone par rotation |
| `max-file: 3` | Maximum 3 log files retain karna |

Is configuration se log disk consumption control karne mein help milti hai.

**Important production points:**

1. Ye Docker daemon-level configuration hai.
2. Existing containers automatically naye logging options adopt nahi karte.
3. Configuration change ke baad affected containers ko recreate karna pad sakta hai.
4. Docker daemon restart karne se running workloads impact ho sakte hain, isliye production mein maintenance planning zaroori hai.
5. Daemon configuration change karne se pehle existing settings aur deployment impact check karna chahiye.

## 6. Docker Compose Mein Logging Configuration

MiniOrder API ke liye example:

```yaml
services:
  api:
    image: miniorder:1.0

    # Docker local logging driver.
    logging:
      driver: local
      options:
        # Maximum size of an individual log file.
        max-size: "10m"

        # Number of rotated files to retain.
        max-file: "3"
```

Yahan `local` driver use kiya hai.

Docker local logging driver logs ko efficiently manage karta hai aur rotation options support karta hai.

**Note:** Actual support aur behaviour Docker Engine aur Compose version ke according verify karna chahiye.

## 7. Application Logs vs Container Logs

Dono ko confuse nahi karna chahiye.

| Application Logs | Container Logs |
|---|---|
| Spring Boot generate karta hai | Docker logging system collect karta hai |
| Business events aur errors | STDOUT/STDERR output |
| Log format application control karti hai | Storage aur collection driver control karta hai |
| SLF4J / Logback use ho sakte hain | `docker logs` se access kiya ja sakta hai |

### Spring Boot Logging Example

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class OrderService {

    private static final Logger log =
            LoggerFactory.getLogger(OrderService.class);

    public void createOrder() {

        // Order creation start log.
        log.info("Order creation started");

        // Business logic.

        // Order creation success log.
        log.info("Order created successfully");
    }
}
```

Production mein application ko generally structured logs STDOUT par write karna useful hota hai.

Isse Docker logging driver application output ko collect kar sakta hai.

## 8. Centralized Logging

Suppose future mein MiniOrder microservices architecture use karta hai:

- Order Service
- Payment Service
- Inventory Service
- Notification Service

Har container ke logs alag-alag honge.

Agar payment failure investigate karna hai, toh multiple containers ke logs manually check karna difficult ho sakta hai.

Is problem ka solution hai **Centralized Logging**.

### Architecture

```text
       Order Service
             |
       Payment Service
             |
      Inventory Service
             |
    Notification Service
             |
             v
    Log Collector / Agent
      (Alloy / Fluent Bit)
             |
             v
       Grafana Loki
      (Log Storage)
             |
             v
       Grafana Dashboard
      (Search & Analysis)
```

### Important Tools

| Tool | Purpose |
|---|---|
| Grafana Loki | Log storage aur querying |
| Grafana Alloy | Logs, metrics aur traces collect/forward karna |
| Fluent Bit | Lightweight log collection aur forwarding |
| Grafana | Logs visualize aur explore karna |

Official documentation:

- [Grafana Loki](https://grafana.com/docs/loki/latest/)
- [Grafana Alloy](https://grafana.com/docs/alloy/latest/)
- [Fluent Bit](https://docs.fluentbit.io/)
- [Grafana](https://grafana.com/docs/grafana/latest/)

Centralized logging ka benefit:

1. Multiple services ke logs ek jagah available hote hain.
2. Errors ko quickly search kar sakte hain.
3. Different services ke logs correlate kar sakte hain.
4. Production troubleshooting faster hoti hai.
5. Log retention aur access policies centrally manage ki ja sakti hain.

## 9. Production Troubleshooting Scenario

Suppose Black server par alert aaya:

```text
Disk Usage: 95%
```

Production engineer ko investigate karna hai ki disk space kis wajah se consume ho raha hai.

### Step 1: Disk Usage Check

```bash
df -h
```

Purpose:

- Filesystem total size check karna.
- Used aur available space check karna.
- Disk usage percentage identify karna.

### Step 2: Docker Disk Usage

```bash
docker system df
```

Purpose:

- Docker images ka disk usage.
- Containers ka disk usage.
- Volumes ka disk usage.
- Build cache ka disk usage.

### Step 3: Container Logs Check

```bash
docker logs --tail 200 miniorder-api
```

Purpose:

- Last 200 log lines inspect karna.
- Repeated errors identify karna.
- Unexpected logging patterns investigate karna.

### Step 4: Logging Configuration Check

```bash
docker inspect miniorder-api \
  --format '{{json .HostConfig.LogConfig}}'
```

Purpose:

- Container ka logging driver check karna.
- Logging options inspect karna.
- Rotation configuration verify karna.

### Step 5: Root Cause Investigation

Agar investigation mein pata chala ki application excessive logs generate kar rahi hai, toh:

1. Repeated error ka root cause identify karo.
2. Logging level aur unnecessary logs correct karo.
3. Log rotation configure karo.
4. Disk usage monitor karo.
5. Required logs ko centralized logging mein forward karo.

**Senior Engineer Perspective:**

Sirf logs delete karna permanent solution nahi hai.

Pehle identify karo ki disk kis wajah se fill hui:

- Excessive application logs?
- Docker images?
- Unused containers?
- Build cache?
- Database files?
- Temporary files?

Root cause identify karne ke baad corrective action lena chahiye.

## 10. Important Production Logging Practices

- Passwords, access tokens aur sensitive customer data logs mein mat likho.
- Structured JSON logging prefer karo.
- Timestamp aur correlation ID include karo.
- Log rotation configure karo.
- Retention policy define karo.
- Logs ko metrics aur distributed traces ke saath correlate karo.
- Application logging failure ko application ka single point of failure mat banao.
- Log levels (`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`) appropriately use karo.
- Production mein unnecessary DEBUG logs avoid karo.
- Centralized logging system ki availability aur storage capacity monitor karo.

### Correlation ID

Correlation ID ka use ek request ko multiple services ke logs mein trace karne ke liye hota hai.

Example:

```text
Order Service:
CorrelationId=abc-123 Order creation started

Payment Service:
CorrelationId=abc-123 Payment processing started

Inventory Service:
CorrelationId=abc-123 Inventory reserved
```

Isse ek request ka complete journey multiple services mein track karna easy ho jata hai.

Correlation ID aur distributed tracing ko hum aage detail mein cover karenge.

---

## Quick Revision

| Concept | Important Point |
|---|---|
| Docker Logs | Container STDOUT/STDERR inspect karna |
| `docker logs -f` | Live logs follow karna |
| Logging Driver | Logs collect aur store karne ka mechanism |
| `json-file` | JSON format local logging |
| Log Rotation | Disk usage control karna |
| Application Logs | Application ke business events aur errors |
| Container Logs | Docker ke through collected output |
| Centralized Logging | Multiple services ke logs ek jagah |
| Grafana Loki | Log storage aur querying |
| Grafana Alloy | Telemetry collection aur forwarding |
| Correlation ID | Request ko multiple services mein trace karna |

**Golden Rule:** Production logging ka objective sirf logs generate karna nahi hai. Objective hai correct information ko securely collect, retain, search aur correlate karna, taaki incident investigation fast aur evidence-based ho.
