# 32. Docker Security – Container Hardening & Least Privilege

Production environment mein container security bahut important hai.

Suppose Black server par MiniOrder ke 3 containers run ho rahe hain:

- Spring Boot API
- PostgreSQL
- Redis

Agar Spring Boot container compromise ho jaata hai aur uske paas unnecessary root privileges ya excessive Linux capabilities hain, toh attacker ke liye additional system access ka risk badh sakta hai.

Docker container isolation provide karta hai, lekin iska matlab ye nahi ki container automatically completely secure hai.

Isliye Docker security ka fundamental principle hai:

## Least Privilege

Application ko sirf utni permissions do jitni uske kaam ke liye zaroori hain.

**Unnecessary privileges = Unnecessary security risk**

---

## 32.1 Container Security Ki Zaroorat Kyun Hai?

Container security ka purpose hai:

1. Application privileges restrict karna.
2. Host system ko unnecessary access se protect karna.
3. Container compromise hone par potential impact reduce karna.
4. Sensitive information protect karna.
5. Vulnerable images identify karna.
6. Runtime filesystem aur network access restrict karna.

Production environment mein security sirf Docker image tak limited nahi hoti. Ismein host security, container configuration, secrets management, image scanning aur runtime monitoring bhi include hote hain.

---

## 32.2 Root vs Non-root Container

Linux mein root user ke paas extensive privileges hoti hain.

Docker container ke andar root user ka matlab automatically host ka unrestricted root access nahi hota.

Container namespaces aur other isolation mechanisms use karta hai. Lekin privileged configuration, excessive capabilities aur kernel vulnerabilities host security ko risk mein daal sakti hain.

### Root User Example

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY app.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Agar base image ka default user root hai, toh application root ke under run ho sakti hai.

Actual default user image inspect karke verify karna chahiye.

### Non-root User Example

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY app.jar app.jar

# Create a dedicated application user.
RUN useradd --system --uid 10001 appuser

# Run application as non-root user.
USER 10001

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Ab application UID `10001` ke under execute hogi.

### MiniOrder Recommendation

Spring Boot API aur supporting applications ko non-root user ke under run karenge, jab tak koi genuine requirement root privileges ki na ho.

**Benefits:**

- Unnecessary root privileges avoid hoti hain.
- Potential compromise ka impact reduce ho sakta hai.
- Application security improve hoti hai.

**Important:** Application ko required files aur directories par appropriate permissions milni chahiye. Sirf `USER` instruction add karna sufficient nahi agar application ko kisi directory mein write access chahiye.

---

## 32.3 Privileged Container

Docker mein ek dangerous option hai:

```bash
docker run --privileged nginx
```

`--privileged` container ko extensive Linux capabilities aur device access provide karta hai.

Isse normal container isolation significantly weaken ho sakti hai.

Normal application containers ke liye `--privileged` avoid karna chahiye.

### Normal Application Container Example

```bash
docker run -d \
  --name miniorder-api \
  --cap-drop=ALL \
  nginx
```

Explanation:

| Option | Purpose |
|---|---|
| `docker run` | Container create aur start karta hai |
| `-d` | Detached mode |
| `--name` | Container ka naam |
| `--cap-drop=ALL` | All default Linux capabilities drop karta hai |
| `nginx` | Docker image |

**Important:** Ye example capability restriction demonstrate karta hai. Har application bina additional capabilities ke nahi chalti. Actual application requirements test karne ke baad hi capabilities configure karni chahiye.

---

## 32.4 Linux Capabilities

Linux traditionally root user ko extensive privileges deta hai.

Linux capabilities root privileges ko smaller permission groups mein divide karti hain.

Examples:

| Capability | Purpose |
|---|---|
| `CAP_NET_BIND_SERVICE` | Privileged ports bind karna |
| `CAP_NET_RAW` | Raw network sockets use karna |
| `CAP_SYS_ADMIN` | Broad system administration operations |
| `CAP_CHOWN` | File ownership change karna |
| `CAP_SETUID` | Process UID change karna |

Docker security mein unnecessary capabilities remove karna useful hai.

### Example

```bash
docker run -d \
  --name miniorder-api \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  nginx
```

Explanation:

- `--cap-drop=ALL`: All default capabilities remove karta hai.
- `--cap-add=NET_BIND_SERVICE`: Required network binding capability add karta hai.
- `nginx`: Container image.

Is example mein sab capabilities remove karke sirf ek capability add ki gayi hai.

**Production Consideration:**

MiniOrder Spring Boot application agar port `8080` par run karti hai, toh generally `CAP_NET_BIND_SERVICE` ki zaroorat nahi hoti, kyunki Linux mein ports 1024 aur usse upar normally unprivileged processes bind kar sakti hain.

Isliye capabilities ko blindly add nahi karna chahiye.

**Golden Rule:** Sirf wahi capabilities allow karo jo application ko genuinely required hain.

---

## 32.5 Read-only Root Filesystem

Normally container application apne writable filesystem mein files create ya modify kar sakti hai.

Lekin agar application ko runtime mein root filesystem modification ki zaroorat nahi hai, toh read-only root filesystem security improve kar sakta hai.

### Example

```bash
docker run -d \
  --name miniorder-api \
  --read-only \
  nginx
```

`--read-only` container ke root filesystem ko read-only mount karta hai.

Ab normal filesystem writes blocked hongi.

### Temporary Writable Directory

Kuch applications ko temporary files create karne ki zaroorat hoti hai.

Unke liye writable temporary filesystem provide kar sakte hain:

```bash
docker run -d \
  --name miniorder-api \
  --read-only \
  --tmpfs /tmp \
  nginx
```

