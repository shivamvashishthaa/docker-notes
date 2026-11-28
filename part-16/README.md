# 39. Backup & Recovery

## 1. Backup aur Recovery kya hain?

**Backup:** Application ya database ke important data ki additional copy banana, taaki original data lost ya corrupt hone par use restore kiya ja sake.

**Recovery:** Backup se data ko wapas restore karke application ko operational condition mein lana.

Example: MiniOrder mein customers aur orders PostgreSQL database mein stored hain.

Suppose:

- Black server ka disk fail ho gaya.
- PostgreSQL container accidentally delete ho gaya.
- Database corrupt ho gaya.
- Developer ne galti se important records delete kar diye.

Agar backup available hai, toh hum data recover kar sakte hain.

**Production objective:** Data loss ko minimize karna aur application ko defined recovery time ke andar operational banana.

## 2. Docker Container vs Volume Backup

Sabse pehle ek important distinction samjho.

MiniOrder architecture:

```text
MiniOrder API Container
    |
    | Application code and runtime
    |
PostgreSQL Container
    |
    | PostgreSQL process
    |
Docker Volume
    |
    | Persistent database files
    |
Host Disk
```

Different Docker components ka data lifecycle:

| Component | Container delete hone par |
|---|---|
| Container writable layer | Normally delete ho jaati hai |
| Docker named volume | Normally survive karta hai |
| Bind mount data | Host directory mein rehta hai |
| Docker image | Container se independent rehti hai |

### Important distinction

**Volume survive karna backup hone ke barabar nahi hai.**

Agar PostgreSQL container delete ho jaata hai, toh named volume ka data normally available rehta hai.

Lekin agar Black server ka physical disk fail ho gaya, toh usi disk par stored Docker volume ka data bhi lost ho sakta hai.

Isliye production mein off-site backup zaroori hai.

## 3. Docker Volume Backup

Suppose PostgreSQL ka Docker volume hai:

```bash
miniorder_postgres_data
```

### Step 1: Volume inspect karo

```bash
docker volume inspect miniorder_postgres_data
```

Ye volume ki details aur mountpoint show karega.

### Step 2: Backup directory create karo

```bash
mkdir -p backup
```

- `mkdir` – directory create karta hai.
- `-p` – parent directories bhi create karta hai aur directory already exist hone par error avoid karta hai.
- `backup` – backup files store karne ki directory.

### Step 3: Volume archive create karo

```bash
docker run --rm \
  -v miniorder_postgres_data:/source:ro \
  -v "$PWD/backup:/backup" \
  alpine \
  tar -czf /backup/postgres-volume-backup.tar.gz -C /source .
```

Command breakdown:

| Command / Option | Purpose |
|---|---|
| `docker run` | Temporary container create aur run karta hai |
| `--rm` | Command complete hone par temporary container remove karta hai |
| `-v miniorder_postgres_data:/source:ro` | Volume ko container mein read-only mount karta hai |
| `-v "$PWD/backup:/backup"` | Host ki backup directory ko container mein mount karta hai |
| `alpine` | Lightweight Linux image |
| `tar` | Archive create karne ka utility |
| `-c` | New archive create |
| `-z` | gzip compression |
| `-f` | Archive filename specify |
| `-C /source` | Archive banane se pehle source directory change |
| `.` | Current source directory ke contents archive |

Backup file:

```text
backup/
    postgres-volume-backup.tar.gz
```

### Important production warning

Ye raw Docker volume archive example hai. Isse live PostgreSQL database ka consistent backup automatically guarantee nahi hota.

PostgreSQL data files backup karte waqt database write activity aur checkpoint/WAL consistency ko correctly handle karna zaroori hai.

Safer approaches:

- PostgreSQL-native logical backup using `pg_dump`.
- Physical backup using PostgreSQL-aware tools such as `pg_basebackup`.
- Properly coordinated offline volume backup.
- PostgreSQL WAL archiving with a base backup for PITR.

Production mein raw volume archive ko PostgreSQL-native backup ka replacement mat samjho.

## 4. PostgreSQL Backup – pg_dump

PostgreSQL ka logical backup lene ke liye `pg_dump` commonly use hota hai.

