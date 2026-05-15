# 🔍 คำสั่งดู Log, ตรวจจับการโจมตี และ Rate Limiting

คู่มือสำหรับ monitor stack: **Svelte + Go (net/http) + PostgreSQL + Nginx** ที่รันด้วย Docker Compose

ชื่อ service ที่ใช้ในเอกสาร: `frontend`, `backend`, `db`, `nginx`

---

## 📜 Part 1: คำสั่งดู Log ใน Docker Compose

### 1.1 คำสั่งพื้นฐาน

```bash
docker compose logs                       # ดู log ทุก service
docker compose logs backend               # ดู log Go API
docker compose logs frontend              # ดู log Svelte container
docker compose logs nginx                 # ดู log reverse proxy
docker compose logs db                    # ดู log PostgreSQL
docker compose logs nginx backend         # หลาย service พร้อมกัน
```

### 1.2 ดูแบบ Real-time (Follow)

```bash
docker compose logs -f                          # follow ทุก service
docker compose logs -f backend                  # follow เฉพาะ Go API
docker compose logs -f nginx                    # follow nginx (ดู request เข้ามา)
docker compose logs -f --tail=50 backend        # 50 บรรทัดล่าสุดแล้ว follow ต่อ
docker compose logs -f backend nginx            # follow 2 service พร้อมกัน
```

> ออกจาก follow mode ด้วย **Ctrl+C**

### 1.3 ดูจำนวนบรรทัดที่กำหนด

```bash
docker compose logs --tail=100 backend          # 100 บรรทัดล่าสุด
docker compose logs --tail=500 nginx            # 500 บรรทัดล่าสุด
docker compose logs -n 200 backend              # เหมือน --tail=200 (shortcut)
docker compose logs --tail=all backend          # ทั้งหมด (ระวัง terminal ค้าง)
```

### 1.4 ดู Log ตามช่วงเวลา

```bash
docker compose logs --since 10m backend                  # 10 นาทีที่ผ่านมา
docker compose logs --since 1h nginx                     # 1 ชั่วโมงที่ผ่านมา
docker compose logs --since 24h backend                  # 24 ชั่วโมง
docker compose logs --since 2026-05-16 backend           # ตั้งแต่วันที่
docker compose logs --since 2026-05-16T10:00 backend     # ตั้งแต่เวลา
docker compose logs --until 30m nginx                    # ก่อนหน้า 30 นาทีที่แล้ว
docker compose logs --since 2h --until 1h nginx          # ช่วง 2-1 ชั่วโมงก่อน
```

### 1.5 แสดง Timestamp

```bash
docker compose logs -t backend                           # มี timestamp
docker compose logs -t -f --tail=100 backend             # combo debug
```

### 1.6 บันทึก Log ลงไฟล์

```bash
docker compose logs --no-color backend > backend.log
docker compose logs --no-color --since 24h nginx > nginx-24h.log
docker compose logs --no-color backend 2>&1 | tee backend.log
```

---

## 🔎 Part 2: ค้นหาใน Log ด้วย grep

### 2.1 ค้นหา Error ใน Go Backend

```bash
# error ทั่วไป
docker compose logs backend | grep -i error
docker compose logs backend | grep -iE "panic|fatal|error"

# Go-specific patterns
docker compose logs backend | grep -i "goroutine"        # ดู stack trace
docker compose logs backend | grep -E "panic:"           # panic events
docker compose logs backend | grep "log.Fatal"           # fatal logs

# DB connection errors (lib/pq)
docker compose logs backend | grep -iE "pq:|connection refused|EOF"

# JWT errors (golang-jwt/jwt/v5)
docker compose logs backend | grep -iE "token|jwt|unauthorized|expired"
```

### 2.2 ค้นหาใน Nginx Access Log

