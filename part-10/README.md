# 33. Docker Resource Management – CPU, Memory & OOM Troubleshooting

Production environment mein sirf containers run karna sufficient nahi hai. Humein control karna hota hai ki ek container kitna CPU, RAM aur system resources consume kar sakta hai.

Suppose Black server par MiniOrder ke ye containers chal rahe hain:

- Spring Boot API
- PostgreSQL
- Redis
- Nginx

Agar Spring Boot application unlimited memory consume karne lage, toh PostgreSQL aur Redis ki performance bhi impact ho sakti hai.

Is problem ko control karne ke liye Docker Resource Management use hota hai.

### Resource Management Ke Main Objectives

1. Container CPU consumption control karna.
2. Container memory consumption limit karna.
3. Ek container ko doosre containers ke resources exhaust karne se prevent karna.
4. Host operating system ke liye sufficient resources preserve karna.
5. Resource-related production incidents investigate karna.

---

## 33.1 CPU Management

CPU determine karta hai ki application ko processing power kitni available hogi.

Suppose Black server mein:

- 4 physical CPU cores.
- 8 logical CPUs.

Agar MiniOrder API CPU ka bahut zyada use kar rahi hai, toh doosre containers ki performance impact ho sakti hai.

Docker mein CPU limit set kar sakte hain.

### CPU Limit – `--cpus`

```bash
docker run -d \
  --name miniorder-api \
  --cpus="2" \
  nginx
```

### Command Explanation

| Argument | Meaning |
|---|---|
| `docker run` | New container create aur start karta hai |
| `-d` | Detached/background mode |
| `--name` | Container ka naam |
| `--cpus="2"` | Maximum 2 CPU-equivalents ka quota |
| `nginx` | Docker image |

### `--cpus="2"` Ka Actual Meaning

Iska matlab application ko permanently 2 dedicated CPU cores assign nahi hue.

Docker CPU quota control karta hai.

Application available CPU time consume kar sakti hai, lekin configured quota ke according uska maximum CPU usage restrict hota hai.

**Important:** CPU quota hard resource limit hai, dedicated CPU core allocation nahi.

### CPU Shares vs CPU Quota

Dono alag concepts hain.

**CPU Quota**

Container ke maximum CPU consumption ko restrict karta hai.

**CPU Shares**

CPU contention ke time containers ke beech relative CPU scheduling weight determine karne mein help karta hai.

Example:

```bash
docker run -d \
  --name miniorder-api \
  --cpu-shares=512 \
  nginx
```

Explanation:

- `--cpu-shares=512`: Container ka relative CPU scheduling weight set karta hai.
- Default CPU shares generally `1024` hote hain.

**Important:** CPU shares hard CPU limit nahi hain.

Agar doosre containers CPU use nahi kar rahe, toh container available CPU capacity ka zyada use kar sakta hai.

CPU shares ka effect primarily tab dikhta hai jab multiple containers CPU ke liye compete kar rahe hon.

### CPU Management Quick Comparison

| Feature | CPU Quota | CPU Shares |
|---|---|---|
| Purpose | Maximum CPU usage restrict karna | Relative scheduling weight |
| Hard limit | Yes | No |
| CPU contention | Limit enforce hoti hai | Relative priority/weight matter karta hai |
| Example | `--cpus=2` | `--cpu-shares=512` |

---

## 33.2 Memory Management

Memory management production mein bahut critical hai.

Suppose Black server mein approximately 14 GiB usable RAM hai.

Agar Java application continuously memory consume karti rahe, toh host par memory pressure create ho sakta hai.

Docker memory limit:

```bash
docker run -d \
  --name miniorder-api \
  --memory="1g" \
  nginx
```

Iska matlab container ke liye approximately 1 GiB memory limit set karna.

### Command Explanation

| Argument | Purpose |
|---|---|
| `--memory` | Container ki memory limit set karta hai |
| `1g` | 1 GiB memory limit |
| `nginx` | Docker image |

