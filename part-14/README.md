# 37. Docker Compose Profiles

Real-world application mein Development, Testing aur Production environments ke liye alag-alag services ki zaroorat hoti hai.

Example: MiniOrder application.

- Development mein PostgreSQL, Redis aur pgAdmin chahiye.
- Testing mein PostgreSQL aur test-support services chahiye.
- Production mein MiniOrder API, PostgreSQL aur Redis chahiye, lekin pgAdmin nahi.

Agar hum har environment ke liye completely separate Compose file maintain karein, toh configuration duplication aur maintenance badh sakti hai.

Docker Compose Profiles isi problem ko solve karne mein help karte hain.

**Profile ka kaam:** Ek hi Compose configuration mein services ko groups mein organize karna aur required profile ke according unhe activate karna.

## 1. Docker Compose Profiles Kya Hain?

Docker Compose Profiles ek mechanism hai jiske through hum decide kar sakte hain ki particular environment ya use case mein kaunsi services start honi chahiye.

Example:

| Environment | Required Services |
|---|---|
| Development | API, PostgreSQL, Redis, pgAdmin |
| Testing | API, Test Database |
| Production | API, PostgreSQL, Redis |

Isse unnecessary services start karne ki zaroorat nahi padti.

## 2. Architecture Samjho

```text
              docker-compose.yml
             Common Configuration
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
         DEV         TEST        PROD
          |           |           |
          v           v           v
       API           API          API
       DB            Test DB      DB
       Redis                      Redis
       pgAdmin
```

Ek hi Compose configuration mein different profiles define kiye ja sakte hain.

## 3. Compose File Mein Profiles Define Karna

Example configuration:

File: `compose.yaml`

```yaml
services:

  # Main MiniOrder application.
  # No profile means this service starts by default.
  miniorder-api:
    image: miniorder:1.0
    ports:
      - "8080:8080"
    environment:
      DB_HOST: postgres
      DB_NAME: miniorder
      DB_USER: miniorder
      DB_PASSWORD: ${DB_PASSWORD}

  # PostgreSQL database.
  # No profile means this service starts by default.
  postgres:
    image: postgres:17
    environment:
      POSTGRES_DB: miniorder
      POSTGRES_USER: miniorder
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

  # Development-only database UI.
  pgadmin:
    image: dpage/pgadmin4
    profiles:
      - dev
    ports:
      - "5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_PASSWORD}

  # Redis cache.
  redis:
    image: redis:7
    profiles:
      - prod
      - dev

volumes:
  postgres_data:
```

### Configuration Explanation

| Service | Profile | Behaviour |
|---|---|---|
| `miniorder-api` | No profile | Default mein active |
| `postgres` | No profile | Default mein active |
| `pgadmin` | `dev` | Sirf dev profile mein |
| `redis` | `dev`, `prod` | Dev aur prod mein active |

**Important:** Jis service par `profiles` define nahi hai, woh default service hoti hai aur profile select kiye bina bhi start hoti hai.

### Important Dependency Behaviour

Suppose `miniorder-api` ko PostgreSQL ki zaroorat hai.

Agar API service default mein active hai aur PostgreSQL bhi default mein active hai, toh dono start ho sakti hain.

Lekin agar kisi default service ki dependency ek profiled service hai, toh profile activation aur dependency rules ko carefully design karna padta hai.

## 4. Profiles Execute Kaise Karte Hain?

### A. Default Execution

```bash
docker compose up -d
```

Profile ke bina default services start hongi.

Is example mein:

- MiniOrder API
- PostgreSQL

### B. Development Profile

```bash
docker compose --profile dev up -d
```

Default services ke saath `dev` profile ki services bhi activate hongi.

Is example mein:

- MiniOrder API
- PostgreSQL
- Redis
- pgAdmin

### C. Production Profile

```bash
docker compose --profile prod up -d
```

Default services ke saath `prod` profile ki services activate hongi.

Is example mein:

- MiniOrder API
- PostgreSQL
- Redis

### D. Multiple Profiles

```bash
docker compose --profile dev --profile test up -d
```

