# 🚀 Deploy Svelte + Go + PostgreSQL ขึ้น Docker Compose จนเว็บออนไลน์ได้

คู่มือ step-by-step สำหรับ deploy โปรเจกต์เว็บ stack:
- **Frontend:** Svelte + JavaScript + Bootstrap
- **Backend:** Go (Standard Library `net/http`, `lib/pq`, `golang-jwt/jwt/v5`)
- **Database:** PostgreSQL
- **Reverse Proxy:** Nginx (สำหรับ block IP และ rate limit)
- **Deploy:** Docker Compose

---

## 📂 โครงสร้างโปรเจกต์ที่แนะนำ

```
myproject/
├── docker-compose.yml
├── .env
├── .gitignore
├── .dockerignore
│
├── frontend/                  # Svelte app
│   ├── Dockerfile
│   ├── package.json
│   ├── vite.config.js
│   ├── src/
│   └── public/
│
├── backend/                   # Go API
│   ├── Dockerfile
│   ├── go.mod
│   ├── go.sum
│   ├── main.go
│   └── ...
│
├── nginx/                     # Reverse proxy
│   ├── nginx.conf
│   ├── conf.d/
│   │   └── default.conf
│   └── blocklist.conf         # IP ที่ถูก block (ไฟล์แยก)
│
└── postgres/
    └── init.sql               # (Optional) schema เริ่มต้น
```

---

## 📋 สิ่งที่ต้องเตรียมก่อนเริ่ม

- [ ] VPS ติดตั้ง Docker + Docker Compose v2 เรียบร้อย
- [ ] SSH access ไปยัง VPS
- [ ] Source code ครบทั้ง frontend และ backend
- [ ] (Optional) Domain ที่จะใช้
- [ ] เปิด port 80, 443 ใน firewall ของผู้ให้บริการ VPS (Sundae Cloud panel)

---

## Step 1: เตรียม Dockerfile สำหรับ Frontend (Svelte)

สร้างไฟล์ `frontend/Dockerfile` (multi-stage build เพื่อให้ image เล็ก):

```dockerfile
# === Stage 1: Build Svelte app ===
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files ก่อนเพื่อใช้ cache
COPY package*.json ./
RUN npm ci

# Copy source แล้ว build
COPY . .
RUN npm run build

# === Stage 2: Serve static files ด้วย Nginx ภายใน ===
FROM nginx:alpine

# Copy built files จาก stage แรก
COPY --from=builder /app/dist /usr/share/nginx/html
# ถ้าใช้ SvelteKit adapter-static เปลี่ยน /app/dist เป็น /app/build

# Config Nginx สำหรับ SPA (ให้ทุก route fallback กลับไปที่ index.html)
RUN echo 'server { \
    listen 80; \
    root /usr/share/nginx/html; \
    index index.html; \
    location / { try_files $uri $uri/ /index.html; } \
}' > /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

> **หมายเหตุ:** Path output ของ Svelte ขึ้นกับ adapter — ถ้าใช้ Vite ปกติ = `dist/`, ถ้าใช้ SvelteKit + `adapter-static` = `build/`

---

## Step 2: เตรียม Dockerfile สำหรับ Backend (Go)

สร้างไฟล์ `backend/Dockerfile`:

```dockerfile
# === Stage 1: Build Go binary ===
FROM golang:1.23-alpine AS builder

WORKDIR /app

# Install git (lib/pq บางครั้งต้องใช้ตอน go mod download)
RUN apk add --no-cache git ca-certificates

# Copy go.mod/go.sum แยกเพื่อใช้ cache layer
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Build เป็น static binary (ไม่พึ่งพา libc ของ host)
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o /app/server .

# === Stage 2: Minimal runtime image ===
FROM alpine:3.19

# ติดตั้ง ca-certificates สำหรับ HTTPS outbound calls และ tzdata
RUN apk add --no-cache ca-certificates tzdata && \
    addgroup -S app && adduser -S app -G app

WORKDIR /app

# Copy binary จาก builder
COPY --from=builder /app/server /app/server

# Run as non-root user
USER app

