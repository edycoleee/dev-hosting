# Setting dengan IP Publik + Cloudflare DNS (Tanpa Tunnel)

> Situasi: Server punya IP publik statis `182.8.195.165`, menggunakan Cloudflare sebagai DNS + CDN/proxy, **tanpa** Cloudflare Tunnel.

---

## Perbedaan Arsitektur

### Mode saat ini (Cloudflare Tunnel)
```
Internet → Cloudflare Edge → cloudflared (outbound tunnel) → nginx → apps
```
- Tidak ada port terbuka ke internet
- Tidak perlu IP publik

### Mode IP Publik + Cloudflare DNS
```
Internet → Cloudflare Edge (proxy) → 182.8.195.165:80 → nginx → apps
```
- Port 80 harus terbuka di firewall/router
- IP publik wajib statis
- SSL tetap ditangani Cloudflare (mode Flexible atau Full)

---

## Langkah 1 — Buka Port 80 di Firewall Server

```bash
# UFW (Ubuntu)
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp   # opsional, untuk future HTTPS langsung
sudo ufw status
```

Jika server di belakang router/NAT (misalnya IP publik di modem, bukan langsung di server), tambahkan **port forwarding** di router:
- **External port 80** → `192.10.10.152:80` (IP LAN server)

---

## Langkah 2 — Ubah Port Binding nginx

Sebelumnya nginx hanya listen di `172.17.0.1:8080` (untuk cloudflared). Dengan IP publik, nginx harus listen di semua interface di port 80:

```yaml
# reverse-proxy/docker-compose.yml

services:
  nginx:
    ports:
      - "0.0.0.0:80:80"   # semua interface, port 80
      # atau lebih eksplisit ke IP LAN:
      # - "192.10.10.152:80:80"

  # cloudflared: HAPUS atau comment — tidak diperlukan lagi
  # cloudflared:
  #   ...
```

> Jika cloudflared masih dipertahankan sebagai backup, gunakan dua binding sekaligus:
> ```yaml
> ports:
>   - "0.0.0.0:80:80"         # untuk akses publik via IP
>   - "172.17.0.1:8080:80"    # untuk cloudflared (jika masih aktif)
> ```
> Tapi ini tidak bisa dijalankan bersamaan di port yang sama — pilih salah satu mode.

Terapkan perubahan:
```bash
cd reverse-proxy && docker compose up -d --force-recreate nginx
```

Verifikasi:
```bash
ss -tlnp | grep ':80'
# Harus tampil: LISTEN 0.0.0.0:80
```

---

## Langkah 3 — Setting DNS di Cloudflare Dashboard

Buka **Cloudflare → rsudsulfat.site → DNS → Records**.

Tambahkan/update record berikut:

| Type | Name | Content | Proxy status | TTL |
|---|---|---|---|---|
| A | `@` (root) | `182.8.195.165` | ✅ Proxied (orange) | Auto |
| A | `wa` | `182.8.195.165` | ✅ Proxied (orange) | Auto |
| A | `klinik` | `182.8.195.165` | ✅ Proxied (orange) | Auto |
| A | `booking` | `182.8.195.165` | ✅ Proxied (orange) | Auto |

> **Proxied (orange cloud)** = traffic lewat Cloudflare CDN → SSL otomatis, DDoS protection, IP server tersembunyi.
>
> **DNS only (grey cloud)** = traffic langsung ke server, tidak ada proteksi Cloudflare (jangan digunakan untuk production).

---

## Langkah 4 — Konfigurasi SSL di Cloudflare

Karena nginx tidak punya SSL certificate, SSL harus dikonfigurasi dengan benar di Cloudflare.

Buka **Cloudflare → rsudsulfat.site → SSL/TLS → Overview**:

### Pilihan mode SSL:

| Mode | Deskripsi | Rekomendasi |
|---|---|---|
| **Off** | HTTP saja, tidak aman | ❌ Jangan |
| **Flexible** | HTTPS ke Cloudflare, HTTP ke server | ✅ Cocok untuk setup ini (nginx HTTP only) |
| **Full** | HTTPS ke Cloudflare, HTTPS ke server (sertifikat bebas) | ⚠️ Perlu SSL di nginx |
| **Full (Strict)** | HTTPS ke server dengan sertifikat valid | ⚠️ Perlu Let's Encrypt di nginx |

