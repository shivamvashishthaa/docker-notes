# 31. Docker Multi-Stage Build – Production Image Optimization

Multi-stage Docker build ka purpose hai application ki optimized, lightweight aur secure Docker image create karna.

MiniOrder Spring Boot application ke context mein hum samjhenge:

1. JDK vs JRE.
2. Single-stage Docker build ki problems.
3. Multi-stage Docker build kaise work karta hai.
4. `COPY --from=builder` ka purpose.
5. Docker build cache optimization.
6. `.dockerignore` ka use.
7. Non-root user se application run karna.
8. Production image build aur verification.

---

## 31.1 JDK vs JRE

Java application develop aur execute karne ke liye different Java components use hote hain.

| Component | Purpose |
|---|---|
| JDK (Java Development Kit) | Java development, compilation aur development tools |
| Java Runtime | Compiled Java application execute karna |

**JDK includes:**
- Java compiler (`javac`).
- Java runtime components.
- Development tools.
- Debugging aur diagnostic tools.

**JRE / Java Runtime:**
- Java application execute karne ke liye required runtime components provide karta hai.
- Application compile karne ke liye compiler ki zaroorat nahi hoti.

Modern Java distributions mein JRE ka separate package har vendor ya version mein available ho, ye zaroori nahi. Runtime-only images commonly use ki jaati hain.

### MiniOrder Example

- Maven ko source code compile karne ke liye JDK chahiye.
- Compiled Spring Boot executable JAR run karne ke liye compatible Java runtime chahiye.

Agar production container mein sirf JAR execute karni hai, toh generally Maven aur Java compiler ki zaroorat nahi hoti.

**Important:** Build aur runtime mein compatible Java versions use karne chahiye. Agar application Java 17 ke liye compile hui hai, toh runtime image mein compatible Java 17 runtime hona chahiye.

---

## 31.2 Single-Stage Docker Build Ki Problem

Suppose hum MiniOrder ke liye ye Dockerfile likhte hain:

```dockerfile
# Java development environment with Maven and JDK.
FROM maven:3.9-eclipse-temurin-17

# Application working directory.
WORKDIR /app

# Copy complete application source code.
COPY . .

# Compile and package Spring Boot application.
RUN mvn clean package -DskipTests

# Start Spring Boot application.
ENTRYPOINT ["java", "-jar", "target/miniorder.jar"]
```

Is approach mein same image ke andar build aur runtime dono operations perform ho rahe hain.

Image mein available components:

- Maven.
- JDK.
- Application source code.
- Build tools.
- Compiled Spring Boot JAR.

### Problem Kya Hai?

Production runtime ke liye generally sirf ye components required hain:

- Java runtime.
- Application JAR.
- Required runtime configuration.

Maven, Java compiler aur source code ki production runtime mein generally zaroorat nahi hoti.

Isliye unnecessary build tools final image ka size aur attack surface badha sakte hain.

**Solution:** Multi-stage Docker build.

---

## 31.3 Multi-Stage Docker Build Kya Hai?

Multi-stage build mein Dockerfile ke andar multiple `FROM` instructions use ki jaati hain.

Har stage ka apna purpose hota hai.

### Stage 1 – Builder

Builder stage ka purpose application build karna hai.

Ismein generally:

- JDK.
- Maven.
- Source code.
- Maven dependencies.
- Compilation aur packaging.

### Stage 2 – Runtime

Runtime stage ka purpose compiled application execute karna hai.

Ismein generally:

- Java runtime.
- Final executable JAR.
- Runtime configuration.

Builder stage ki complete filesystem final image mein copy nahi hoti. Hum sirf required build artifact copy karte hain.

**Architecture Flow:**

```text
            MiniOrder Source Code
                     |
                     v
          +----------------------+
          |    BUILDER STAGE     |
          |                      |
          |  Maven + JDK         |
          |  pom.xml             |
          |  src/                |
          |                      |
          |  mvn package         |
          +----------------------+
                     |
                     |
               miniorder.jar
                     |
                     v
          +----------------------+
          |    RUNTIME STAGE     |
          |                      |
          |  Java Runtime        |
          |  miniorder.jar       |
          |                      |
          |  Run Application     |
          +----------------------+
                     |
                     v
              MiniOrder API
                 :8080
```

---

## 31.4 MiniOrder Multi-Stage Dockerfile

Project root directory mein `Dockerfile` create karo.