EXPOSE 8080
CMD ["/app/server"]
```

> เปลี่ยน port `8080` ให้ตรงกับที่ `main.go` ของ Big listen อยู่จริง

---

## Step 3: สร้าง `.dockerignore`

สร้างที่ root ของโปรเจกต์ และในแต่ละ subfolder

**Root `.dockerignore`:**
```
.git
.gitignore
.env
.env.*
*.md
.vscode
.idea
```

**`frontend/.dockerignore`:**
```
node_modules
dist
build
.svelte-kit
.env
.env.*
npm-debug.log
.DS_Store
```

**`backend/.dockerignore`:**
```
*.log
.env
.env.*
tmp/
bin/
vendor/
```

---

## Step 4: สร้าง `docker-compose.yml`

ที่ root ของโปรเจกต์:

```yaml
services:
  # ========== DATABASE ==========
  db:
    image: postgres:16-alpine
    container_name: myapp-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./postgres/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - backend-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 10s
      timeout: 5s
      retries: 5
    # ไม่ expose port ออกไป internet — เข้าได้เฉพาะใน docker network

  # ========== BACKEND (Go API) ==========
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: myapp-backend
    restart: unless-stopped
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      DB_NAME: ${DB_NAME}
      JWT_SECRET: ${JWT_SECRET}
      PORT: 8080
    expose:
      - "8080"
    depends_on:
      db:
        condition: service_healthy
    networks:
      - backend-net
      - frontend-net
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "5"

  # ========== FRONTEND (Svelte static build) ==========
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: myapp-frontend
    restart: unless-stopped
    expose:
      - "80"
    networks:
      - frontend-net
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "5"

  # ========== REVERSE PROXY (Nginx) ==========
  nginx:
    image: nginx:alpine
    container_name: myapp-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/blocklist.conf:/etc/nginx/blocklist.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
      - nginx_logs:/var/log/nginx
    depends_on:
      - backend
      - frontend
    networks:
      - frontend-net
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "5"

networks:
  backend-net:
    driver: bridge
    internal: false   # backend ต้องเรียก external API ได้ (เช่น LLM)
  frontend-net:
    driver: bridge

volumes:
  postgres_data:
  nginx_logs:
```

> **จุดสำคัญ:**
> - DB ไม่มี `ports:` แปลว่าเข้าไม่ได้จากภายนอก ปลอดภัยขึ้นมาก
> - Backend ใช้ `expose:` ไม่ใช่ `ports:` — เข้าได้แค่จาก nginx
> - มี healthcheck ที่ DB และ `depends_on: condition: service_healthy` กัน backend start ก่อน DB พร้อม
> - แยก network เป็น 2 อัน: frontend-net (nginx + frontend + backend) และ backend-net (backend + db)

---

## Step 5: สร้างไฟล์ `.env`

ที่ root ของโปรเจกต์:

```env
# Database
DB_USER=myapp_user
DB_PASSWORD=<strong-random-password-here>
DB_NAME=myapp_db

# JWT (สำหรับ golang-jwt/jwt/v5)
JWT_SECRET=<random-string-อย่างน้อย-32-ตัวอักษร>
```

วิธี generate JWT secret แบบสุ่ม:

```bash
openssl rand -base64 48
# หรือ
head -c 48 /dev/urandom | base64
```

⚠️ **ห้าม commit `.env` ขึ้น Git เด็ดขาด** เพิ่มลง `.gitignore`:

```
.env
.env.local
.env.*.local
```

---

## Step 6: ตัวอย่างการเรียก DB ใน Go (อ้างอิงสำหรับ Big)

ใน `backend/main.go` ให้อ่าน env variable แทน hardcode:

```go
package main

import (
    "database/sql"
    "fmt"
    "log"
    "net/http"
    "os"

    _ "github.com/lib/pq"
)

