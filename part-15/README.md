

# 38. Production Deployment & Rollback

## 1. Production Deployment kya hota hai?

Jab hum apni application ka naya version production server par release karte hain, use **Production Deployment** kehte hain.

Example: MiniOrder ka current version `1.0` hai. Developer ne kuch improvements kiye:

- Order API performance improve ki.
- Existing bug fix kiya.
- New validation add ki.

Ab humein MiniOrder ka version `1.1` production server par deploy karna hai.

Lekin deployment ke dauraan ek problem aa sakti hai:

**Naya version deploy hone ke baad application crash ho gayi toh?**

Isi situation ko handle karne ke liye humein ek proper **Rollback Strategy** chahiye.

## 2. Versioned Docker Images

![images](../images/1.jpeg)


Production mein har release ki separate Docker image maintain karni chahiye.

Example:

| Release | Docker Image |
|---|---|
| Old release | `miniorder:1.0` |
| New release | `miniorder:1.1` |
| Future release | `miniorder:1.2` |

Iska fayda:

- Old version available rehta hai.
- New release independently deploy hoti hai.
- Failure hone par previous stable version deploy kar sakte hain.
- Deployment history maintain karna easy hota hai.

**Important:** Production mein sirf `latest` tag par depend nahi karna chahiye. Explicit version tags use karo. Better reproducibility ke liye image digest bhi record kiya ja sakta hai.

## 3. Basic Production Deployment Workflow

Suppose Black server par MiniOrder version `1.0` running hai.

Ab humein version `1.1` deploy karna hai.

### Step 1: New image pull karo

```bash
docker pull username/miniorder:1.1
```

Explanation:

- `docker pull` – Docker Registry se image download karta hai.
- `username/miniorder` – Docker repository.
- `1.1` – image ka version tag.

### Step 2: Existing container stop karo

```bash
docker stop miniorder-api
```

Ye running container ko gracefully stop karne ki koshish karta hai. Docker pehle SIGTERM bhejta hai aur grace period ke baad zaroorat padne par SIGKILL bhej sakta hai.

### Step 3: Old container remove karo

```bash
docker rm miniorder-api
```

Ye stopped container ko remove karta hai.

**Note:** Container remove karne se uske writable layer ka data lose ho sakta hai. Persistent data ke liye Docker volumes ya external storage use karna chahiye.

### Step 4: New container start karo

```bash
docker run -d \
  --name miniorder-api \
  --restart unless-stopped \
  -p 8080:8080 \
  username/miniorder:1.1
```

Explanation:

| Option | Purpose |
|---|---|
| `docker run` | New container create aur start karta hai |
| `-d` | Detached mode mein background mein run karta hai |
| `--name` | Container ka naam set karta hai |
| `--restart unless-stopped` | Container exit hone par restart policy apply karta hai |
| `-p 8080:8080` | Host port 8080 ko container port 8080 se map karta hai |
| `username/miniorder:1.1` | Deploy hone wali image |

### Step 5: Deployment verify karo

```bash
docker ps
docker logs --tail 100 miniorder-api
docker inspect miniorder-api
```

Application endpoint bhi verify karo:

```bash
curl -v http://localhost:8080
```

Actual endpoint application ke configured routes par depend karega.

**Important:** Ye basic Recreate deployment example hai. Ismein downtime ho sakta hai. Actual production mein environment variables, secrets, networks, volumes, health checks aur resource limits bhi preserve karne padte hain.

## 4. Rollback kya hota hai?

Suppose version `1.1` deploy karne ke baad:

- API errors increase ho gaye.
- Order creation fail hone laga.
- Application response time bahut badh gaya.
- Health checks fail hone lage.

Ab humein previous stable version `1.0` par return karna hai.

Is process ko **Rollback** kehte hain.

Deployment flow:

```text
Version 1.0
   |
   | Stable production
   v
Deploy Version 1.1
   |
   | Application failure
   v
Rollback
   |
   v
Version 1.0
   |
   | Previous stable version restored
   v
Production verified
```