Agar container memory limit cross karta hai aur memory reclaim karna possible nahi hota, toh Linux OOM Killer process ko terminate kar sakta hai.

### Memory Limit Ka Concept

```text
Container Memory Limit = 1 GiB
```

Ye maximum memory boundary hai, guaranteed dedicated RAM allocation nahi.

**Important:** Memory limit set karne ke baad application ke actual memory consumption ko monitor karna zaroori hai.

---

## 33.3 Java Heap vs Container Memory

Ye Java developers ke liye particularly important concept hai.

Suppose tumne Docker container ki memory limit set ki:

```bash
--memory="1g"
```

Aur Spring Boot application ke liye JVM heap set ki:

```bash
-Xms512m -Xmx512m
```

Kya iska matlab application total sirf 512 MB RAM consume karegi?

**Nahi!**

JVM heap ke alawa bhi memory consume hoti hai.

### JVM Memory Components

| Memory Component | Purpose |
|---|---|
| Java Heap | Java objects aur collections |
| Metaspace | Class metadata |
| Thread Stack | Java thread execution |
| Direct Memory | NIO aur direct buffers |
| Code Cache | JIT compiled code |
| Native Memory | JVM aur native libraries |
| Other Memory | JVM overhead aur additional allocations |

Isliye:

\[
\text{Container Memory} \neq \text{Java Heap}
\]

### Example

```text
Container Memory Limit = 1 GiB

JVM Heap Maximum       = 512 MiB
Metaspace              = 100 MiB
Thread Stacks          = 100 MiB
Direct Memory          = 100 MiB
Other Native Memory    = 100 MiB
```

Ye sirf illustrative breakdown hai. Actual consumption workload aur JVM configuration par depend karega.

Heap ke alawa bhi memory consume hoti hai.

Agar container limit 1 GiB hai aur JVM heap hi 1 GiB configure kar diya, toh native memory aur JVM overhead ke liye sufficient space nahi bachega.

### Production Recommendation

Heap ko container memory limit se kam rakho.

Exact heap size workload, thread count, direct memory, JVM version aur native memory requirements ke according decide karo.

Modern JVMs container resource limits detect kar sakti hain, lekin explicit `-Xmx` configure karte waqt total container memory budget ko consider karna chahiye.

Example:

```bash
java -Xms256m -Xmx512m -jar app.jar
```

Is example mein:

- `-Xms256m`: Initial Java heap size.
- `-Xmx512m`: Maximum Java heap size.

**Golden Rule:** JVM heap limit aur Docker container memory limit alag configuration boundaries hain.

---

## 33.4 OOM Killer Kya Hai?

OOM ka full form hai **Out Of Memory**.

Suppose:

1. Spring Boot API continuously memory allocate kar rahi hai.
2. Container memory limit 1 GiB hai.
3. Application memory pressure mein aa jaati hai.
4. Memory reclaim karna possible nahi hota.
5. Linux OOM Killer kisi process ko terminate kar sakta hai.

### OOM Status Check

```bash
docker inspect miniorder-api \
  --format='{{.State.OOMKilled}}'
```

Possible output:

```text
true
```

Iska matlab Docker ke recorded container state mein OOM kill indicate hua hai.

```text
false
```

Iska matlab recorded container state mein OOM kill indicate nahi hua.

### Important Clarification

Har OOM event mein poora container necessarily terminate ho, ye guaranteed nahi.

Kernel kisi particular process ko kill kar sakta hai.

Isliye `OOMKilled` status useful evidence hai, lekin complete historical OOM monitoring ka replacement nahi.

### OOM Killer vs Java OutOfMemoryError

Dono ko same nahi samajhna chahiye.

| Feature | Java OutOfMemoryError | Linux OOM Killer |
|---|---|---|
| Origin | JVM | Linux kernel |
| Cause | JVM allocation fail | System/container memory pressure |
| Result | Java application exception | Kernel process terminate kar sakta hai |
| Example | `java.lang.OutOfMemoryError: Java heap space` | Process killed due to OOM |

