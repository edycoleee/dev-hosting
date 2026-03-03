# Perjalanan Setup Nginx Reverse Proxy + Cloudflare Tunnel

> Studi kasus: RSUD Sulfat — multi-app di satu server Ubuntu, satu domain, tanpa IP publik statis.

---

## Gambaran Arsitektur

```
Internet
   │
   ▼
Cloudflare Edge (SSL/TLS)
   │  (Cloudflare Tunnel - QUIC/HTTP2)
   ▼
cloudflared (Docker container)
   │  (HTTP, internal Docker network)
   ▼
nginx reverse-proxy (Docker container)  ← port 172.17.0.1:8080
   │
   ├── rsudsulfat.site        → attendance-frontend + attendance-backend
   ├── wa.rsudsulfat.site     → wa-gateway
   ├── klinik.rsudsulfat.site → klinik-frontend + klinik-backend
   └── booking.rsudsulfat.site → (coming soon)
```

**Prinsip utama:**
- Tidak ada port 80/443 yang dibuka ke internet langsung
- SSL ditangani sepenuhnya oleh Cloudflare — nginx hanya HTTP
- Satu nginx menangani semua subdomain via `server_name`
- Setiap app berjalan di Docker network terpisah, nginx disambungkan ke semua

---

## Fase 1 — Persiapan & Simulasi Lokal

### Struktur folder

```
nginx-reverse/
├── reverse-proxy/
│   ├── docker-compose.yml
│   ├── nginx.conf
│   └── html/
│       └── test.html
├── attendance/
│   ├── docker-compose.yml
│   └── html/index.html
├── klinik/
│   ├── docker-compose.yml
│   └── html/index.html
└── wa-gateway/
    ├── docker-compose.yml
    └── mock-api/default.conf
```

### Konsep simulasi

Sebelum app nyata siap, setiap app di-mock menggunakan **nginx alpine sederhana** yang hanya mengembalikan halaman HTML statis atau JSON. Ini memungkinkan reverse proxy ditest lebih dulu tanpa harus menunggu backend benar-benar selesai.

Contoh mock untuk attendance:
```yaml
# attendance/docker-compose.yml
services:
  attendance-frontend:
    image: nginx:alpine
    networks:
      - attendance_app_net
    volumes:
      - ./html:/usr/share/nginx/html:ro

networks:
  attendance_app_net:
    name: attendance_app_net
```

---

## Fase 2 — Docker Network Design

### Masalah yang diselesaikan

Setiap app berjalan di network Docker terpisah agar **saling terisolasi**. Nginx reverse proxy perlu terhubung ke **semua** network agar bisa mem-proxy request ke tiap app.

```
attendance_app_net  ←──┐
wa_gateway_app_net  ←──┤── reverse-proxy (nginx)
klinik_app_net      ←──┤
reverse-proxy_proxy_net ←─ (internal network nginx sendiri)
```

### Konfigurasi docker-compose reverse-proxy

```yaml
networks:
  proxy_net:
    driver: bridge          # network internal nginx sendiri
  attendance_net:
    external: true
    name: attendance_app_net
  wa_net:
    external: true
    name: wa_gateway_app_net
  klinik_net:
    external: true
    name: klinik_app_net
```

> **Penting:** `external: true` berarti network sudah dibuat oleh docker-compose app lain. Jalankan app-nya dulu sebelum menjalankan reverse-proxy.

---

## Fase 3 — Konfigurasi nginx.conf

### Pola dasar reverse proxy per subdomain

```nginx
server {
  listen 80;
  server_name wa.rsudsulfat.site;

  # Docker internal DNS — resolve nama container saat request, bukan saat startup
  resolver 127.0.0.11 valid=10s ipv6=off;

  location /api/ {
    set $upstream "wa-gateway:8000";   # pakai variable agar tidak error saat container mati
    proxy_pass http://$upstream/api/;
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $http_cf_connecting_ip;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

### Kenapa `set $upstream` bukan langsung `proxy_pass http://wa-gateway:8000`?

Nginx me-resolve hostname di `proxy_pass` **saat startup**. Jika container belum jalan, nginx **gagal start**. Dengan `set $upstream`, resolve dilakukan **saat request datang** — nginx tetap jalan meski upstream sedang down.

### Multi-server dalam satu nginx.conf

