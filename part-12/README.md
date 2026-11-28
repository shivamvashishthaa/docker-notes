# 35. Docker Debugging & Troubleshooting

Production mein kabhi aisa hota hai ki Docker container `Running` show kar raha hota hai, lekin application properly kaam nahi kar rahi hoti.

Example:

- MiniOrder API request ka response nahi de rahi.
- Container running hai, lekin application internally crash ho gayi.
- PostgreSQL container running hai, lekin database connection fail ho raha hai.
- Container restart loop mein ja raha hai.
- Application process running hai, lekin requests timeout ho rahi hain.

Aise cases mein Docker debugging aur troubleshooting ka use hota hai.

**Important:** Container ka `Running` status sirf ye batata hai ki container ka main process running hai. Iska matlab ye nahi hai ki application healthy hai ya requests successfully process kar rahi hai.

## 1. Docker Debugging Ke Important Commands

| Command | Purpose |
|---|---|
| `docker ps -a` | Running aur stopped containers check karna |
| `docker logs` | Container application logs dekhna |
| `docker exec` | Running container ke andar command execute karna |
| `docker inspect` | Container ki detailed configuration inspect karna |
| `docker stats` | CPU, memory, network aur block I/O usage check karna |
| `docker events` | Docker daemon ke real-time events dekhna |
| `docker top` | Container ke processes check karna |

## 2. `docker exec` – Container Ke Andar Command Execute Karna

Maan lo MiniOrder container ka naam `miniorder-api` hai.

Container ke andar shell open karne ke liye:

```bash
docker exec -it miniorder-api sh
```

### Command Breakdown

| Part | Meaning |
|---|---|
| `docker exec` | Running container ke andar command execute karna |
| `-i` | Interactive input open rakhna |
| `-t` | Terminal allocate karna |
| `miniorder-api` | Container ka naam |
| `sh` | Shell start karna |

Container ke andar kuch useful commands:

```bash
# Current directory check karo
pwd

# Environment variables dekho
printenv

# Running processes dekho
ps

# Container ke andar available files dekho
ls -la
```

Shell se bahar aane ke liye:

```bash
exit
```

### Important Points

1. `docker exec` ke liye container running hona chahiye.
2. Agar container stopped hai, toh `exec` work nahi karega.
3. Minimal Docker images mein `bash`, `curl`, `ps` jaise tools available nahi bhi ho sakte.
4. Production container ke andar unnecessary packages install karne ke bajay appropriate debugging tools aur logs ka use karna better hai.

## 3. `docker inspect` – Detailed Investigation

```bash
docker inspect miniorder-api
```

Ye command container ka detailed JSON output deti hai.

Ismein important information milti hai:

- Container ID
- Image details
- IP address
- Network configuration
- Volume mounts
- Environment variables
- Restart policy
- Health status
- Container state
- Port bindings
- Logging configuration

### Specific Information Extract Karna

**Container status:**

```bash
docker inspect -f '{{.State.Status}}' miniorder-api
```

Possible output:

```text
running
```

**Container exit code:**

```bash
docker inspect -f '{{.State.ExitCode}}' miniorder-api
```

Example output:

```text
0
```

`0` generally successful process exit indicate karta hai. Non-zero exit code generally failure indicate kar sakta hai.

**OOMKilled status:**

```bash
docker inspect -f '{{.State.OOMKilled}}' miniorder-api
```

Possible output:

```text
false
```

Ye recorded container state mein OOM kill information show karta hai.

**Health status:**

```bash
docker inspect -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}no-healthcheck{{end}}' miniorder-api
```

Possible outputs:

```text
healthy
```

```text
unhealthy
```

```text
starting
```

Ya:

```text
no-healthcheck
```

**Important:** Agar container mein HEALTHCHECK configured nahi hai, toh container ka running status application health prove nahi karta.

## 4. `docker events` – Runtime Events

Docker daemon mein kya events ho rahe hain, ye dekhne ke liye:

```bash
docker events
```

Example events:

```text
container create
container start
container die
container restart
container stop
```

Specific container ke events:

```bash
docker events --filter container=miniorder-api
```

Sirf recent events dekhne ke liye:

```bash
docker events --since 10m
```

Purpose:

- Container unexpectedly stop hua ya nahi.
- Container restart hua ya nahi.
- Container create aur destroy events.
- Docker runtime activity investigate karna.

Production mein ye useful hai jab container unexpectedly stop ya restart ho raha ho.