```bash
# ดู access log โดยตรงจาก nginx container
docker compose exec nginx tail -f /var/log/nginx/access.log
docker compose exec nginx tail -100 /var/log/nginx/access.log

# HTTP status codes
docker compose exec nginx grep ' 500 ' /var/log/nginx/access.log    # 500 errors
docker compose exec nginx grep ' 404 ' /var/log/nginx/access.log    # 404 not found
docker compose exec nginx grep -E ' (4[0-9]{2}|5[0-9]{2}) ' /var/log/nginx/access.log

# 401/403 (auth failures)
docker compose exec nginx grep -E ' (401|403) ' /var/log/nginx/access.log
```

### 2.3 ค้นหา Real-time พร้อม grep

```bash
# สำคัญ: ต้องใส่ --line-buffered ตอน pipe กับ -f
docker compose logs -f backend | grep --line-buffered -iE "error|panic"
docker compose logs -f nginx | grep --line-buffered " 500 "

# ดู error เฉพาะ endpoint /api/login
docker compose logs -f nginx | grep --line-buffered "POST /api/login"
```

### 2.4 ค้นหา PostgreSQL Log

```bash
docker compose logs db | grep -i error
docker compose logs db | grep -i "fatal\|panic"
docker compose logs db | grep -i "authentication failed"       # ผู้ใช้ login ผิด
docker compose logs db | grep -i "deadlock"                    # database deadlock
```

### 2.5 นับจำนวน Event

```bash
# นับ error ใน 1 ชม.
docker compose logs --since 1h backend | grep -ic error

# นับ login attempt
docker compose logs --since 24h nginx | grep -c "POST /api/login"

# นับ request ต่อ status code
docker compose exec nginx awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn
```

---

## 🚨 Part 3: ตรวจจับสัญญาณการโจมตี

### 3.1 ตรวจ Brute Force ที่ Login (สำคัญสำหรับระบบที่ใช้ JWT)

```bash
# Top 20 IP ที่ยิง /api/login มากสุดใน 1 ชม.
docker compose exec nginx sh -c "awk '\$7 ~ /\/api\/login/' /var/log/nginx/access.log" \
  | awk '{print $1}' | sort | uniq -c | sort -rn | head -20

# IP ที่ได้ 401 บ่อย (login failed)
docker compose exec nginx grep "POST /api/login" /var/log/nginx/access.log \
  | grep " 401 " | awk '{print $1}' | sort | uniq -c | sort -rn | head -20

# ดูจาก backend log โดยตรง (ถ้า Go log JWT errors)
docker compose logs --since 1h backend | grep -iE "invalid token|unauthorized" \
  | grep -oE "[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+" | sort | uniq -c | sort -rn | head -20
```

### 3.2 ตรวจ DDoS / Request Flood

```bash
# Top 20 IP ที่ส่ง request เยอะสุด 1 ชม.
docker compose exec nginx awk -v d="$(date -d '1 hour ago' '+%d/%b/%Y:%H')" \
  '$4 > "["d {print $1}' /var/log/nginx/access.log \
  | sort | uniq -c | sort -rn | head -20

# Top 20 IP รวม (ทั้งหมด)
docker compose exec nginx awk '{print $1}' /var/log/nginx/access.log \
  | sort | uniq -c | sort -rn | head -20

# จำนวน request ต่อนาที (ดู spike)
docker compose exec nginx awk '{print substr($4,2,17)}' /var/log/nginx/access.log \
  | sort | uniq -c | tail -30

# Top URL ที่ถูกยิงบ่อย
docker compose exec nginx awk '{print $7}' /var/log/nginx/access.log \
  | sort | uniq -c | sort -rn | head -20
```

### 3.3 ตรวจ User-Agent ที่น่าสงสัย (Scanner/Bot)

```bash
# scanner tools ที่นิยม
docker compose exec nginx grep -iE "nikto|sqlmap|nmap|masscan|zgrab|nuclei|wpscan|acunetix|burp|httpx" /var/log/nginx/access.log

# User-Agent ว่าง หรือ python/curl (อาจเป็น bot)
docker compose exec nginx grep -E '"-"$|"python|"curl|"Go-http-client' /var/log/nginx/access.log \
  | awk '{print $1}' | sort | uniq -c | sort -rn | head -10
```