**Pilih: Flexible** — karena nginx kita hanya HTTP, tidak ada SSL certificate di server.

```
Internet → HTTPS → Cloudflare Edge → HTTP → 182.8.195.165:80 → nginx
```

> Pengguna tetap melihat HTTPS dan gembok hijau di browser karena Cloudflare yang mengelola SSL.

---

## Langkah 5 — Aktifkan HTTPS Redirect di Cloudflare

Agar pengunjung yang mengakses `http://` otomatis diredirect ke `https://`:

**Cloudflare → rsudsulfat.site → SSL/TLS → Edge Certificates:**
- **Always Use HTTPS** → ON
- **Automatic HTTPS Rewrites** → ON

Setelah ini, akses ke `http://rsudsulfat.site` otomatis redirect ke `https://rsudsulfat.site`.

---

## Langkah 6 — nginx.conf Tidak Perlu Diubah

Konfigurasi `nginx.conf` **tidak perlu diubah sama sekali**. Nginx tetap mendengarkan di port 80 dengan `server_name` per subdomain seperti sebelumnya. Yang berubah hanya:

1. Port binding di `docker-compose.yml` (`0.0.0.0:80:80`)
2. DNS record di Cloudflare (A record ke IP publik)
3. SSL mode di Cloudflare (Flexible)

---

## Langkah 7 — Verifikasi

```bash
# Test dari server langsung ke IP publik
curl -siL http://182.8.195.165/ -H "Host: rsudsulfat.site" | head -3

# Test via domain (melalui Cloudflare)
curl -siL https://rsudsulfat.site/ | head -3
curl -siL https://wa.rsudsulfat.site/health | head -3
curl -siL https://klinik.rsudsulfat.site/health | head -3
# Semua harus HTTP/2 200
```

---

## Perbandingan Lengkap: Tunnel vs IP Publik

| Aspek | Cloudflare Tunnel (sekarang) | IP Publik + DNS |
|---|---|---|
| IP publik statis | Tidak perlu | **Wajib** |
| Port di firewall | Tidak ada | Port 80 harus dibuka |
| Port di router (NAT) | Tidak perlu | Port forwarding 80 → server |
| SSL | Otomatis (tunnel) | Flexible mode Cloudflare |
| IP server tersembunyi | ✅ Ya | ✅ Ya (selama proxied) |
| Latensi | Sedikit lebih tinggi (tunnel) | Lebih rendah |
| Keandalan koneksi | Bergantung cloudflared process | Bergantung koneksi ISP |
| Biaya | Gratis | Gratis (butuh IP statis dari ISP) |
| Kompleksitas setup | Lebih mudah | Perlu konfigurasi router/firewall |

---

## Jika Ingin Backup: Tunnel + IP Publik Bersamaan

Bisa menggunakan **keduanya sekaligus** dengan nginx mendengarkan di dua port berbeda:

```yaml
# docker-compose.yml
ports:
  - "0.0.0.0:80:80"       # untuk akses langsung via IP publik
```

Dan di Cloudflare Tunnel, tetap arahkan ke `http://172.17.0.1:8080` dengan nginx juga mendengarkan di port 8080 via binding terpisah. Tapi ini membuat konfigurasi lebih kompleks dan biasanya tidak diperlukan — **pilih satu mode saja**.

---

## Rekomendasi

Jika IP publik sudah tersedia dan stabil:
- Gunakan **IP Publik + Cloudflare DNS (Proxied)** karena lebih langsung dan latensi lebih rendah
- Mode Cloudflare Tunnel tetap berguna untuk server **tanpa IP publik** atau untuk testing tanpa konfigurasi router

Jika IP publik tidak statis (berubah-ubah dari ISP):
- Tetap gunakan **Cloudflare Tunnel** — tidak terpengaruh perubahan IP
- Atau install `ddclient` untuk update otomatis DNS saat IP berubah:
  ```bash
  # ddclient update otomatis A record Cloudflare saat IP publik berubah
  sudo apt install ddclient
  ```