**Important:** `docker events` live event stream hai. Ye complete historical audit log nahi hai; Docker daemon events limited retention ke saath available hote hain.

## 5. `docker top` – Container Processes

```bash
docker top miniorder-api
```

Ye container ke andar running processes ki information show karta hai.

Example output:

```text
UID       PID      PPID     COMMAND
root      2451     2400     java -jar app.jar
```

Isse investigate kar sakte hain:

- Main application process running hai ya nahi.
- Container ke andar additional processes chal rahe hain ya nahi.
- Unexpected processes present hain ya nahi.

Agar expected application process missing hai, toh investigation mein ye useful ho sakta hai.

**Important:** `docker top` host-side process information show karta hai. Iska output host operating system aur runtime ke according differ kar sakta hai.

## 6. Practical Troubleshooting Scenario

Suppose Black server par MiniOrder API response nahi de rahi.

### Production Incident: MINI-101

**Incident:** MiniOrder API unavailable.

**Symptom:** Container running show ho raha hai, lekin API request fail ho rahi hai.

### Investigation Sequence

**Step 1 – Container Status Check**

```bash
docker ps -a
```

Purpose:

- Container running hai ya stopped.
- Container restart hua hai ya nahi.
- Container ka current status kya hai.

**Step 2 – Application Logs Check**

```bash
docker logs --tail 100 miniorder-api
```

Purpose:

- Last 100 log lines inspect karna.
- Database connection errors identify karna.
- Application startup failures identify karna.
- Exceptions aur stack traces investigate karna.

Stopped container ke logs bhi available ho sakte hain, jab tak Docker logging driver aur log retention ke according logs preserved hain.

**Step 3 – Container Health Check**

```bash
docker inspect miniorder-api
```

Ya sirf health status:

```bash
docker inspect -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}no-healthcheck{{end}}' miniorder-api
```

Purpose:

- Container state check karna.
- Healthcheck status verify karna.
- Restart count aur exit information inspect karna.

**Step 4 – Process Check**

```bash
docker top miniorder-api
```

Purpose:

- Main application process check karna.
- Unexpected process activity investigate karna.

**Step 5 – Container Ke Andar Investigation**

```bash
docker exec -it miniorder-api sh
```

Purpose:

- Environment variables verify karna.
- Configuration files inspect karna.
- Available network/debugging tools se connectivity investigate karna.

**Step 6 – Resource Usage Check**

```bash
docker stats miniorder-api
```

Purpose:

- CPU usage check karna.
- Memory usage check karna.
- Network I/O inspect karna.
- Block I/O inspect karna.

### Possible Root Causes

Investigation mein following problems mil sakti hain:

1. PostgreSQL container unavailable hai.
2. Database connection pool exhausted hai.
3. Database hostname ya environment variable incorrect hai.
4. Application expected port par bind nahi hui.
5. Container memory limit hit ho rahi hai.
6. Application process internally stuck hai.
7. Healthcheck incorrect endpoint check kar raha hai.

**Senior Engineer Perspective:** Sirf container restart karna troubleshooting nahi hai. Pehle root cause identify karo. Restart temporary recovery action ho sakta hai, lekin root cause fix nahi karta.

## 7. Debugging Mein Important Difference

| Situation | Command |
|---|---|
| Container stopped hai | `docker ps -a` |
| Container logs inspect karne hain | `docker logs` |
| Container running hai, application fail hai | `docker exec` |
| Configuration verify karni hai | `docker inspect` |
| Process check karna hai | `docker top` |
| CPU/RAM issue hai | `docker stats` |
| Unexpected restart investigate karna hai | `docker events` |

### Important Interview Point

`docker logs` stopped container ke logs bhi dikha sakta hai, jab tak logs available hain.

Lekin `docker exec` stopped container ke andar command execute nahi kar sakta.

---

## Quick Revision

| Command | Main Purpose |
|---|---|
| `docker ps -a` | Container status |
| `docker logs` | Application output |
| `docker exec` | Container ke andar debugging |
| `docker inspect` | Detailed configuration aur state |
| `docker events` | Runtime events |
| `docker top` | Running processes |
| `docker stats` | Resource monitoring |

**Golden Rule:** Docker troubleshooting mein pehle status aur logs inspect karo, phir configuration, process aur resource usage investigate karo. Root cause confirm kiye bina container restart ya configuration changes mat karo.