Explanation:

| Option | Purpose |
|---|---|
| `--read-only` | Root filesystem read-only karta hai |
| `--tmpfs /tmp` | `/tmp` par temporary writable filesystem mount karta hai |

`tmpfs` temporary storage provide karta hai jo generally memory-backed hoti hai. Container stop/remove hone ke baad iska data persist nahi hota.

### MiniOrder Production Consideration

Spring Boot application ke liye ye paths investigate karne chahiye:

- `/tmp`
- Application-generated temporary files.
- File upload directories.
- Runtime logs.
- Any application-specific writable directories.

Agar application ko kisi directory mein write access chahiye, toh uske liye explicit writable volume ya `tmpfs` configure karna chahiye.

**Golden Rule:** Read-only filesystem enable karne se pehle application ke saare writable paths identify aur test karo.

---

## 32.6 Secrets Management

Suppose PostgreSQL password Dockerfile mein define kar diya:

```dockerfile
ENV DB_PASSWORD=my-secret-password
```

Ye bad practice hai.

### Problems

1. Image configuration aur metadata inspect ki ja sakti hai.
2. Image registry mein push hone par credentials expose ho sakte hain.
3. Credentials image layers ya build history mein leak ho sakte hain.
4. Different environments mein secrets manage karna difficult ho sakta hai.

### Docker Compose Environment Variable Example

```yaml
services:
  api:
    image: miniorder:1.0

    environment:
      DB_PASSWORD: ${DB_PASSWORD}
```

`.env` file:

```env
DB_PASSWORD=replace-with-a-strong-password
```

`.env` file ko Git mein commit nahi karna chahiye.

`.gitignore` mein add karo:

```gitignore
.env
.env.*
```

### Important Security Clarification

`.env` automatically encrypted secret store nahi hoti.

Environment variables bhi Docker inspect output, container process access ya privileged host access ke through expose ho sakti hain.

Production mein dedicated secrets manager ya appropriate orchestrator secrets mechanism use karna better hai.

Examples:

- Docker Compose secrets (file-based secret delivery, subject to deployment configuration).
- Kubernetes Secrets with appropriate encryption and access controls.
- Cloud secrets managers.
- HashiCorp Vault.

**Golden Rule:** Secrets ko Dockerfile, Git repository aur Docker image mein hardcode nahi karna chahiye.

---

## 32.7 Docker Image Vulnerability Scanning

Suppose tumne internet se Java base image pull ki.

Us image mein ye problems ho sakti hain:

- Outdated operating system packages.
- Vulnerable Java runtime.
- Known CVEs.
- Unnecessary packages.
- Outdated third-party dependencies.

Image scanning ka purpose known vulnerabilities identify karna hai.

### Common Tools

**1. Trivy**

Container images, filesystems, dependencies aur configurations scan kar sakta hai.

Official website: https://trivy.dev/

**2. Docker Scout**

Container images ki vulnerabilities aur software supply-chain information inspect karne mein help karta hai.

Official documentation: https://docs.docker.com/scout/

### Trivy Example

```bash
trivy image miniorder:1.0
```

Purpose:

MiniOrder Docker image scan karke vulnerability findings report karna.

Possible findings:

| Severity | Meaning |
|---|---|
| CRITICAL | Extremely serious vulnerability |
| HIGH | High-risk vulnerability |
| MEDIUM | Moderate-risk vulnerability |
| LOW | Lower-risk vulnerability |
| UNKNOWN | Severity information unavailable |

### Production Security Workflow

1. Base image select karo.
2. Image build karo.
3. Vulnerability scan execute karo.
4. Critical aur high-risk findings investigate karo.
5. Base image ya vulnerable dependencies update karo.
6. Image rebuild aur rescan karo.

**Important:** Image scanning ek point-in-time check hai. New vulnerabilities baad mein discover ho sakti hain, isliye regular scanning aur image updates important hain.

---

## 32.8 Docker Compose Security Configuration

MiniOrder API ke liye ek illustrative security-focused configuration:

```yaml
services:
  api:
    image: miniorder:1.0

    # Run application as non-root user.
    user: "10001:10001"

    # Remove unnecessary Linux capabilities.
    cap_drop:
      - ALL

    # Make container root filesystem read-only.
    read_only: true

    # Provide temporary writable directory.
    tmpfs:
      - /tmp

    # Container memory limit.
    mem_limit: 1g

    # Restart container when process exits unsuccessfully.
    restart: on-failure
```

### Configuration Explanation

| Configuration | Purpose |
|---|---|
| `user` | Non-root user ke under application run karta hai |
| `cap_drop: ALL` | Unnecessary Linux capabilities remove karta hai |
| `read_only: true` | Root filesystem read-only karta hai |
| `tmpfs: /tmp` | Temporary writable storage provide karta hai |
| `mem_limit: 1g` | Container memory limit configure karta hai |
| `restart: on-failure` | Non-zero exit par restart attempt karta hai |

**Important Production Considerations:**

- `10001:10001` user aur group image ke andar properly available/configured hone chahiye.
- Application ke writable paths identify karne honge.
- Agar application port 80 ya 443 directly bind karti hai, toh required capability ya higher port strategy evaluate karni hogi.
- `mem_limit` container memory consumption constrain karta hai; JVM heap ko bhi appropriately configure karna chahiye.
- `restart: on-failure` application bug ka root cause fix nahi karta.

Ye configuration blindly apply nahi karni. Application ke actual runtime requirements ke according test karna zaroori hai.

---

## 32.9 Production Incident Scenario – Root User Under Application

### Incident

