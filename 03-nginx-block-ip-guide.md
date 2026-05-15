# 🛡️ Nginx — วิธี Block IP และ Rate Limit (พร้อมตำแหน่งที่ต้องใส่ Code)

คู่มือนี้บอกชัดเจนว่าแต่ละ code ต้องเอาไปใส่ **ไฟล์ไหน บรรทัดไหน** ในโครงสร้างโปรเจกต์

---

## 📂 โครงสร้างไฟล์ Nginx ในโปรเจกต์

```
myproject/
└── nginx/
    ├── nginx.conf              ← main config (http block)
    ├── conf.d/
    │   └── default.conf        ← server block (route mapping)
    └── blocklist.conf          ← รายชื่อ IP ที่ถูก block ⭐ ไฟล์หลักของคู่มือนี้
```

ทั้ง 3 ไฟล์ถูก mount เข้า nginx container ผ่าน `docker-compose.yml`:

```yaml
nginx:
  volumes:
    - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    - ./nginx/conf.d:/etc/nginx/conf.d:ro
    - ./nginx/blocklist.conf:/etc/nginx/blocklist.conf:ro
```

---

## 🎯 Part 1: Block IP แบบรายชื่อ (Static Blocklist)

### Step 1.1: สร้างไฟล์ `nginx/blocklist.conf`

ไฟล์นี้คือ **ที่เก็บรายชื่อ IP ที่ต้องการ block** เพิ่ม/ลบที่นี่ที่เดียว

```nginx
# ============================================================
# nginx/blocklist.conf
# ============================================================
# รายชื่อ IP / Subnet ที่ถูก block
# เพิ่ม/ลบ IP ที่นี่ แล้วรัน: docker compose exec nginx nginx -s reload
# ============================================================

# --- IP เดี่ยว ---
deny 1.2.3.4;
deny 5.6.7.8;

# --- Block ทั้ง subnet (CIDR notation) ---
# deny 192.168.1.0/24;
# deny 10.0.0.0/8;

# --- IP ที่เคยโจมตี (ตัวอย่าง) ---
# deny 45.142.122.0/24;     # botnet range
# deny 185.220.100.0/22;    # Tor exit nodes

# --- Allow IP เฉพาะ (whitelist) ---
# allow 203.0.113.0/24;     # office network
# deny all;                 # ใช้คู่กับ allow เพื่อทำ whitelist เท่านั้น

# --- จบไฟล์ ---
```

### Step 1.2: บอก Nginx ให้โหลด blocklist

แก้ `nginx/nginx.conf` — เพิ่ม `include` ใน `http` block:

```nginx
# ============================================================
# nginx/nginx.conf
# ============================================================
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log /var/log/nginx/access.log main;
    sendfile on;
    keepalive_timeout 65;
    server_tokens off;

    # ⭐⭐⭐ ใส่บรรทัดนี้เพื่อให้ Nginx โหลด blocklist ⭐⭐⭐
    # ตำแหน่ง: ภายใน http { ... } ก่อน include conf.d/*.conf
    include /etc/nginx/blocklist.conf;

    # โหลด server block อื่นๆ
    include /etc/nginx/conf.d/*.conf;
}
```

> **สำคัญ:** บรรทัด `include /etc/nginx/blocklist.conf;` ต้องอยู่ใน `http { }` block และ **ก่อน** `include conf.d/*.conf` เพื่อให้ rule มีผลกับทุก server block ที่ตามมา

### Step 1.3: เพิ่ม/ลบ IP แล้ว reload

```bash
# 1. แก้ไขไฟล์ blocklist.conf บน VPS
nano nginx/blocklist.conf

# 2. ทดสอบ syntax ก่อน reload (สำคัญมาก!)
docker compose exec nginx nginx -t

# 3. ถ้า syntax OK ค่อย reload (ไม่ต้อง restart container)
docker compose exec nginx nginx -s reload

# 4. ทดสอบจากเครื่องอื่นว่า IP ถูก block จริง
curl -I http://yourdomain.com    # ถ้าเรียกจาก IP ที่ถูก block จะได้ 403
```

ทดสอบว่า IP ถูก block จาก log:

```bash
docker compose exec nginx tail -f /var/log/nginx/access.log | grep " 403 "
```

---

## 🎯 Part 2: Block IP แบบเงื่อนไข (ใส่ใน server block)

ถ้าต้องการ block เฉพาะบาง path เช่น `/api/admin` ห้ามเข้าจากภายนอก ให้ใส่ใน **`nginx/conf.d/default.conf`**:

```nginx
# ============================================================
# nginx/conf.d/default.conf
# ============================================================
upstream backend_api {
    server backend:8080;
}

upstream frontend_app {
    server frontend:80;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com;

    ssl_certificate /etc/nginx/ssl/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/yourdomain.com/privkey.pem;

    # ⭐ Block IP เฉพาะ path /api/admin
    location /api/admin {
        allow 203.0.113.0/24;     # อนุญาตเฉพาะ office network
        allow 127.0.0.1;
        deny all;                  # ปฏิเสธทุก IP ที่เหลือ

        proxy_pass http://backend_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /api/ {
        proxy_pass http://backend_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location / {
        proxy_pass http://frontend_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

> **หลักการ:** `allow` และ `deny` ทำงานตามลำดับ — เจอ rule ที่ match ก่อนใช้ตัวนั้น ดังนั้นต้องใส่ `allow` ก่อน `deny all`

---

## 🎯 Part 3: Rate Limiting (จำกัดจำนวน Request)

### Step 3.1: ประกาศ Zone ใน `nginx.conf`

แก้ `nginx/nginx.conf` ใน `http` block เพิ่มหลังบรรทัด `access_log`:

```nginx
http {
    # ... config เดิม ...

    access_log /var/log/nginx/access.log main;

    # ⭐⭐⭐ Rate limit zones — ใส่ตรงนี้ใน http block ⭐⭐⭐
    # zone "general": จำกัดทั่วไป 10 req/sec ต่อ IP
    limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;

    # zone "login": จำกัด login 5 req/min ต่อ IP (สำหรับ /api/login)
    limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;

    # zone "api": จำกัด API ทั่วไป 30 req/sec
    limit_req_zone $binary_remote_addr zone=api:10m rate=30r/s;

    # connection limit — จำกัด concurrent connection ต่อ IP
    limit_conn_zone $binary_remote_addr zone=addr:10m;

    # ----------------------------------------

    server_tokens off;
    include /etc/nginx/blocklist.conf;
    include /etc/nginx/conf.d/*.conf;
}
```

> **อธิบายตัวเลข:**
> - `10m` = ขนาด memory ที่ใช้เก็บ state (10MB เก็บได้ประมาณ 160,000 IP)
> - `rate=10r/s` = 10 request ต่อวินาที ต่อ IP

### Step 3.2: ใช้ Rate Limit ใน `conf.d/default.conf`

```nginx
# ============================================================
# nginx/conf.d/default.conf
# ============================================================
server {
    listen 443 ssl http2;
    server_name yourdomain.com;

    # ... ssl config ...

    # ⭐ จำกัด concurrent connection 10 ต่อ IP สำหรับทั้ง server
    limit_conn addr 10;

    # ⭐ Login endpoint — จำกัดเข้มงวด (5 ครั้งต่อนาที)
    location = /api/login {
        limit_req zone=login burst=2 nodelay;
        limit_req_status 429;            # response code เมื่อโดน block

        proxy_pass http://backend_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # ⭐ Register endpoint — จำกัดเข้มงวดเช่นกัน
    location = /api/register {
        limit_req zone=login burst=2 nodelay;
        limit_req_status 429;

        proxy_pass http://backend_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # ⭐ API ทั่วไป — limit ปานกลาง (30 r/s, burst 50)
    location /api/ {
        limit_req zone=api burst=50 nodelay;
        limit_req_status 429;

        proxy_pass http://backend_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # ⭐ Frontend static — limit หลวม (10 r/s, burst 20)
    location / {
        limit_req zone=general burst=20 nodelay;

        proxy_pass http://frontend_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

> **คำอธิบาย:**
> - `burst=2` = อนุญาตให้เกินได้ 2 request (queue ไว้แล้วทยอยปล่อย)
> - `nodelay` = ไม่ delay request ที่ queue ถ้าเต็มแล้วโดน 429 ทันที (responsive ขึ้น)
> - `limit_req_status 429` = response code "Too Many Requests" (default คือ 503)

---

## 🎯 Part 4: Block User-Agent ที่น่าสงสัย

### ใส่ใน `nginx/conf.d/default.conf` ภายใน `server { }` block

```nginx
server {
    listen 443 ssl http2;
    server_name yourdomain.com;

    # ⭐ Block scanner tools และ bot ที่ไม่พึงประสงค์
    if ($http_user_agent ~* (nikto|sqlmap|nmap|masscan|zgrab|nuclei|wpscan|acunetix|burp|havij|fimap|wget|libwww)) {
        return 444;     # 444 = close connection ไม่ตอบกลับ (anti-scanner)
    }

    # ⭐ Block User-Agent ว่าง
    if ($http_user_agent = "") {
        return 444;
    }

    # ⭐ Block HTTP method ที่ไม่ใช้
    if ($request_method !~ ^(GET|POST|PUT|DELETE|OPTIONS|HEAD)$) {
        return 405;
    }

    # ... location blocks ...
}
```

> ใช้ `444` แทน `403` เพราะ scanner จะตีความว่า "ไม่มี server" และยอมเลิก scan

---

## 🎯 Part 5: Block ตามประเทศ (GeoIP — Optional)

ต้องใช้ Nginx ที่มี module `ngx_http_geoip2_module` (ภาพ `nginx:alpine` ทั่วไปอาจไม่มี ต้อง build เอง หรือใช้ `openresty`)

### ตัวอย่างใน `nginx.conf`:

```nginx
http {
    # ... config เดิม ...

    geoip2 /etc/nginx/GeoLite2-Country.mmdb {
        $geoip2_country_code source=$remote_addr country iso_code;
    }

    map $geoip2_country_code $blocked_country {
        default 0;
        CN 1;      # บล็อกจีน (ตัวอย่าง)
        RU 1;      # บล็อกรัสเซีย
        KP 1;      # บล็อกเกาหลีเหนือ
    }

    # ... include conf.d ...
}
```

ใน `default.conf`:

```nginx
server {
    if ($blocked_country) {
        return 403;
    }

    # ... location blocks ...
}
```

---

## 🚀 Part 6: Workflow การ Block IP ใช้งานจริง

### Scenario 1: เห็น IP แปลกในล็อก ต้องการ block ทันที

```bash
# 1. ตรวจสอบให้แน่ใจว่าเป็น attacker จริง
docker compose exec nginx grep "^1.2.3.4" /var/log/nginx/access.log | tail -20

# 2. เพิ่มลงใน blocklist.conf
echo "deny 1.2.3.4;" >> nginx/blocklist.conf

# 3. ทดสอบ syntax
docker compose exec nginx nginx -t

# 4. Reload
docker compose exec nginx nginx -s reload

# 5. Commit ขึ้น git เพื่อเก็บประวัติ
git add nginx/blocklist.conf
git commit -m "block IP 1.2.3.4 - reason: brute force /api/login"
git push
```

### Scenario 2: หา Top IP โจมตีแล้ว block หลายตัวพร้อมกัน

```bash
# 1. หา top 10 IP ใน 1 ชม.
docker compose exec nginx awk '{print $1}' /var/log/nginx/access.log \
  | sort | uniq -c | sort -rn | head -10

# 2. ตัวอย่างผลลัพธ์
#   5234 1.2.3.4
#   3211 5.6.7.8
#   ...

# 3. เพิ่มทีละหลายตัวลง blocklist.conf
cat >> nginx/blocklist.conf << 'EOF'
deny 1.2.3.4;
deny 5.6.7.8;
deny 9.10.11.12;
EOF

# 4. Reload
docker compose exec nginx nginx -t && docker compose exec nginx nginx -s reload
```

### Scenario 3: Block subnet ทั้งช่วง (botnet)

```bash
# ตรวจดูว่า IP มาจาก subnet เดียวกันไหม
docker compose exec nginx awk '{print $1}' /var/log/nginx/access.log \
  | awk -F. '{print $1"."$2"."$3".0/24"}' | sort | uniq -c | sort -rn | head

# ถ้าเจอ subnet ที่ยิงเยอะ block ทั้ง /24
echo "deny 45.142.122.0/24;" >> nginx/blocklist.conf
docker compose exec nginx nginx -s reload
```

---

## 🔧 Part 7: Script Auto Block (Optional แต่มีประโยชน์มาก)

สร้างไฟล์ `scripts/auto-block.sh` ที่ตรวจ log แล้ว block IP ที่ทำผิดเกินเกณฑ์:

```bash
#!/bin/bash
# ============================================================
# scripts/auto-block.sh
# ใช้: เพิ่มใน crontab รันทุก 5 นาที
# ============================================================

PROJECT_DIR="/home/user/myproject"
BLOCKLIST="$PROJECT_DIR/nginx/blocklist.conf"
LOG_FILE="$PROJECT_DIR/nginx_logs/access.log"
THRESHOLD=100           # จำนวน request ต่อ 5 นาที ก่อน block
WINDOW="5 minutes ago"

cd "$PROJECT_DIR" || exit 1

# หา IP ที่ยิงเกิน threshold ใน window
SUSPECTS=$(awk -v d="$(date -d "$WINDOW" '+%d/%b/%Y:%H:%M')" \
    '$4 > "["d {print $1}' "$LOG_FILE" \
    | sort | uniq -c | sort -rn \
    | awk -v t=$THRESHOLD '$1 >= t {print $2}')

ADDED=0
for ip in $SUSPECTS; do
    # ข้ามถ้า IP นี้อยู่ใน blocklist แล้ว
    if grep -q "deny $ip;" "$BLOCKLIST"; then
        continue
    fi

    # ข้าม IP ของตัวเอง / private ranges
    case $ip in
        10.*|172.16.*|192.168.*|127.*) continue ;;
    esac

    echo "deny $ip;    # auto-blocked $(date +%Y-%m-%d_%H:%M)" >> "$BLOCKLIST"
    ADDED=$((ADDED+1))
    echo "[$(date)] Auto-blocked: $ip"
done

# Reload nginx ถ้ามีการเพิ่ม IP
if [ "$ADDED" -gt 0 ]; then
    docker compose exec -T nginx nginx -t 2>/dev/null && \
    docker compose exec -T nginx nginx -s reload 2>/dev/null
    echo "[$(date)] Reloaded nginx (blocked $ADDED IPs)"
fi
```

ตั้ง crontab ให้รันทุก 5 นาที:

```bash
chmod +x scripts/auto-block.sh
crontab -e
```

เพิ่มบรรทัด:

```
*/5 * * * * /home/user/myproject/scripts/auto-block.sh >> /home/user/myproject/auto-block.log 2>&1
```

---

## ⚠️ ข้อควรระวัง

| เรื่อง | คำอธิบาย |
|------|---------|
| **Reload ก่อน restart** | `nginx -s reload` ดีกว่า `restart` เพราะไม่ต้องตัด connection ที่กำลังทำงาน |
| **ทดสอบ syntax ก่อนเสมอ** | `nginx -t` ก่อน reload — ถ้า syntax ผิด nginx จะดับและเว็บล่ม |
| **อย่า block IP ตัวเอง** | ลองเช็ค `curl ifconfig.me` ก่อน block subnet ที่อาจรวม IP ของคุณ |
| **X-Real-IP / X-Forwarded-For** | ถ้าอยู่หลัง Cloudflare หรือ LB อื่น `$remote_addr` จะเป็น IP ของ proxy ไม่ใช่ client จริง ต้องใช้ `real_ip_header` module |
| **Backup ก่อนแก้** | `cp nginx/blocklist.conf nginx/blocklist.conf.bak` ก่อนทุกครั้งที่ edit เยอะๆ |
| **Commit ขึ้น Git** | ทุก blocklist update ควร commit เพื่อมีประวัติย้อนหลัง |

---

## 🧪 ทดสอบการ Block

### ทดสอบจาก IP ที่ถูก block ควรได้ 403

```bash
# จากเครื่องที่ IP ถูก block
curl -I https://yourdomain.com
# คาด: HTTP/2 403

# ดู error log
docker compose exec nginx tail -20 /var/log/nginx/error.log
```

### ทดสอบ Rate Limit

```bash
# ยิง request 30 ครั้งติดกัน ดู status code
for i in {1..30}; do
    curl -s -o /dev/null -w "%{http_code}\n" https://yourdomain.com/api/login
done
# คาด: เริ่มได้ 200 → กลายเป็น 429 หลังจากเกิน rate
```

### ทดสอบ Scanner Block

```bash
# จำลอง User-Agent ของ sqlmap
curl -A "sqlmap/1.7" https://yourdomain.com
# คาด: connection ถูก close (444)
```

---

## 📋 Cheat Sheet — คำสั่งที่ใช้บ่อย

```bash
# แก้ blocklist
nano nginx/blocklist.conf

# ทดสอบ syntax
docker compose exec nginx nginx -t

# Reload (ไม่ตัด connection)
docker compose exec nginx nginx -s reload

# Restart container (กรณีจำเป็น)
docker compose restart nginx

# ดู rule ที่กำลังใช้งาน
docker compose exec nginx nginx -T | grep -E "^deny|^allow"

# ดู log ที่ถูก block
docker compose exec nginx grep " 403 " /var/log/nginx/access.log | tail
docker compose exec nginx grep " 429 " /var/log/nginx/access.log | tail
docker compose exec nginx grep " 444 " /var/log/nginx/access.log | tail
```

---

## 📚 ไฟล์ที่เกี่ยวข้อง

- **`01-deploy-web-stepbystep.md`** — Setup โปรเจกต์ตั้งแต่ต้น
- **`02-log-monitoring-security.md`** — คำสั่งดู log และตรวจจับการโจมตี