Rollback ke liye previous image available honi chahiye:

```bash
docker pull username/miniorder:1.0
```

Uske baad previous container configuration ke saath version `1.0` deploy karna hoga.

**Important:** Rollback ka matlab sirf old image start karna nahi hai. Environment variables, secrets, network configuration, volume mounts, port mappings aur database compatibility bhi verify karni hoti hai.

## 5. Deployment Strategies

Production mein application deploy karne ki multiple strategies hoti hain.

### A. Recreate Deployment

![images](../images/2.2.jpeg)

Is strategy mein old application ko stop karke new version start kiya jata hai.

Process:

1. Old container stop karo.
2. Old container remove karo.
3. New image se container start karo.
4. Application health verify karo.

Advantages:

- Simple deployment process.
- Kam additional resources required.
- Small applications ke liye easy to manage.

Disadvantages:

- Downtime ho sakta hai.
- Deployment ke dauraan API temporarily unavailable ho sakti hai.
- New version fail hone par rollback karna pad sakta hai.

### B. Rolling Deployment

![images](../images/3.jpeg)

Suppose MiniOrder ke 3 instances running hain:

- Instance 1
- Instance 2
- Instance 3

Ab version `1.1` deploy karna hai.

Ek-ek karke instances update kiye jaate hain, jabki remaining healthy instances traffic serve karte rehte hain.

Example:

```text
Initial State:

Instance 1 -> Version 1.0
Instance 2 -> Version 1.0
Instance 3 -> Version 1.0

Step 1:

Instance 1 -> Version 1.1
Instance 2 -> Version 1.0
Instance 3 -> Version 1.0

Step 2:

Instance 1 -> Version 1.1
Instance 2 -> Version 1.1
Instance 3 -> Version 1.0

Step 3:

Instance 1 -> Version 1.1
Instance 2 -> Version 1.1
Instance 3 -> Version 1.1
```

Har updated instance ko healthy verify karne ke baad next instance update kiya jata hai.

Advantages:

- Minimal downtime possible.
- Gradual deployment.
- Deployment ke dauraan healthy instances traffic serve karte rehte hain.
- Recreate deployment ke comparison mein availability better ho sakti hai.

Disadvantages:

- Multiple instances aur load balancer/orchestrator required ho sakte hain.
- Old aur new versions kuch samay tak simultaneously run karte hain.
- Database aur API compatibility maintain karni padti hai.
- Deployment process comparatively complex hota hai.

**Important:** Sirf multiple Docker containers run karne se automatic rolling deployment nahi hota. Iske liye traffic management aur deployment orchestration bhi chahiye.

### C. Blue-Green Deployment

![images](../images/4.jpeg)

Is strategy mein do separate production environments hote hain:

- **Blue:** Current production version.
- **Green:** New application version.

Suppose Blue environment par MiniOrder `1.0` running hai.

Ab Green environment par MiniOrder `1.1` deploy karenge.

Process:

1. Blue environment production traffic serve karega.
2. Green environment par version `1.1` deploy karenge.
3. Green application ko test karenge.
4. Health checks aur smoke tests execute karenge.
5. Successful hone par load balancer/proxy ka traffic Green par switch kar denge.
6. Problem hone par traffic wapas Blue par switch kar sakte hain.

Example:

```text
Before Deployment:

Users
  |
  v
Load Balancer
  |
  v
Blue Environment
MiniOrder 1.0

Green Environment
MiniOrder 1.1 (Testing)


After Successful Deployment:

Users
  |
  v
Load Balancer
  |
  v
Green Environment
MiniOrder 1.1

Blue Environment
MiniOrder 1.0 (Rollback Ready)
```

Advantages:

- Fast traffic rollback.
- Production traffic switch karne se pehle testing.
- Old environment temporarily available rehta hai.
- Release risk reduce ho sakta hai.

Disadvantages:

- Additional infrastructure resources required.
- Database compatibility carefully manage karni padti hai.
- Session management aur background jobs ka coordination zaroori hai.
- Traffic switch ke baad bhi old environment par in-flight requests ho sakti hain.

**Important:** Blue-Green deployment mein application traffic switch karna relatively fast ho sakta hai, lekin database schema aur data changes automatically rollback nahi hote.

## 6. Database Migration ka Risk

Ye ek bahut important Senior Engineer concept hai.

Suppose MiniOrder version `1.1` mein database column rename kar diya:

```sql
ALTER TABLE orders
RENAME COLUMN status TO order_status;
```

Ab agar application `1.1` fail ho jaaye aur hum application version `1.0` par rollback karein, toh old application `status` column expect karegi.

Lekin database mein `status` column ab exist nahi karta.

Result:

**Application rollback hone ke baad bhi application fail ho sakti hai.**

Isliye application rollback aur database rollback ko alag-alag plan karna zaroori hai.

### Solution: Expand-and-Contract Migration

Expand-and-Contract ek database migration strategy hai jo old aur new application versions ke beech backward compatibility maintain karne mein help karti hai.

Typical process:

**Step 1: Expand**

Pehle backward-compatible database changes karo.

Example: Existing `status` column ko remove karne ke bajaye new `order_status` column add karo.

```sql
ALTER TABLE orders
ADD COLUMN order_status VARCHAR(50);
```

**Step 2: Deploy Compatible Application**

New application ko deploy karo jo migration strategy ke according old aur new schema ke saath safely work kar sake.

**Step 3: Data Migration**

Existing records ka data new column mein migrate karo.

```sql
UPDATE orders
SET order_status = status
WHERE order_status IS NULL;
```

**Step 4: Verify Compatibility**

Verify karo ki application expected data read/write kar rahi hai aur old application version bhi required compatibility period mein kaam kar sakta hai.

**Step 5: Contract**

Jab confirm ho jaaye ki old application ko purane column ki zaroorat nahi hai, tab old column remove kar sakte hain.

```sql
ALTER TABLE orders
DROP COLUMN status;
```

**Important:** Expand-and-Contract migration mein old column ko tabhi remove karna chahiye jab old application versions, rollback requirements aur data migration completely verify ho chuke hon.

Database changes ke liye backup, migration testing aur recovery plan bhi zaroori hai.

## 7. Production Deployment Checklist

Deployment se pehle:

- [ ] Versioned Docker image available hai.
- [ ] Image Registry par published hai.
- [ ] Image tag/digest verify kiya hai.
- [ ] Configuration aur secrets verified hain.
- [ ] Database migration reviewed hai.
- [ ] Backward compatibility checked hai.
- [ ] Health checks configured hain.
- [ ] Logs aur metrics monitoring available hai.
- [ ] Previous stable image available hai.
- [ ] Backup aur recovery plan ready hai.
- [ ] Deployment strategy selected hai.

Deployment ke baad:

- [ ] Application health verify ki hai.
- [ ] Important API endpoints test kiye hain.
- [ ] Order creation flow verify kiya hai.
- [ ] Error rate aur response time monitor kiya hai.
- [ ] Database connectivity verify ki hai.
- [ ] Rollback procedure ready hai.

## 8. Senior Engineer Key Takeaways

1. Production deployment mein versioned Docker images maintain karni chahiye.
2. `latest` tag par blindly depend nahi karna chahiye.
3. Recreate deployment simple hai, lekin downtime ho sakta hai.
4. Rolling deployment mein instances gradually update hote hain.
5. Blue-Green deployment mein traffic switch karke release aur rollback manage kiya ja sakta hai.
6. Application rollback aur database rollback alag concerns hain.
7. Expand-and-Contract migration backward compatibility maintain karne mein help karti hai.
8. Health checks, monitoring aur rollback planning deployment ka integral part hain.

**Golden Rule:** Production deployment ka objective sirf new version release karna nahi, balki application availability, data consistency aur recovery capability maintain karna bhi hai.