Example:

```bash
pg_dump -h localhost \
  -p 5432 \
  -U miniorder \
  -d miniorder \
  -F c \
  -f miniorder_backup.dump
```

### Command breakdown

| Option | Meaning |
|---|---|
| `pg_dump` | PostgreSQL database backup utility |
| `-h` | Database host |
| `-p` | PostgreSQL port |
| `-U` | Database username |
| `-d` | Database name |
| `-F c` | Custom archive format |
| `-f` | Backup output file |

Example configuration:

- Host: `localhost`
- Port: `5432`
- Database: `miniorder`
- User: `miniorder`
- Backup file: `miniorder_backup.dump`

### PostgreSQL container ke andar backup

Agar PostgreSQL container mein run ho raha hai aur `pg_dump` container ke andar available hai, toh example:

```bash
docker exec -t miniorder-db \
  pg_dump -U miniorder -d miniorder -F c \
  > miniorder_backup.dump
```

Explanation:

- `docker exec` – running container ke andar command execute karta hai.
- `-t` – pseudo-terminal allocate karta hai; is example mein output redirection ke liye strictly necessary nahi hai.
- `miniorder-db` – PostgreSQL container name.
- `pg_dump` – database backup utility.
- `>` – command output ko host par file mein redirect karta hai.

**Note:** Is example mein database container ke andar local connection settings ke according authentication available honi chahiye. Production mein host, port aur authentication configuration verify karo.

### Password security

Password command mein directly mat likho.

Avoid:

```bash
pg_dump -U miniorder -d miniorder --password=mysecret
```

Better options:

- Controlled `.pgpass` configuration with restricted permissions.
- Secure secret injection.
- Managed secret store.
- Proper PostgreSQL authentication configuration.

Backup files ko bhi sensitive data samajhna chahiye, kyunki unmein customer aur order information ho sakti hai.

## 5. PostgreSQL Restore – pg_restore

Suppose database accidentally delete ho gaya aur backup available hai.

Custom-format backup restore karne ke liye:

```bash
pg_restore \
  -h localhost \
  -p 5432 \
  -U miniorder \
  -d miniorder \
  --clean \
  --if-exists \
  miniorder_backup.dump
```

### Important options

| Option | Meaning |
|---|---|
| `pg_restore` | Custom-format backup restore utility |
| `-h` | Database host |
| `-p` | PostgreSQL port |
| `-U` | Database username |
| `-d` | Target database |
| `--clean` | Restore se pehle existing objects drop karne ki koshish |
| `--if-exists` | Object absent hone par drop error avoid |
| Backup filename | Source backup archive |

### Important warning

`--clean` existing database objects ko delete kar sakta hai.

Production mein restore se pehle:

1. Correct backup file verify karo.
2. Target database verify karo.
3. Existing data ka impact samjho.
4. Restore test environment mein perform karo.
5. Recovery successful hone ke baad application connectivity verify karo.

**Note:** `pg_restore` custom-format backup ke liye hai. Plain SQL backup ko generally `psql` se restore kiya jaata hai.

Example:

```bash
psql -h localhost -p 5432 -U miniorder -d miniorder < backup.sql
```

## 6. Backup Strategy – Production Approach

Production mein sirf ek backup banana sufficient nahi hai.

| Backup Type | Purpose |
|---|---|
| Full Backup | Complete database backup |
| Incremental Backup | Previous backup ke baad changed data ka backup |
| WAL Archiving | PostgreSQL transaction log segments preserve karna |
| Physical Backup | Database cluster ki physical files ka backup |
| Volume Backup | Persistent volume data ki copy |
| Off-site Backup | Separate machine ya location par backup copy |

### PostgreSQL WAL Archiving

WAL ka full form hai **Write-Ahead Logging**.

PostgreSQL transaction changes ko WAL mein record karta hai, taaki crash recovery aur database consistency maintain ki ja sake.

WAL archiving aur base backups ka combination **Point-in-Time Recovery (PITR)** support kar sakta hai.

Example:

```text
Base Backup
    |
    v
WAL Files
    |
    v
WAL Files
    |
    v
WAL Files
    |
    v
Database Failure at 4:00 PM
```

