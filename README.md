# nginx-reverse

> Infrastructure-as-Code untuk manajemen multi-aplikasi RSUD Sulfat berbasis Docker, Nginx Reverse Proxy, dan Cloudflare Tunnel — tanpa IP publik, tanpa konfigurasi SSL manual.

---

## Tentang Proyek

Repository ini berisi konfigurasi lengkap infrastruktur hosting mandiri (self-hosted) untuk mengelola beberapa aplikasi web di satu server Ubuntu menggunakan pendekatan **DevOps modern**: container-based, zero-trust networking, dan automated SSL melalui Cloudflare.

Proyek ini dirancang untuk lingkungan rumah sakit (RSUD Sulfat) yang membutuhkan:
- Banyak subdomain dari satu domain utama
- Isolasi antar aplikasi (keamanan & stabilitas)
- HTTPS otomatis tanpa konfigurasi SSL manual
- Akses internet meskipun tidak punya IP publik statis

---

## Arsitektur

```
Internet
   │
   ▼
Cloudflare Edge  ──── SSL/TLS Termination
   │                  DDoS Protection
   │                  CDN & Caching
   │  (Cloudflare Tunnel - QUIC)
   ▼
cloudflared (Docker)
   │  HTTP internal
   ▼
nginx reverse-proxy (Docker)
   │
   ├── rsudsulfat.site         → Aplikasi Absensi (Vue + FastAPI)
   ├── wa.rsudsulfat.site      → WhatsApp Gateway (Python)
   ├── klinik.rsudsulfat.site  → Sistem Informasi Klinik (React + REST API)
   └── booking.rsudsulfat.site → Booking Poliklinik (coming soon)
```

Setiap aplikasi berjalan di **Docker network terpisah**. Nginx reverse proxy disambungkan ke semua network dan menjadi satu-satunya pintu masuk traffic.

---

## Teknologi

| Komponen | Teknologi | Fungsi |
|---|---|---|
| Container runtime | Docker + Docker Compose | Isolasi dan orkestrasi service |
| Reverse proxy | Nginx Alpine | Routing berdasarkan subdomain |
| Tunnel | Cloudflare Tunnel (`cloudflared`) | Koneksi internet tanpa IP publik |
| DNS & SSL | Cloudflare | DNS otomatis + HTTPS |
| Logging | JSON file driver (Docker) | Log rotation otomatis |
| Health check | Docker native + nginx `-t` | Deteksi container unhealthy |

---

## Struktur Repository

```
nginx-reverse/
├── reverse-proxy/
│   ├── docker-compose.yml   # nginx + cloudflared
│   ├── nginx.conf           # konfigurasi routing semua subdomain
│   ├── .env                 # CLOUDFLARE_TOKEN (tidak di-commit)
│   └── html/
│       └── test.html
├── attendance/
│   ├── docker-compose.yml
│   └── html/
├── klinik/
│   ├── docker-compose.yml
│   └── html/
├── wa-gateway/
│   ├── docker-compose.yml
│   └── mock-api/
├── PERJALANAN.md            # dokumentasi lengkap setup & troubleshooting
└── ip_public_setting.md     # panduan migrasi ke IP publik statis
```

---

## Fitur Utama

- **Zero Port Exposure** — tidak ada port 80/443 yang dibuka ke internet, traffic masuk hanya melalui Cloudflare Tunnel
- **Multi-Subdomain Routing** — satu nginx menangani semua subdomain via `server_name`, mudah ditambah tanpa restart
- **Network Isolation** — setiap aplikasi di Docker network terpisah, tidak bisa saling akses langsung
- **Dynamic Upstream Resolution** — menggunakan teknik `set $upstream` agar nginx tetap jalan meskipun salah satu container upstream sedang mati
- **Cloudflare Header Forwarding** — IP asli pengunjung diteruskan via `CF-Connecting-IP` untuk kebutuhan logging dan rate limiting
- **Rate Limiting** — konfigurasi `limit_req_zone` per endpoint sensitif (WA Gateway, API umum)
- **Log Rotation** — log Docker dibatasi `10m × 5 file` per container, log nginx per subdomain

---

## Prasyarat

- Ubuntu Server 20.04/22.04/24.04
- Docker Engine + Docker Compose Plugin
- Domain aktif yang nameserver-nya sudah diarahkan ke Cloudflare
- Akun Cloudflare (Free tier cukup)

---

## Quick Start

### 1. Clone repository

```bash
git clone https://github.com/<username>/nginx-reverse.git
cd nginx-reverse
```

### 2. Jalankan aplikasi mock (simulasi)

```bash
cd attendance && docker compose up -d
cd ../klinik && docker compose up -d
cd ../wa-gateway && docker compose up -d
```

### 3. Buat Cloudflare Tunnel

1. Buka [one.dash.cloudflare.com](https://one.dash.cloudflare.com) → **Zero Trust → Networks → Tunnels → Create tunnel**
2. Pilih `Cloudflared` → beri nama tunnel → salin token

### 4. Konfigurasi token

```bash
cd reverse-proxy
echo "CLOUDFLARE_TOKEN=<token-anda>" > .env
```

### 5. Jalankan reverse proxy

```bash
docker compose up -d
docker compose ps   # verifikasi status
```

### 6. Tambah Public Hostname di Cloudflare

Di **Tunnel → Configure → Public Hostname**, tambahkan:

| Subdomain | Domain | Type | URL |
|---|---|---|---|
| _(root)_ | `yourdomain.com` | HTTP | `172.17.0.1:8080` |
| `wa` | `yourdomain.com` | HTTP | `172.17.0.1:8080` |
| `klinik` | `yourdomain.com` | HTTP | `172.17.0.1:8080` |

### 7. Verifikasi

```bash
curl -siL https://yourdomain.com/ | head -3
# HTTP/2 200 ✅
```

---

## Menambah Aplikasi Baru

Cukup 4 langkah:

```bash
# 1. Jalankan app baru (pastikan punya network eksplisit)
cd new-app && docker compose up -d

# 2. Tambah network di reverse-proxy/docker-compose.yml
#    lalu recreate nginx
docker compose up -d --force-recreate nginx

# 3. Tambah server block di nginx.conf, lalu reload
docker exec reverse-proxy nginx -t
docker exec reverse-proxy nginx -s reload

# 4. Tambah hostname di Cloudflare Tunnel dashboard
```

Detail lengkap: lihat [PERJALANAN.md](PERJALANAN.md#fase-7--menambah-service-baru-contoh-payment-app)

---

## Keamanan

- Token Cloudflare disimpan di `.env` — **jangan di-commit ke Git**
- Tambahkan `.env` ke `.gitignore`
- Semua header identitas diteruskan dari Cloudflare (`CF-Connecting-IP`, `X-Real-IP`)
- Security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`) dikonfigurasi per server block
- Rate limiting aktif di endpoint WA Gateway dan API umum

```bash
# Pastikan .env tidak ter-commit
echo "reverse-proxy/.env" >> .gitignore
echo "**/.env" >> .gitignore
```

---

## Dokumentasi

| File | Isi |
|---|---|
| [PERJALANAN.md](PERJALANAN.md) | Catatan lengkap setup dari awal, konsep, dan troubleshooting semua error yang ditemui |
| [ip_public_setting.md](ip_public_setting.md) | Panduan migrasi ke mode IP publik statis + Cloudflare DNS (tanpa tunnel) |

---

## Lisensi

MIT License — bebas digunakan dan dimodifikasi untuk keperluan internal organisasi.