Satu file `nginx.conf` bisa punya banyak `server {}` block. Nginx memilih block yang tepat berdasarkan `server_name` yang cocok dengan header `Host` dari request.

```nginx
server { server_name rsudsulfat.site; ... }        # SERVER 1
server { server_name wa.rsudsulfat.site; ... }     # SERVER 2
server { server_name klinik.rsudsulfat.site; ... } # SERVER 3
```

### Header Cloudflare

Karena traffic datang via Cloudflare, IP asli pengunjung ada di header `CF-Connecting-IP`, bukan di `$remote_addr` (yang adalah IP Cloudflare):

```nginx
proxy_set_header X-Real-IP        $http_cf_connecting_ip;
proxy_set_header CF-Connecting-IP $http_cf_connecting_ip;
```

---

## Fase 4 — Setup Cloudflare Tunnel

### Mengapa Cloudflare Tunnel?

| Cara tradisional | Cloudflare Tunnel |
|---|---|
| Butuh IP publik statis | Tidak perlu IP publik |
| Buka port 80/443 di firewall | Tidak ada port yang dibuka |
| SSL manual (Let's Encrypt dll) | SSL otomatis oleh Cloudflare |
| Rentan DDoS langsung ke IP | IP server tersembunyi |

### Cara kerja tunnel

```
cloudflared → outbound QUIC → Cloudflare Edge → Internet
```

`cloudflared` membuat koneksi **keluar** (outbound) ke Cloudflare. Tidak ada koneksi masuk ke server. Ini yang membuat tidak perlu port forwarding atau IP publik.

### Menjalankan cloudflared via Docker

```bash
docker run -d \
  --name cloudflared \
  --restart unless-stopped \
  cloudflare/cloudflared:latest \
  tunnel --no-autoupdate run --token <TOKEN>
```

Token didapat dari Cloudflare Zero Trust Dashboard saat membuat tunnel.

### Integrasi ke docker-compose

Untuk memastikan cloudflared selalu terhubung ke network nginx dan restart bersama:

```yaml
# reverse-proxy/docker-compose.yml
services:
  cloudflared:
    container_name: cloudflared
    image: cloudflare/cloudflared:latest
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TOKEN}
    networks:
      - proxy_net
    depends_on:
      - nginx

  nginx:
    container_name: reverse-proxy
    ...
```

Token disimpan di file `.env`:
```
CLOUDFLARE_TOKEN=eyJhIjoiYjdi...
```

---

## Fase 5 — Troubleshooting Port Binding

### Masalah #1: `invalid hostPort: 127.0.0.1`

**Penyebab:** Format ports salah — hanya menulis `- 127.0.0.1:8080` tanpa port container.

```yaml
# ❌ Salah
ports:
  - 127.0.0.1:8080

# ✅ Benar
ports:
  - "127.0.0.1:8080:80"
```

---

### Masalah #2: Error 502 Bad Gateway

**Penyebab:** nginx bind ke `127.0.0.1:8080` (loopback host), tapi cloudflared dikonfigurasi ke `http://172.17.0.1:8080`.

Dari dalam Docker container, `127.0.0.1` merujuk ke **container itu sendiri**, bukan ke host. Untuk menjangkau host dari container, harus menggunakan IP Docker bridge gateway yaitu `172.17.0.1`.

```bash
# Cek IP gateway Docker dari dalam container
docker inspect cloudflared | grep '"Gateway"'
# Output: "Gateway": "172.17.0.1"
```

**Solusi:** Ubah port binding nginx dari `127.0.0.1` ke `172.17.0.1`:

```yaml
# ❌ Tidak bisa dijangkau cloudflared container
ports:
  - "127.0.0.1:8080:80"

# ✅ Bisa dijangkau cloudflared container
ports:
  - "172.17.0.1:8080:80"
```

**Verifikasi:**
```bash
ss -tlnp | grep 8080
# Harus tampil: LISTEN 172.17.0.1:8080
```

---

### Masalah #3: Subdomain `DNS_PROBE_FINISHED_NXDOMAIN`

**Penyebab:** Cache DNS lokal di komputer/browser masih menyimpan hasil lama.

**Cloudflare Tunnel** membuat DNS record otomatis saat hostname ditambahkan — tidak perlu tambah manual di DNS Cloudflare. Tapi propagasi butuh beberapa menit.

**Verifikasi dari server:**
```bash
dig wa.rsudsulfat.site +short
# Harus tampil IP Cloudflare (104.21.x.x atau 172.67.x.x)
```

**Solusi flush DNS lokal:**
```bash
# Linux
sudo resolvectl flush-caches

# Windows
ipconfig /flushdns

# Chrome/Edge
# Buka: chrome://net-internals/#dns → Clear host cache
```

---

## Fase 6 — Konfigurasi Public Hostname di Cloudflare

Di **Zero Trust → Networks → Tunnels → Configure → Public Hostname**, tambahkan satu entri per subdomain:

| Subdomain | Domain | Type | URL |
|---|---|---|---|
| _(kosong)_ | `rsudsulfat.site` | HTTP | `172.17.0.1:8080` |
| `wa` | `rsudsulfat.site` | HTTP | `172.17.0.1:8080` |
| `klinik` | `rsudsulfat.site` | HTTP | `172.17.0.1:8080` |

> Semua subdomain diarahkan ke **port yang sama** karena nginx yang memisahkan berdasarkan `server_name`.

Setelah disimpan, `cloudflared` akan log:
```
INF Updated to new configuration config="{"ingress":[
  {"hostname":"rsudsulfat.site","service":"http://172.17.0.1:8080"},
  {"hostname":"wa.rsudsulfat.site","service":"http://172.17.0.1:8080"},
  {"hostname":"klinik.rsudsulfat.site","service":"http://172.17.0.1:8080"},
  {"service":"http_status:404"}
]}"
```

---

## Verifikasi Akhir

```bash
# Test semua endpoint dari server
curl -siL https://rsudsulfat.site/ | head -3
curl -siL https://wa.rsudsulfat.site/health | head -3
curl -siL https://klinik.rsudsulfat.site/health | head -3

# Semua harus return HTTP/2 200
```

```bash
# Cek status container
docker compose ps

# Expected output:
# cloudflared    Up    ...
# reverse-proxy  Up (healthy)   172.17.0.1:8080->80/tcp
```

---

## Ringkasan Alur Debugging

```
502 Bad Gateway
  └─► cek docker logs cloudflared
        ├─► "connection refused" → cek port binding nginx (172.17.0.1 bukan 127.0.0.1)
        ├─► "https://localhost" → URL di dashboard salah, ganti ke http://172.17.0.1:8080
        └─► error lain → cek docker logs reverse-proxy

DNS_PROBE_FINISHED_NXDOMAIN
  └─► dig subdomain.domain.tld +short dari server
        ├─► ada IP Cloudflare → flush DNS lokal di client
        └─► tidak ada IP → hostname belum ditambahkan di Cloudflare Tunnel dashboard
```

---

## Fase 7 — Menambah Service Baru (Contoh: Payment App)

Misalkan ingin menambah `payment.rsudsulfat.site` dengan stack: `payment-frontend` (React) + `payment-backend` (API).

### Langkah 1 — Buat folder & docker-compose app baru

```
nginx-reverse/
└── payment/
    ├── docker-compose.yml
    └── html/index.html   ← (mock sementara)
```

```yaml
# payment/docker-compose.yml
services:
  payment-frontend:
    container_name: payment-frontend
    image: nginx:alpine          # ganti dengan image app nyata nanti
    restart: unless-stopped
    networks:
      - payment_app_net

  payment-backend:
    container_name: payment-backend
    image: nginx:alpine          # ganti dengan image app nyata nanti
    restart: unless-stopped
    networks:
      - payment_app_net

networks:
  payment_app_net:
    name: payment_app_net        # nama eksplisit agar konsisten
```

```bash
cd payment && docker compose up -d
```

> Jalankan app-nya **dulu** sebelum mengubah reverse-proxy, agar network `payment_app_net` sudah exist.

---

### Langkah 2 — Sambungkan nginx ke network baru

Tambahkan network di `reverse-proxy/docker-compose.yml`:

```yaml
    networks:
      - proxy_net
      - attendance_net
      - wa_net
      - klinik_net
      - payment_net          # ← tambahkan ini

networks:
  # ... (network lama tetap)
  payment_net:
    external: true
    name: payment_app_net    # ← tambahkan ini
```

Recreate container nginx agar join ke network baru:

```bash
cd reverse-proxy && docker compose up -d --force-recreate nginx
```

Verifikasi nginx sudah terhubung:

```bash
docker inspect reverse-proxy | grep -A2 '"payment_app_net"'
# Harus muncul network payment_app_net
```

---

### Langkah 3 — Tambah server block di nginx.conf

Tambahkan di bagian bawah `nginx.conf`, sebelum baris penutup terakhir:

```nginx
# ──────────────────────────────────────────────────────────
# SERVER 5: payment.rsudsulfat.site — Payment App
# ──────────────────────────────────────────────────────────
server {
  listen 80;
  server_name payment.rsudsulfat.site;

  resolver 127.0.0.11 valid=10s ipv6=off;

  access_log /var/log/nginx/payment.access.log cf_combined;
  error_log  /var/log/nginx/payment.error.log warn;

  client_max_body_size 10m;
  proxy_connect_timeout 10s;
  proxy_read_timeout    30s;

  add_header X-Frame-Options        "SAMEORIGIN" always;
  add_header X-Content-Type-Options "nosniff"    always;

  location = /health {
    set $upstream_payment_be "payment-backend:8000";
    proxy_pass http://$upstream_payment_be/health;
    proxy_set_header Host             $host;
    proxy_set_header CF-Connecting-IP $http_cf_connecting_ip;
    proxy_set_header X-Real-IP        $http_cf_connecting_ip;
    add_header Cache-Control "no-cache";
  }

  location /api/ {
    set $upstream_payment_be "payment-backend:8000";
    proxy_pass         http://$upstream_payment_be/api/;
    proxy_set_header   Host              $host;
    proxy_set_header   CF-Connecting-IP  $http_cf_connecting_ip;
    proxy_set_header   X-Real-IP         $http_cf_connecting_ip;
    proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_redirect     off;
    proxy_buffering    off;
    add_header Cache-Control "no-cache, no-store" always;
  }

  location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot|webp)$ {
    set $upstream_payment_fe "payment-frontend:80";
    proxy_pass http://$upstream_payment_fe;
    expires    1y;
    add_header Cache-Control "public, immutable";
  }

  location / {
    set $upstream_payment_fe "payment-frontend:80";
    proxy_pass         http://$upstream_payment_fe;
    proxy_set_header   Host              $host;
    proxy_set_header   X-Real-IP         $http_cf_connecting_ip;
    proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_http_version 1.1;
    proxy_set_header   Upgrade           $http_upgrade;
    proxy_set_header   Connection        "upgrade";
    proxy_hide_header  Cache-Control;
    add_header         Cache-Control "no-cache, no-store, must-revalidate";
  }
}
```

Reload nginx (tanpa downtime):

```bash
docker exec reverse-proxy nginx -t          # validasi config dulu
docker exec reverse-proxy nginx -s reload   # reload jika valid
```

---

### Langkah 4 — Tambah Public Hostname di Cloudflare Dashboard

**Zero Trust → Networks → Tunnels → Configure → Public Hostname → Add a public hostname:**

| Subdomain | Domain | Type | URL |
|---|---|---|---|
| `payment` | `rsudsulfat.site` | HTTP | `172.17.0.1:8080` |

DNS record dibuat otomatis. Tidak perlu konfigurasi tambahan.

---

### Langkah 5 — Verifikasi

```bash
# Dari server
curl -siL https://payment.rsudsulfat.site/health | head -3
# Harus: HTTP/2 200
```

---

### Checklist Tambah Service Baru

```
□ 1. Buat folder baru: payment/docker-compose.yml
□ 2. Definisikan network dengan nama eksplisit (payment_app_net)
□ 3. docker compose up -d di folder payment/
□ 4. Tambah network payment_net di reverse-proxy/docker-compose.yml
□ 5. docker compose up -d --force-recreate nginx
□ 6. Tambah server block di nginx.conf
□ 7. docker exec reverse-proxy nginx -t  (validasi)
□ 8. docker exec reverse-proxy nginx -s reload
□ 9. Tambah hostname di Cloudflare Tunnel dashboard
□ 10. curl test dari server
```

---

## Fase 8 — Monitoring: Memastikan Semua Tetap Sehat

### Filosofi Monitoring

Sistem yang sudah jalan bukan berarti selesai. Container bisa crash diam-diam tanpa ada yang tahu, disk bisa penuh karena log menumpuk, atau tunnel Cloudflare bisa disconnect karena perubahan konfigurasi. **Monitoring adalah mata kita di server saat kita tidak sedang menatap layar.**

Pendekatan yang digunakan adalah berlapis: dari yang paling sederhana (built-in Docker), hingga dashboard visual, hingga notifikasi aktif.

---

### Layer 1 — Docker Healthcheck (Bawaan, Gratis)

Setiap container di `docker-compose.yml` sebaiknya punya `healthcheck`. Nginx sudah dikonfigurasi:

```yaml
healthcheck:
  test: ["CMD", "nginx", "-t"]
  interval: 30s
  timeout: 5s
  retries: 3
```

Artinya: setiap 30 detik Docker otomatis mengetes apakah nginx konfigurasinya valid. Jika gagal 3 kali berturut-turut, status container berubah menjadi `unhealthy`.

Cek status sekarang dengan:

```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
# Output ideal:
# reverse-proxy   Up 2 days (healthy)
# cloudflared     Up 2 days
# attendance-backend  Up 2 days (healthy)
```

> Jika ada container berstatus `(unhealthy)` atau `Exited`, itu sinyal pertama ada masalah.

Untuk backend API, tambahkan healthcheck yang benar-benar memanggil endpoint:

```yaml
healthcheck:
  test: ["CMD", "wget", "-qO-", "http://localhost:8000/health"]
  interval: 30s
  timeout: 5s
  retries: 3
```

---

### Layer 2 — Log Monitoring (Deteksi Masalah Lebih Dalam)

Log nginx disimpan di volume `nginx_logs`. Ada dua log per subdomain:

```
/var/log/nginx/attendance.access.log   ← setiap request masuk
/var/log/nginx/attendance.error.log    ← error upstream, timeout, dll
```

**Cek error secara cepat:**

```bash
# Lihat error terbaru di semua log
docker exec reverse-proxy grep -h "error\|crit\|emerg" \
  /var/log/nginx/*.error.log | tail -20

# Monitor real-time
docker logs -f reverse-proxy

# Error rate per menit (tanda ada masalah jika tiba-tiba naik)
docker exec reverse-proxy awk '{print $1}' \
  /var/log/nginx/attendance.access.log | \
  grep "$(date +%d/%b/%Y:%H:%M)" | wc -l
```

**Konfigurasi log rotation** sudah ada di docker-compose (`max-size: 10m`, `max-file: 5`) untuk mencegah disk penuh. Pastikan tidak diubah.

---

### Layer 3 — Monitoring Stack: Uptime Kuma (Rekomendasi Utama)

**Uptime Kuma** adalah aplikasi monitoring self-hosted yang ringan, punya dashboard visual, dan bisa kirim notifikasi ke WhatsApp/Telegram/Email saat ada layanan down.

**Deploy Uptime Kuma:**

```yaml
# tambahkan di reverse-proxy/docker-compose.yml atau buat folder baru
services:
  uptime-kuma:
    container_name: uptime-kuma
    image: louislam/uptime-kuma:1
    restart: unless-stopped
    volumes:
      - uptime_kuma_data:/app/data
    networks:
      - proxy_net
    ports:
      - "172.17.0.1:3001:3001"  # akses via localhost atau subdomain

volumes:
  uptime_kuma_data:
```

Tambahkan subdomain `monitor.rsudsulfat.site` di Cloudflare Tunnel, arahkan ke `172.17.0.1:3001`.

**Monitor yang perlu dibuat di Uptime Kuma:**

| Monitor | URL | Interval |
|---|---|---|
| Main Site | `https://rsudsulfat.site/health` | 60s |
| WA Gateway | `https://wa.rsudsulfat.site/health` | 60s |
| Klinik | `https://klinik.rsudsulfat.site/health` | 60s |
| Nginx Internal | `http://172.17.0.1:8080/health` | 30s |
| Cloudflare Tunnel | `https://rsudsulfat.site` | 60s |

Uptime Kuma akan **ping dari luar** setiap interval — ini mendeteksi masalah end-to-end, termasuk jika tunnel Cloudflare terputus.

---

### Layer 4 — Monitoring Cloudflare Tunnel

Cloudflare Zero Trust Dashboard sudah memiliki monitoring bawaan:

**Zero Trust → Networks → Tunnels**

Tunnel yang sehat menampilkan status `Healthy` dengan warna hijau dan menunjukkan jumlah koneksi aktif (idealnya 4 koneksi ke 4 edge server berbeda).

```bash
# Cek dari server: apakah cloudflared masih punya koneksi aktif
docker logs cloudflared --since 5m 2>&1 | grep "Registered tunnel"
# Harus muncul 4 baris connIndex 0,1,2,3
```

Jika tunnel disconnect, cloudflared otomatis reconnect karena `restart: unless-stopped`. Tapi jika tidak reconnect dalam 5 menit, investigasi dengan:

```bash
docker logs cloudflared --tail 50
```

**Cloudflare juga menyediakan:**
- **Analytics** di dashboard domain: lihat traffic, error rate, threats blocked
- **Health Checks** (fitur berbayar): ping origin secara berkala dari edge Cloudflare
- **Notifications**: aktifkan alert di **Cloudflare → Notifications** untuk "Tunnel Health Alert" agar mendapat email/webhook saat tunnel down

---

### Layer 5 — Skrip Monitoring Harian (Sederhana, Praktis)

Untuk server tanpa monitoring stack, buat skrip bash yang dijalankan via cron setiap jam:

```bash
#!/bin/bash
# /home/sultan/nginx-reverse/scripts/health-check.sh

NOTIFY_URL="https://wa.rsudsulfat.site/api/send"  # kirim WA jika ada masalah
ENDPOINTS=(
  "https://rsudsulfat.site/health"
  "https://wa.rsudsulfat.site/health"
  "https://klinik.rsudsulfat.site/health"
)

for url in "${ENDPOINTS[@]}"; do
  status=$(curl -sL -o /dev/null -w "%{http_code}" --max-time 10 "$url")
  if [[ "$status" != "200" ]]; then
    echo "[$(date)] DOWN: $url returned $status" >> /var/log/health-check.log
  fi
done

# Cek container yang tidak running
unhealthy=$(docker ps --filter "health=unhealthy" --format "{{.Names}}")
exited=$(docker ps -a --filter "status=exited" --format "{{.Names}}")

if [[ -n "$unhealthy" || -n "$exited" ]]; then
  echo "[$(date)] CONTAINER ISSUE: unhealthy=$unhealthy exited=$exited" \
    >> /var/log/health-check.log
fi
```

Pasang di crontab:

```bash
crontab -e
# Tambahkan:
*/30 * * * * /home/sultan/nginx-reverse/scripts/health-check.sh
```

---

### Layer 6 — Monitoring Disk & Resource

Log dan data yang menumpuk adalah penyebab server down paling umum yang sering terabaikan.

```bash
# Cek penggunaan disk
df -h

# Cek ukuran volume Docker
docker system df

# Cek log yang besar
docker exec reverse-proxy du -sh /var/log/nginx/*

# Bersihkan image/container/volume yang tidak terpakai
docker system prune -f
```

Tambahkan cron mingguan untuk prune:

```bash
# Setiap Minggu jam 02:00
0 2 * * 0 docker system prune -f >> /var/log/docker-prune.log 2>&1
```

---

### Ringkasan Prioritas Monitoring

```
PRIORITAS TINGGI (wajib):
  ✅ Docker healthcheck di setiap service
  ✅ Uptime Kuma atau tool serupa untuk ping eksternal
  ✅ Cloudflare Tunnel Health Alert (aktifkan notifikasi email)

PRIORITAS MENENGAH (sangat dianjurkan):
  ✅ Cron script cek health endpoint setiap 30 menit
  ✅ Cron weekly docker system prune

PRIORITAS RENDAH (nice to have):
  ○ Grafana + Prometheus untuk metrics CPU/memory
  ○ Loki untuk log aggregation
  ○ Alert ke Telegram/WhatsApp via bot
```

> **Prinsip praktis:** Lebih baik monitoring sederhana yang konsisten (cron + Uptime Kuma) daripada stack monitoring canggih yang tidak pernah dicek.

---

## File Referensi

- [reverse-proxy/docker-compose.yml](reverse-proxy/docker-compose.yml)
- [reverse-proxy/nginx.conf](reverse-proxy/nginx.conf)
- [reverse-proxy/.env](reverse-proxy/.env) ← jangan di-commit ke git!