Java `OutOfMemoryError` aane ka matlab automatically Linux OOM Killer execute hua, ye nahi hai.

Similarly, Linux OOM Killer process terminate kar sakta hai bina Java application ko normal Java exception report karne ka opportunity diye.

---

## 33.5 Docker Memory Reservation vs Memory Limit

Ye dono alag concepts hain.

| Configuration | Purpose |
|---|---|
| Memory Limit | Maximum allowed memory boundary |
| Memory Reservation | Soft memory reservation/pressure-management target |

### Docker Compose Example

```yaml
services:
  api:
    image: miniorder:1.0

    # Container ki memory hard limit.
    mem_limit: 1g

    # Memory reservation target.
    mem_reservation: 512m
```

### Explanation

**mem_limit: 1g**

Container ke liye hard memory limit configure karta hai.

**mem_reservation: 512m**

Memory pressure ke time soft reservation/target define karta hai.

Reservation ko guaranteed dedicated RAM allocation mat samajhna.

Actual behavior Docker runtime, host resources aur configuration par depend karta hai.

---

## 33.6 Docker Stats – Resource Monitoring

Production mein containers ki resource usage monitor karne ke liye:

```bash
docker stats
```

Ye continuously show karta hai:

- CPU %.
- Memory usage.
- Memory %.
- Network I/O.
- Block I/O.
- PIDs.

### Specific Container Monitoring

```bash
docker stats miniorder-api
```

Purpose:

Sirf MiniOrder API container ki live resource utilization monitor karna.

### One-Time Snapshot

```bash
docker stats --no-stream
```

Purpose:

Continuous live output ke bajaye ek baar resource statistics display karna.

### Illustrative Output

```text
CONTAINER      CPU %    MEM USAGE / LIMIT
miniorder-api  45.2%    650MiB / 1GiB
postgres       12.5%    400MiB / 2GiB
redis           2.1%    100MiB / 512MiB
```

Interpretation:

- MiniOrder API 45.2% CPU consume kar rahi hai.
- API container 650 MiB memory use kar raha hai.
- Configured memory limit 1 GiB hai.
- PostgreSQL 400 MiB use kar raha hai.
- Redis 100 MiB use kar raha hai.

**Important:** `docker stats` container-level monitoring provide karta hai. Java heap, garbage collection aur thread-level analysis ke liye JVM diagnostic tools separately use karne padte hain.

---

## 33.7 Production Troubleshooting Scenario

### Incident: MiniOrder API Slow Response

Suppose MiniOrder API slow ho gayi hai.

Monitoring mein ye illustrative data mila:

```text
MiniOrder API

CPU Usage     = 92%
Memory Usage  = 980 MiB / 1 GiB
```

Iska matlab:

- CPU utilization high hai.
- Container memory configured limit ke bahut close hai.
- Memory pressure ka risk hai.

Lekin abhi root cause confirm nahi hua hai.

Senior engineer ki investigation:

### Step 1 – CPU Aur Memory Usage Check Karo

```bash
docker stats --no-stream
```

Purpose:

Running containers ka current resource utilization inspect karna.

### Step 2 – Container Memory Limit Inspect Karo

```bash
docker inspect miniorder-api \
  --format='{{.HostConfig.Memory}}'
```

Purpose:

Container ki configured memory limit bytes mein check karna.

Example:

```text
1073741824
```

Meaning:

Approximately 1 GiB.

### Step 3 – OOM Status Check Karo

```bash
docker inspect miniorder-api \
  --format='{{.State.OOMKilled}}'
```

Purpose:

Container ke recorded OOM kill status ko inspect karna.

### Step 4 – Application Logs Check Karo

```bash
docker logs --tail 200 miniorder-api
```

Purpose:

Container ke last 200 log entries inspect karna.