### 3.4 ตรวจ Web Attack Patterns ใน URL

```bash
# SQL Injection
docker compose exec nginx grep -iE "union.*select|or.*1=1|';--|/\*|xp_cmdshell|sleep\(|benchmark\(" /var/log/nginx/access.log

# XSS
docker compose exec nginx grep -iE "<script|javascript:|onerror=|onload=|alert\(|document\.cookie" /var/log/nginx/access.log

# Path traversal / LFI
docker compose exec nginx grep -E "\.\./|/etc/passwd|/proc/self|\.\.%2f|%2e%2e" /var/log/nginx/access.log

# Common scanner paths (มักโดนยิง)
docker compose exec nginx grep -iE "/\.env|/\.git|/wp-admin|/wp-login|/phpmyadmin|/admin\.php|/config\.php" /var/log/nginx/access.log

# Command injection
docker compose exec nginx grep -E ";.*sh|\|.*sh|\\\$\(|wget |curl .*\\|" /var/log/nginx/access.log
```

### 3.5 ตรวจ Resource Abuse

```bash
# CPU/RAM ของแต่ละ container
docker stats --no-stream

# Container ไหนใช้ทรัพยากรเยอะผิดปกติ?
docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"

# จำนวน connection ปัจจุบัน
sudo ss -s
sudo ss -tn state established | wc -l

# Top source IP ที่ยัง connect อยู่
sudo ss -tn state established | awk 'NR>1 {print $4}' | cut -d: -f1 \
  | sort | uniq -c | sort -rn | head -20
```

### 3.6 ตรวจ UFW Block Log

```bash
# ดู block events
sudo grep "UFW BLOCK" /var/log/ufw.log | tail -50

# Top IP ที่ถูก block
sudo grep "UFW BLOCK" /var/log/ufw.log | grep -oE "SRC=[0-9.]+" \
  | cut -d= -f2 | sort | uniq -c | sort -rn | head -20

# Real-time
sudo tail -f /var/log/ufw.log | grep "UFW BLOCK"
```

> ต้องเปิด UFW logging ก่อน: `sudo ufw logging on`

### 3.7 ตรวจ PostgreSQL ว่าโดนยิงไหม

```bash
# Authentication failures
docker compose logs db | grep "authentication failed" | tail -50

# Connection ที่ถูกปฏิเสธ
docker compose logs db | grep -i "rejected\|refused"

# Slow queries (อาจบ่งบอก DoS ผ่าน query หนัก)
docker compose logs db | grep -i "duration:" | awk '{print $NF, $0}' | sort -rn | head -20
```

---

## 🛡️ Part 4: Rate Limiting และการ Block

> สำหรับ Nginx blocklist + rate limit แบบละเอียดดูที่ **`03-nginx-block-ip-guide.md`**

### 4.1 Rate Limit ที่ UFW (Network layer)

```bash
sudo ufw limit 22/tcp                       # SSH (กัน brute force SSH)
```

> ไม่แนะนำ limit port 80/443 ที่ UFW เพราะจะตัดผู้ใช้จริงด้วย ให้ใช้ Nginx rate limit แทน

### 4.2 Block IP ด้วย UFW (Host level)

```bash
# Block IP เดียว
sudo ufw insert 1 deny from 1.2.3.4

# Block subnet
sudo ufw insert 1 deny from 1.2.3.0/24

# Block IP เฉพาะ port
sudo ufw insert 1 deny from 1.2.3.4 to any port 80

# ดู rule ทั้งหมด พร้อมเลข
sudo ufw status numbered

# ลบ rule ตามเลข
sudo ufw delete <number>

# ลบ rule ตาม pattern
sudo ufw delete deny from 1.2.3.4
```

### 4.3 ติดตั้ง Fail2ban (กัน brute force หลายชั้น)

```bash
sudo apt update && sudo apt install fail2ban -y
sudo nano /etc/fail2ban/jail.local
```

เนื้อหา `/etc/fail2ban/jail.local`:

```ini
[DEFAULT]
bantime = 1h
findtime = 10m
maxretry = 5
backend = systemd

# ป้องกัน SSH
[sshd]
enabled = true
port = 22
maxretry = 3
bantime = 24h

# ป้องกัน Nginx (login brute force ที่ /api/login)
[nginx-login]
enabled = true
filter = nginx-login
port = http,https
logpath = /home/user/myproject/nginx_logs/access.log
maxretry = 5
findtime = 5m
bantime = 1h

# กัน scanner ยิง URL ที่ไม่มี
[nginx-noscript]
enabled = true
filter = nginx-noscript
port = http,https
logpath = /home/user/myproject/nginx_logs/access.log
maxretry = 6
```

สร้าง filter `/etc/fail2ban/filter.d/nginx-login.conf`:

```ini
[Definition]
failregex = ^<HOST> .* "POST /api/login.*" 401
ignoreregex =
```

สร้าง filter `/etc/fail2ban/filter.d/nginx-noscript.conf`:

```ini
[Definition]
failregex = ^<HOST> .*GET.*(\.php|\.asp|\.exe|\.pl|\.cgi|\.scgi|wp-admin|wp-login|phpmyadmin)
ignoreregex =
```

เปิดใช้งาน:

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status                       # ดู jail ทั้งหมด
sudo fail2ban-client status sshd                  # ดูรายละเอียด
sudo fail2ban-client status nginx-login           # ดู login attack
sudo fail2ban-client set sshd unbanip 1.2.3.4     # ปลด ban
sudo fail2ban-client set sshd banip 1.2.3.4       # ban manual
```

---

## 📊 Part 5: คำสั่ง Monitor อื่นๆ

### 5.1 สถานะ Container

```bash
docker compose ps                                 # สถานะทั้งหมด
docker compose top backend                        # process ภายใน backend
docker compose events                             # event real-time
docker stats                                      # CPU/RAM real-time
docker stats --no-stream backend nginx db         # snapshot ครั้งเดียว
```

### 5.2 เข้าไปใน Container

```bash
docker compose exec backend sh                    # เข้า Go container (alpine)
docker compose exec nginx sh                      # เข้า Nginx
docker compose exec db psql -U myapp_user myapp_db    # เข้า PostgreSQL
docker compose exec db sh                         # shell ของ DB container

# ดู log file ภายใน nginx แบบ real-time
docker compose exec nginx tail -f /var/log/nginx/access.log
docker compose exec nginx tail -f /var/log/nginx/error.log
```

### 5.3 ดู Network ของ Host

```bash
sudo ss -tlnp                                     # port ที่เปิดบน host
sudo ss -tan                                      # connection ทั้งหมด
sudo ss -tn state established                     # เฉพาะ established

# Top IP ที่กำลัง connect
sudo ss -tn state established | awk 'NR>1 {print $4}' | cut -d: -f1 \
  | sort | uniq -c | sort -rn | head -20
```

### 5.4 สุขภาพระบบ

```bash
df -h                                             # disk usage
docker system df                                  # docker ใช้พื้นที่เท่าไหร่
free -h                                           # memory
uptime                                            # load average
top -bn1 | head -20                               # process ที่ใช้ CPU เยอะ
```

### 5.5 PostgreSQL Monitoring

```bash
# ดู connection ปัจจุบันใน DB
docker compose exec db psql -U myapp_user -d myapp_db -c \
  "SELECT pid, usename, client_addr, state, query_start, query FROM pg_stat_activity;"

# ดูจำนวน connection แต่ละ state
docker compose exec db psql -U myapp_user -d myapp_db -c \
  "SELECT state, count(*) FROM pg_stat_activity GROUP BY state;"

# ขนาด database
docker compose exec db psql -U myapp_user -d myapp_db -c \
  "SELECT pg_size_pretty(pg_database_size('myapp_db'));"

# Kill connection ที่ค้าง
docker compose exec db psql -U myapp_user -d myapp_db -c \
  "SELECT pg_terminate_backend(<pid>);"