func main() {
    connStr := fmt.Sprintf(
        "host=%s port=%s user=%s password=%s dbname=%s sslmode=disable",
        os.Getenv("DB_HOST"),
        os.Getenv("DB_PORT"),
        os.Getenv("DB_USER"),
        os.Getenv("DB_PASSWORD"),
        os.Getenv("DB_NAME"),
    )

    db, err := sql.Open("postgres", connStr)
    if err != nil {
        log.Fatal("Cannot open DB:", err)
    }
    defer db.Close()

    if err := db.Ping(); err != nil {
        log.Fatal("Cannot ping DB:", err)
    }
    log.Println("✅ Database connected")

    // CORS middleware (ถ้าจำเป็น เพราะ frontend/backend อยู่ domain เดียวกัน อาจไม่ต้องใช้)
    mux := http.NewServeMux()
    mux.HandleFunc("/api/health", func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte(`{"status":"ok"}`))
    })

    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }
    log.Printf("🚀 Server listening on :%s", port)
    log.Fatal(http.ListenAndServe(":"+port, mux))
}
```

> หมายเหตุ: เนื่องจาก frontend และ backend จะอยู่ใต้ domain เดียวกัน (ผ่าน Nginx) ไม่ต้องห่วงเรื่อง CORS

---

## Step 7: สร้างไฟล์ Nginx config (พื้นฐาน)

> รายละเอียดทั้งหมดของ Nginx + วิธี block IP อยู่ในไฟล์ **`03-nginx-block-ip-guide.md`** แยกต่างหาก

สร้างไฟล์ `nginx/nginx.conf` แบบเรียบง่ายก่อน (ค่อยไปอ่านไฟล์ที่ 3 เพื่อเพิ่ม block IP):

```nginx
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
    server_tokens off;     # ซ่อน Nginx version

    # โหลด blocklist (ดูไฟล์ที่ 3)
    include /etc/nginx/blocklist.conf;

    include /etc/nginx/conf.d/*.conf;
}
```

สร้าง `nginx/conf.d/default.conf`:

```nginx
upstream backend_api {
    server backend:8080;
}

upstream frontend_app {
    server frontend:80;
}

server {
    listen 80;
    server_name _;

    # API routes ส่งไป backend Go
    location /api/ {
        proxy_pass http://backend_api;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # ที่เหลือส่งไป frontend Svelte
    location / {
        proxy_pass http://frontend_app;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

สร้างไฟล์ `nginx/blocklist.conf` ว่างไว้ก่อน (รายละเอียดในไฟล์ที่ 3):

```nginx
# Empty blocklist - see 03-nginx-block-ip-guide.md
```

---

## Step 8: อัปโหลดโปรเจกต์ขึ้น VPS

### วิธีที่แนะนำ: ใช้ Git

```bash
# บน local: push ขึ้น GitHub (private repo)
git add .
git commit -m "Initial deploy setup"
git push origin main

# บน VPS
ssh user@your-vps-ip
cd /home/user
git clone https://github.com/yourname/myproject.git
cd myproject

# สร้าง .env ใหม่บน VPS (ไม่ใช่ copy จาก local)
nano .env
```

### หรือใช้ rsync

```bash
rsync -avz --progress \
  --exclude 'node_modules' \
  --exclude '.git' \
  --exclude '.env' \
  --exclude 'frontend/dist' \
  ./myproject/ user@your-vps-ip:/home/user/myproject/
```

---

## Step 9: Build และ Start บน VPS

```bash
cd /home/user/myproject

# Build images และ start ในโหมด background
docker compose up -d --build

# ตรวจสอบว่า container ทั้งหมด running
docker compose ps

# ดู log ทุก service เพื่อเช็คว่าไม่มี error ตอน startup
docker compose logs --tail=100 -f
```

ที่ควรเห็น:
- `myapp-db` — `Up (healthy)`
- `myapp-backend` — `Up` พร้อม log `✅ Database connected`
- `myapp-frontend` — `Up`
- `myapp-nginx` — `Up`

---

## Step 10: ตั้งค่า UFW Firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow 22/tcp     # SSH
sudo ufw allow 80/tcp     # HTTP
sudo ufw allow 443/tcp    # HTTPS

# Rate limit SSH (block IP ที่ลอง connect เกิน 6 ครั้งใน 30 วินาที)
sudo ufw limit 22/tcp

sudo ufw enable
sudo ufw status verbose
```

⚠️ **เตือน:** Docker จะ bypass UFW ถ้าใช้ `ports:` ใน compose file ดังนั้นใน setup นี้:
- DB ไม่มี `ports:` → ปลอดภัย
- Backend ใช้ `expose:` → ปลอดภัย
- เฉพาะ Nginx ที่มี `ports: 80, 443` ซึ่งเป็นสิ่งที่เราต้องการ

---

## Step 11: ผูก Domain (ถ้ามี)

ที่ DNS provider:

| Type | Name | Value          |
|------|------|----------------|
| A    | @    | your.vps.ip    |
| A    | www  | your.vps.ip    |

ทดสอบ:
```bash
dig yourdomain.com +short
```

---

## Step 12: ติดตั้ง HTTPS ด้วย Let's Encrypt (Certbot)

### วิธีที่ 1: ใช้ Certbot บน host (ง่ายสุดสำหรับเริ่มต้น)

```bash
# หยุด nginx container ชั่วคราว
docker compose stop nginx

# ติดตั้ง certbot บน host
sudo apt install certbot -y

# ขอ certificate (standalone mode)
sudo certbot certonly --standalone -d yourdomain.com -d www.yourdomain.com

# copy cert เข้า nginx folder
sudo cp -r /etc/letsencrypt/live/yourdomain.com /home/user/myproject/nginx/ssl/
sudo cp -r /etc/letsencrypt/archive/yourdomain.com /home/user/myproject/nginx/ssl/
sudo chown -R $USER:$USER /home/user/myproject/nginx/ssl
```

อัปเดต `nginx/conf.d/default.conf` เพิ่ม HTTPS:

```nginx
# Redirect HTTP → HTTPS
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    return 301 https://$host$request_uri;
}

# HTTPS server
server {
    listen 443 ssl http2;
    server_name yourdomain.com www.yourdomain.com;

    ssl_certificate /etc/nginx/ssl/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/yourdomain.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location /api/ {
        proxy_pass http://backend_api;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://frontend_app;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Restart:
```bash
docker compose up -d
```

### Auto-renew certificate

```bash
# เพิ่ม cron job
sudo crontab -e
```

เพิ่มบรรทัด:
```
0 3 * * * certbot renew --quiet --pre-hook "cd /home/user/myproject && docker compose stop nginx" --post-hook "cd /home/user/myproject && docker compose start nginx"
```

---

## Step 13: ทดสอบเว็บ

```bash
# จาก local
curl -I https://yourdomain.com
curl https://yourdomain.com/api/health
```

ควรได้ HTTP 200 และ JSON `{"status":"ok"}`

---

## ✅ Checklist หลัง Deploy

- [ ] `docker compose ps` แสดงทุก container เป็น `Up`
- [ ] เข้าหน้าเว็บผ่าน HTTPS ได้
- [ ] `/api/health` ตอบกลับ 200
- [ ] DB ไม่ expose port ออก internet (ลอง `nmap -p 5432 yourdomain.com` จากเครื่องอื่น ต้องไม่เปิด)
- [ ] UFW เปิดอยู่ และเปิดแค่ 22, 80, 443
- [ ] `.env` ไม่อยู่ใน Git
- [ ] JWT secret เป็นค่าสุ่มยาว ≥ 32 ตัวอักษร
- [ ] DB password เป็นรหัสยาก
- [ ] ตั้ง log rotation แล้ว
- [ ] อ่านไฟล์ `03-nginx-block-ip-guide.md` และตั้ง blocklist + rate limit

---

## 🔧 คำสั่งจัดการที่ใช้บ่อย

```bash
# Restart service เฉพาะ
docker compose restart backend
docker compose restart nginx

# Update code แล้ว rebuild
git pull
docker compose up -d --build backend     # rebuild เฉพาะ backend
docker compose up -d --build frontend    # rebuild เฉพาะ frontend

# Reload nginx config ไม่ต้อง restart container
docker compose exec nginx nginx -s reload

# Backup database
docker compose exec db pg_dump -U myapp_user myapp_db > backup_$(date +%Y%m%d).sql

# Restore database
cat backup.sql | docker compose exec -T db psql -U myapp_user myapp_db

# เข้าไปดูข้อมูลใน DB
docker compose exec db psql -U myapp_user -d myapp_db
```

---

## 🆘 Troubleshooting

| ปัญหา | คำสั่ง/วิธีตรวจสอบ |
|------|------------------|
| Backend ดับทันที | `docker compose logs backend` — มักเป็นปัญหา connect DB |
| `Cannot ping DB` | เช็คว่า DB healthy: `docker compose ps` |
| Frontend แสดงหน้าขาว | `docker compose logs frontend` + เช็ค build output |
| API เรียกไม่ได้ผ่าน nginx | `docker compose logs nginx` + เช็ค upstream |
| 502 Bad Gateway | Backend ดับ — `docker compose restart backend` |
| SSL ไม่ทำงาน | `docker compose exec nginx nginx -t` |

---

## 📚 ไฟล์ที่เกี่ยวข้อง

- **`02-log-monitoring-security.md`** — คำสั่งดู log และตรวจจับการโจมตี
- **`03-nginx-block-ip-guide.md`** — วิธี block IP ผ่าน Nginx + ที่จะเอา code ไปใส่ตรงไหน