### Step 5 – Java-Level Investigation

Investigate:

- Heap usage.
- Garbage collection.
- Thread count.
- Memory leak.
- Direct memory.
- Database connection pool.
- Large object allocation.

Useful JVM commands, agar container mein appropriate JDK diagnostic tools available hon:

```bash
jcmd <PID> GC.heap_info
```

```bash
jcmd <PID> Thread.print
```

Ye commands respectively heap information aur JVM thread dump provide karte hain.

**Important:** Container PID aur JVM process PID alag ho sakte hain. Correct JVM PID identify karo.

### Possible Root Causes

1. Java memory leak.
2. High traffic.
3. Excessive object creation.
4. Large in-memory cache.
5. Excessive application threads.
6. Incorrect JVM heap configuration.
7. Direct memory consumption.
8. High CPU processing workload.

High memory usage ka matlab automatically memory leak nahi hota.

High traffic, cache growth aur JVM memory management bhi reasons ho sakte hain.

**Golden Rule:** Pehle metrics collect karo, phir JVM aur application-level evidence ke through root cause identify karo.

---

## 33.8 MiniOrder Resource Planning

Black server ki usable RAM approximately 14 GiB hai.

Lekin poori RAM containers ko allocate nahi karenge.

Operating System, Docker daemon aur monitoring tools ke liye bhi memory reserve karni hogi.

### Illustrative Resource Planning

| Component | Illustrative Memory Limit |
|---|---:|
| MiniOrder API | 1 GiB |
| PostgreSQL | 2 GiB |
| Redis | 512 MiB |
| Nginx | 256 MiB |
| OS + Docker + Monitoring + Headroom | Remaining |

Ye initial planning values hain, production recommendations nahi.

Actual limits following factors ke according decide karenge:

- Application workload.
- Database size.
- Concurrent requests.
- JVM memory usage.
- Redis dataset size.
- Monitoring overhead.
- Load testing results.

CPU limits aur memory limits bhi actual measurements ke baad configure karenge.

**Important:** Memory limit set karna available physical RAM reserve karne ke equivalent nahi hai. Host ke total resource budget ko separately evaluate karna zaroori hai.

---

## 33.9 Quick Revision – Docker Resource Management

| Concept | Command / Configuration |
|---|---|
| CPU hard limit | `--cpus="2"` |
| CPU shares | `--cpu-shares=512` |
| Memory hard limit | `--memory="1g"` |
| Memory reservation | `mem_reservation: 512m` |
| Live resource monitoring | `docker stats` |
| One-time resource snapshot | `docker stats --no-stream` |
| Container memory limit | `docker inspect miniorder-api --format='{{.HostConfig.Memory}}'` |
| OOM kill status | `docker inspect miniorder-api --format='{{.State.OOMKilled}}'` |
| Application logs | `docker logs --tail 200 miniorder-api` |
| JVM heap details | `jcmd <PID> GC.heap_info` |
| JVM thread dump | `jcmd <PID> Thread.print` |

---

## 33.10 Interview Checkpoint

In 3 concepts ko clearly understand karna zaroori hai:

**1. CPU Limit vs CPU Shares**

- CPU limit maximum CPU consumption restrict karti hai.
- CPU shares CPU contention ke time relative scheduling weight define karte hain.

**2. Container Memory vs Java Heap**

- Java heap JVM ki memory ka ek part hai.
- Container memory mein heap ke alawa native memory, thread stacks, direct buffers aur other memory bhi include hoti hai.

**3. OOM Killer vs Java OutOfMemoryError**

- Java `OutOfMemoryError` JVM-level allocation failure hai.
- Linux OOM Killer kernel-level process termination mechanism hai.

**Final Production Principle:** Har container ko appropriate CPU aur memory boundaries ke andar run karna chahiye. Resource limits, JVM configuration aur monitoring ko saath mein design karna hi production resource management ka correct approach hai.