Suppose database 4:00 PM par corrupt ho gaya.

Agar valid base backup aur required WAL files available hain, toh database ko failure se pehle kisi selected point in time tak recover kiya ja sakta hai.

Example: 3:55 PM tak recovery possible ho sakti hai.

**Important:** PITR ke liye sirf WAL files sufficient nahi hain. Valid base backup, continuous required WAL sequence, correct configuration aur tested recovery process bhi zaroori hain.

### Off-site Backup

Suppose Black server ka disk fail ho gaya.

Agar backup bhi Black ke same disk par stored hai, toh backup bhi inaccessible ho sakta hai.

Isliye backup ko separate failure domain mein store karna chahiye:

- Remote backup server.
- Object storage.
- Separate cloud storage account.
- Geographically separate location.

Production backups ko encrypt karna aur access tightly restrict karna chahiye.

## 7. RPO aur RTO

Ye dono terms production engineering aur interviews mein bahut important hain.

### RPO – Recovery Point Objective

Maximum kitna data loss acceptable hai?

Example:

**RPO = 15 minutes**

Matlab failure hone par maximum 15 minutes ka data loss tolerate kar sakte hain.

Agar last recoverable backup/WAL point failure se 15 minutes se zyada purana hai, toh RPO violate ho sakta hai.

### RTO – Recovery Time Objective

System ko recover karne ke liye maximum kitna time acceptable hai?

Example:

**RTO = 1 hour**

Matlab failure ke baad application ko 1 hour ke andar operational condition mein restore karna hai.

### Example

| Metric | Target | Meaning |
|---|---|---|
| RPO | 15 minutes | Maximum acceptable data loss window |
| RTO | 1 hour | Maximum acceptable recovery time |

<pre>
RPO = How much data can we afford to lose?

RTO = How long can the system remain unavailable?
</pre>

**Important:** RPO aur RTO business requirements hain. Inke basis par backup frequency, replication, infrastructure aur recovery architecture decide kiya jaata hai.

## 8. Backup Retention Policy

Backup banana hi sufficient nahi hai. Humein ye bhi decide karna hota hai ki backups kitne time tak preserve karne hain.

Example retention policy:

| Backup | Retention |
|---|---|
| Daily backup | 7 days |
| Weekly backup | 4 weeks |
| Monthly backup | 12 months |

Ye sirf illustrative policy hai. Actual retention business requirements, compliance, storage cost aur recovery needs par depend karti hai.

Backup retention ke saath deletion policy aur access control bhi define karna chahiye.

## 9. Backup ki sabse important rule

**Backup successful hona aur recovery successful hona alag cheezein hain.**

Production mein regular restore testing karni chahiye.

Recommended approach:

1. Automated backup schedule.
2. Backup integrity verification.
3. Off-site backup storage.
4. Backup encryption.
5. Access control.
6. Retention policy.
7. Periodic restore drill.
8. Recovery time aur data loss measure karna.
9. Restore process document karna.

### MiniOrder Production Recovery Workflow

```text
Production Failure
       |
       v
Identify Failure
       |
       v
Select Valid Backup
       |
       v
Verify Backup Integrity
       |
       v
Restore PostgreSQL
       |
       v
Verify Database Data
       |
       v
Start MiniOrder API
       |
       v
Run Health Checks
       |
       v
Verify Order Creation
       |
       v
Application Recovered
```

## 10. Senior Engineer Key Takeaways

1. Docker container aur Docker volume alag concepts hain.
2. Container delete hone se named volume normally delete nahi hota.
3. Volume persistence backup ka replacement nahi hai.
4. PostgreSQL logical backup ke liye `pg_dump` useful hai.
5. Custom-format backup restore karne ke liye `pg_restore` use hota hai.
6. Large databases aur PITR ke liye physical backups aur WAL archiving important hain.
7. Backup off-site aur encrypted hona chahiye.
8. RPO data loss tolerance define karta hai.
9. RTO recovery time tolerance define karta hai.
10. Regular restore drills ke bina backup strategy incomplete hai.

**Golden Rule:** Backup tabhi useful hai jab failure ke waqt usse successfully restore karke application ko recover kiya ja sake.