Multiple profiles activate kiye ja sakte hain.

Is case mein default services ke saath `dev` aur `test` dono profiles ki services activate hongi.

**Important:** Profiles additional services ko activate karte hain; woh automatically ek profile ko doosre profile se exclusive nahi banate. Agar multiple profiles activate karoge, toh un sabki eligible services start ho sakti hain.

### E. Specific Profile Service Run Karna

```bash
docker compose run pgadmin
```

Explicitly profiled service ko target karne par us service ka profile automatically enable ho sakta hai.

Isliye specific service run karte waqt uski dependencies aur configuration bhi verify karni chahiye.

### F. Active Services Verify Karna

```bash
docker compose config --services
```

Resolved Compose configuration ke services display karta hai.

Profiles ke saath active services inspect karne ke liye:

```bash
docker compose --profile dev config --services
```

Actual running containers check karne ke liye:

```bash
docker compose ps
```

## 5. Profiles vs Multiple Compose Files

| Feature | Compose Profiles | Multiple Compose Files |
|---|---|---|
| Configuration | Ek file mein service groups | Multiple files |
| Environment-specific services | Easy | Easy |
| Environment-specific settings override | Limited | More flexible |
| Configuration duplication | Kam ho sakti hai | Manage karna pad sakta hai |
| Complex deployments | Kabhi difficult | Zyada flexibility |

### Senior Engineer Perspective

Profiles aur multiple Compose files ek doosre ke alternatives nahi hain. Dono ko combine bhi kar sakte hain.

Example project structure:

```text
miniorder/
│
├── compose.yaml
├── compose.dev.yaml
├── compose.test.yaml
├── compose.prod.yaml
│
├── Dockerfile
└── .env
```

Responsibilities:

| File | Purpose |
|---|---|
| `compose.yaml` | Common configuration |
| `compose.dev.yaml` | Development overrides |
| `compose.test.yaml` | Testing overrides |
| `compose.prod.yaml` | Production overrides |

Development configuration run karna:

```bash
docker compose \
  -f compose.yaml \
  -f compose.dev.yaml \
  up -d
```

Production configuration run karna:

```bash
docker compose \
  -f compose.yaml \
  -f compose.prod.yaml \
  up -d
```

Yahan `-f` multiple Compose files specify karta hai. Files order mein merge hoti hain; later files earlier configuration ko override ya extend kar sakti hain.

**Architect Perspective:** Profiles tab useful hain jab environment ke according services activate/deactivate karni hon. Multiple Compose files tab useful hain jab environment-specific configuration, ports, resource limits, environment variables ya deployment settings bhi change karni hon.

## 6. Important Production Considerations

1. Development tools jaise pgAdmin ko production mein expose mat karo.
2. Production credentials Git repository mein commit mat karo.
3. Database volumes ko environment ke according manage karo.
4. `depends_on` alone application readiness guarantee nahi karta.
5. Production environment mein secrets, networking, backups aur monitoring separately plan karo.
6. Profile selection ko deployment process mein explicitly define karo.
7. Production deployment mein sirf required services activate karo.

### Security Warning

**Compose Profiles security boundary nahi hain.**

Profiles sirf service activation mechanism hain.

Agar kisi user ke paas Docker daemon control hai, toh woh profile selection se independent containers aur services manage kar sakta hai.

Production security ke liye separately implement karo:

- Least privilege
- Network isolation
- Secrets management
- Non-root containers
- Firewall rules
- Access control

---

## Quick Revision

| Concept | Important Point |
|---|---|
| Compose Profiles | Services ko groups mein organize karna |
| Default Services | Jin par profile defined nahi hai |
| `--profile dev` | Development services activate karna |
| `--profile prod` | Production services activate karna |
| Multiple Profiles | Ek saath multiple profile activate karna |
| Multiple Compose Files | Environment-specific configuration override |
| Security | Profiles security boundary nahi hain |

**Golden Rule:** Docker Compose Profiles ka use unnecessary services ko activate hone se rokne ke liye karo. Lekin environment-specific configuration aur production security ko separately design karo.