```dockerfile
# ==========================================
# STAGE 1: BUILDER
# ==========================================

# Maven + Java 17 JDK image.
FROM maven:3.9-eclipse-temurin-17 AS builder

# Builder stage working directory.
WORKDIR /app

# Copy Maven dependency configuration first.
# This helps Docker reuse the dependency cache.
COPY pom.xml .

# Download project dependencies.
RUN mvn dependency:go-offline

# Copy application source code.
COPY src ./src

# Build Spring Boot executable JAR.
RUN mvn clean package -DskipTests


# ==========================================
# STAGE 2: RUNTIME
# ==========================================

# Java 17 runtime image.
FROM eclipse-temurin:17-jre

# Runtime working directory.
WORKDIR /app

# Copy only the executable JAR from builder stage.
COPY --from=builder /app/target/*.jar app.jar

# Document application port.
EXPOSE 8080

# Start Spring Boot application.
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Dockerfile Explanation

| Instruction | Purpose |
|---|---|
| `FROM` | Base image select karta hai |
| `AS builder` | Builder stage ko name deta hai |
| `WORKDIR` | Working directory set karta hai |
| `COPY pom.xml .` | Maven configuration copy karta hai |
| `RUN mvn dependency:go-offline` | Maven dependencies download karta hai |
| `COPY src ./src` | Application source copy karta hai |
| `RUN mvn clean package` | Application JAR build karta hai |
| `FROM eclipse-temurin:17-jre` | Runtime stage create karta hai |
| `COPY --from=builder` | Builder stage se artifact copy karta hai |
| `EXPOSE 8080` | Application port document karta hai |
| `ENTRYPOINT` | Container startup command define karta hai |

**Important:** `mvn clean package -DskipTests` tests execute nahi karta. Production CI pipeline mein tests independently execute karne chahiye. `-DskipTests` aur `-Dmaven.test.skip=true` bhi alag options hain; doosra test compilation bhi skip karta hai.

### JAR File Name Check

Dockerfile mein `COPY --from=builder /app/target/*.jar app.jar` assume karta hai ki target directory mein expected executable JAR available hai.

Build se pehle Maven configuration aur JAR output verify karo.

Agar project mein multiple JAR files generate hoti hain, toh wildcard galat artifact select kar sakta hai. Aise case mein exact JAR name use karna better hai.

---

## 31.5 COPY --from=builder Kya Karta Hai?

```dockerfile
COPY --from=builder /app/target/*.jar app.jar
```

Is command ko parts mein samjho:

| Part | Meaning |
|---|---|
| `COPY` | Files copy karta hai |
| `--from=builder` | Builder stage ko source banata hai |
| `/app/target/*.jar` | Builder stage ki target directory se JAR select karta hai |
| `app.jar` | Runtime stage mein destination file |

Example:

```text
Builder Stage:

/app
 ├── pom.xml
 ├── src/
 ├── target/
 │    └── miniorder.jar
 ├── .m2/
 └── Maven build tools


Runtime Stage:

/app
 └── app.jar
```

Runtime image mein builder stage ka complete filesystem copy nahi hota.

Sirf specified JAR copy hoti hai.

**Golden Rule:** Multi-stage build mein build environment aur runtime environment ko separate rakha jata hai.

---

## 31.6 Docker Build Cache Optimization

Docker image build karte waqt Docker layers aur build cache use karta hai.

Optimized Dockerfile structure:

```dockerfile
# Copy dependency configuration first.
COPY pom.xml .

# Download dependencies.
RUN mvn dependency:go-offline

# Copy application source.
COPY src ./src

# Compile and package application.
RUN mvn clean package -DskipTests
```

### Iska Benefit Kya Hai?

Suppose MiniOrder project mein sirf Java source code change hua:

```text
src/main/java/com/miniorder/OrderService.java
```

Lekin `pom.xml` unchanged hai.

Toh Docker dependency download wali cached layer reuse kar sakta hai.

Isse Maven dependencies baar-baar download karne ki zaroorat kam ho sakti hai.

### Scenario 1 – Only Source Code Changed

```text
pom.xml       -> Unchanged
src/          -> Changed
```

Expected behaviour:

- Dependency layer cache reuse ho sakti hai.
- Source copy aur build layers dobara execute hongi.

### Scenario 2 – Maven Dependencies Changed

```text
pom.xml       -> Changed
src/          -> Unchanged
```

Expected behaviour:

- Dependency layer invalidate ho sakti hai.
- Maven dependencies dobara resolve/download hongi.
- Application build dobara execute hoga.

**Important:** Docker cache previous layers aur build inputs par depend karta hai. Cache reuse guaranteed nahi hai; build options, base image changes aur previous layer changes cache invalidate kar sakte hain.

---

## 31.7 .dockerignore – Unnecessary Files Exclude Karna

Docker build ke waqt Docker build context use karta hai.

Build context woh files aur directories hoti hain jo Docker build process ke liye available karayi jaati hain.

Agar project mein `.git`, `target`, logs aur IDE files hain, toh unhe build context mein bhejna unnecessary ho sakta hai.

Project root mein `.dockerignore` file create karo.

```dockerignore
# Git repository data.
.git
.gitignore

# Previously compiled artifacts.
target/

# IDE configuration.
.idea/
.vscode/
*.iml

# Application logs.
logs/
*.log

# Local environment files and secrets.
.env
.env.*

# Operating system generated files.
.DS_Store
Thumbs.db
```

### .dockerignore Ke Benefits

1. Build context size reduce hota hai.
2. Unnecessary files Docker build process mein nahi jaati.
3. Build performance improve ho sakti hai.
4. Accidental sensitive files include hone ka risk reduce hota hai.

**Important:** `.dockerignore` files ko build context se exclude karti hai. Agar Dockerfile kisi secret ko explicitly copy kar chuka hai, toh `.dockerignore` image se us secret ko remove nahi karegi.

Production secrets ke liye Docker BuildKit secrets aur runtime secret management use karna chahiye.

---

## 31.8 Production Optimization – Non-Root User

Default container processes kuch images mein root user ke under run ho sakte hain.

Production security ke liye application ko non-root user se run karna better hai.

Updated runtime stage:

```dockerfile
# ==========================================
# STAGE 2: RUNTIME
# ==========================================

# Java 17 runtime image.
FROM eclipse-temurin:17-jre

# Runtime working directory.
WORKDIR /app

# Copy application JAR from builder stage.
COPY --from=builder /app/target/*.jar app.jar

# Create a dedicated non-root application user.
RUN useradd --system --uid 10001 appuser

# Run application as non-root user.
USER 10001

# Document application port.
EXPOSE 8080

# Start Spring Boot application.
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Note:** Ye runtime stage pehle wale Dockerfile ke builder stage ke baad add hoga. Complete Dockerfile mein dono stages present hone chahiye.

### USER 10001 Ka Meaning

```dockerfile
USER 10001
```

Iska matlab container ke andar application process UID `10001` se execute hogi.

Benefits:

- Root privileges ki requirement reduce hoti hai.
- Container compromise hone par privileges limited rehte hain.
- Production security posture improve hota hai.

**Important:** Agar application ko kisi directory mein write permission chahiye, toh us directory ki ownership aur permissions non-root user ke according configure karni hongi.

---

## 31.9 Production Image Optimization – Expected Benefits

Suppose:

```text
Old Single-Stage Image = 850 MB
Multi-Stage Image      = 280 MB
```

Ye sirf illustrative values hain, actual image size base image, dependencies aur application ke according vary karega.

Potential benefits:

1. Faster image transfer.
2. Faster deployment.
3. Lower container registry storage.
4. Runtime image mein fewer unnecessary tools.
5. Reduced attack surface.
6. Cleaner separation between build and runtime.

Lekin image size kam karna hi final objective nahi hai.

Production image ke liye ye practices bhi important hain:

- Base image versions pin karna.
- Image vulnerability scanning.
- Dependency vulnerability management.
- Reproducible builds.
- Non-root user.
- Secrets ko image mein include na karna.
- Runtime resource limits configure karna.

---

## 31.10 MiniOrder Docker Image Build & Verification

Dockerfile aur `.dockerignore` create karne ke baad project root directory mein ye commands run kar sakte hain.

### Step 1 – Build Docker Image

```bash
docker build -t miniorder:1.0 .
```

Explanation:

| Part | Meaning |
|---|---|
| `docker build` | Docker image build karta hai |
| `-t` | Image ko name aur tag deta hai |
| `miniorder:1.0` | Image name aur version tag |
| `.` | Current directory ko build context banata hai |

### Step 2 – Check Image Size

```bash
docker images miniorder
```

Purpose:

MiniOrder image ka size, tag aur image ID check karna.

### Step 3 – Inspect Image Configuration

```bash
docker image inspect miniorder:1.0
```

Purpose:

Image ki metadata, layers, environment, user aur configuration inspect karna.

### Step 4 – Run Container

```bash
docker run -d \
  --name miniorder \
  -p 8080:8080 \
  miniorder:1.0
```

Explanation:

| Option | Purpose |
|---|---|
| `-d` | Detached mode |
| `--name` | Container name |
| `-p 8080:8080` | Host port ko container port se map karta hai |
| `miniorder:1.0` | Run karne wali image |

### Step 5 – Check Container Status

```bash
docker ps
```

Purpose:

Running containers check karna.

### Step 6 – Application Logs Check

```bash
docker logs miniorder
```

Purpose:

MiniOrder Spring Boot application ke startup logs aur runtime output inspect karna.

### Step 7 – Verify API

```bash
curl -v http://localhost:8080
```

Purpose:

Local host se application endpoint test karna.

**Note:** Actual API endpoint project ke configured routes ke according use karo. Agar Spring Security enabled hai, toh authentication ki requirement bhi ho sakti hai.

---

## 31.11 Senior Engineer Takeaways

1. JDK build ke liye aur runtime-only Java image application execute karne ke liye use hoti hai.
2. Single-stage build mein build tools aur source code final image mein reh sakte hain.
3. Multi-stage build build environment aur runtime environment separate karta hai.
4. `COPY --from=builder` sirf required artifacts copy karta hai.
5. `pom.xml` ko source code se pehle copy karne se dependency cache reuse improve ho sakta hai.
6. `.dockerignore` build context ko clean aur small rakhti hai.
7. Non-root user se application run karna production security improve karta hai.
8. Image size ke saath security scanning aur dependency management bhi important hai.
9. `-DskipTests` ko production test strategy ka replacement nahi samajhna chahiye.

**Final Production Principle:** Production Docker image mein sirf application run karne ke liye required components hone chahiye. Build tools, unnecessary files aur excessive privileges ko runtime image se eliminate karna chahiye.