```

---

## 🎯 Combo คำสั่งตอน Incident Response

```bash
# ===== 1. ดูภาพรวมก่อน =====
docker compose ps && docker stats --no-stream

# ===== 2. ดู error 1 ชม. ล่าสุดของทุก service =====
docker compose logs --since 1h backend | grep -iE "error|panic|fatal" | tail -50
docker compose logs --since 1h nginx | tail -50
docker compose logs --since 1h db | grep -iE "error|fatal" | tail -20

# ===== 3. หา IP ที่ยิงมากผิดปกติ =====
docker compose exec nginx awk '{print $1}' /var/log/nginx/access.log \
  | sort | uniq -c | sort -rn | head -10

# ===== 4. ดูว่า IP น่าสงสัยทำอะไรบ้าง =====
docker compose exec nginx grep "^1.2.3.4" /var/log/nginx/access.log | tail -30

# ===== 5. Block ทันที =====
sudo ufw insert 1 deny from 1.2.3.4
# หรือเพิ่มใน nginx blocklist (ดูไฟล์ที่ 3) แล้ว reload
docker compose exec nginx nginx -s reload

# ===== 6. ถ้าหนักมาก: ปิดเฉพาะ endpoint ที่ถูกยิง =====
# แก้ nginx config, comment location /api/login ออกชั่วคราว
docker compose exec nginx nginx -s reload

# ===== 7. ถ้าหนักจริงๆ: ปิดเว็บชั่วคราว =====
docker compose stop nginx
```

---

## 📝 Tips สำคัญ

### Best Practices

| Do ✅ | Don't ❌ |
|------|---------|
| ใช้ `--tail` จำกัดบรรทัดเสมอ | `docker compose logs` เปล่า ๆ บน container ที่รันนาน |
| Log Go backend เป็น JSON (เช่นใช้ `slog`) | Log แบบ plain text ที่ parse ยาก |
| ตั้ง `max-size` ใน logging driver | ปล่อย log โตจน disk เต็ม |
| ใช้ `--line-buffered` กับ grep + `-f` | คาดหวังให้ pipe + follow output ทันที |
| Backup DB ทุกวัน (cron + pg_dump) | พึ่ง volume อย่างเดียว |
| ใช้ Nginx + UFW + Fail2ban ร่วมกัน | พึ่งระบบเดียว |
| Block IP ทดสอบใน firewall ก่อน enforce | Block IP ตัวเองจน lock out |

### ตั้ง Log Rotation ที่ Docker

ใน `docker-compose.yml` ทุก service ควรมี:

```yaml
    logging:
      driver: "json-file"
      options:
        max-size: "10m"     # แต่ละไฟล์ไม่เกิน 10MB
        max-file: "5"       # เก็บ 5 ไฟล์ (รวม ~50MB)
```

### ตั้ง Nginx Log Rotation

สร้าง `/etc/logrotate.d/docker-nginx`:

```
/home/user/myproject/nginx_logs/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0644 root root
    sharedscripts
    postrotate
        docker compose exec nginx nginx -s reopen 2>/dev/null || true
    endscript
}
```

---

## 🔗 Tools เสริมที่แนะนำ

- **Uptime Kuma** — Self-hosted uptime monitoring (ส่ง alert ถ้าเว็บล่ม)
- **GoAccess** — Real-time web log analyzer (ดูสวยใน terminal)
- **Grafana + Loki + Promtail** — Centralized log aggregation
- **CrowdSec** — IPS/IDS รุ่นใหม่กว่า Fail2ban มี community blocklist
- **Wazuh** — SIEM open-source (เหมาะกับโปรเจกต์ GRINDSTONE)

## 📚 ไฟล์ที่เกี่ยวข้อง

- **`01-deploy-web-stepbystep.md`** — ขั้นตอน deploy ตั้งแต่ต้น
- **`03-nginx-block-ip-guide.md`** — รายละเอียดการ block IP และ rate limit ผ่าน Nginx
