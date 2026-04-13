# Panduan Go-Live Website MKI (Step by Step)

Panduan ini dibuat untuk meng-onlinekan project MKI ke server production dengan stack:

- Ubuntu Server
- Docker + Docker Compose
- Nginx (reverse proxy)
- HTTPS SSL (Let's Encrypt)

Asumsi:

- Kode project sudah final dan ada di repository ini.
- Domain sudah ada (contoh: `mki.co.id`).
- Anda deploy di VPS Linux baru.

---

## 1. Siapkan Data Yang Harus Ada

Sebelum mulai, siapkan:

1. IP publik VPS
2. Domain utama dan subdomain `www` (opsional)
3. Kredensial database production
4. Password kuat untuk root/MySQL
5. File backup SQL terbaru (kalau ingin import data existing)

---

## 2. Arahkan Domain ke VPS

Di DNS provider domain:

1. Buat `A record` untuk `@` ke IP VPS
2. Buat `A record` untuk `www` ke IP VPS

Tunggu propagasi DNS (biasanya beberapa menit sampai beberapa jam).

---

## 3. Login ke VPS dan Update Paket

```bash
ssh root@IP_VPS_ANDA
apt update && apt upgrade -y
timedatectl set-timezone Asia/Jakarta
```

---

## 4. Install Docker + Compose Plugin

```bash
apt install -y ca-certificates curl gnupg
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
  > /etc/apt/sources.list.d/docker.list

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
docker --version
docker compose version
```

---

## 5. Clone Project di Server

```bash
mkdir -p /opt/mki
cd /opt/mki
git clone https://github.com/viqhyae/mki-db-old.git .
```

Jika project private, gunakan URL private repository Anda.

---

## 6. Siapkan File Environment Production

```bash
cp .env.example .env
nano .env
```

Isi minimal `.env` production seperti ini:

```env
APP_NAME=MKI
APP_ENV=production
APP_DEBUG=false
APP_URL=https://domain-anda.com
APP_TIMEZONE=Asia/Jakarta
APP_PORT=7777

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=GANTI_PASSWORD_KUAT
MYSQL_ROOT_PASSWORD=GANTI_ROOT_PASSWORD_KUAT

FORWARD_DB_PORT=3307
PHPMYADMIN_PORT=8080

SESSION_DRIVER=database
CACHE_STORE=database
QUEUE_CONNECTION=database
```

Catatan penting:

- Pastikan `APP_DEBUG=false`.
- Ganti semua password default.
- Di production, jangan expose phpMyAdmin ke publik.

---

## 7. Build Asset Frontend Production

```bash
cd /opt/mki
npm ci
npm run build
```

---

## 8. Jalankan Container Production

Untuk keamanan, jalankan service inti saja:

```bash
cd /opt/mki
docker compose up -d --build app mysql
```

Lanjut inisialisasi Laravel:

```bash
docker compose exec -T app composer install --no-dev --optimize-autoloader
docker compose exec -T app php artisan key:generate
docker compose exec -T app php artisan migrate --force
docker compose exec -T app php artisan storage:link
docker compose exec -T app php artisan optimize:clear
docker compose exec -T app php artisan config:cache
docker compose exec -T app php artisan route:cache
docker compose exec -T app php artisan view:cache
```

Verifikasi container:

```bash
docker compose ps
```

---

## 9. (Opsional) Import Database Lama / Existing

Jika Anda punya file backup SQL:

1. Upload ke server, misal: `/opt/mki/backup_latest.sql`
2. Import:

```bash
cd /opt/mki
docker compose exec -T mysql sh -lc 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" laravel' < backup_latest.sql
```

---

## 10. Pasang Nginx Reverse Proxy

Install Nginx:

```bash
apt install -y nginx
```

Buat config:

```bash
nano /etc/nginx/sites-available/mki
```

Isi config:

```nginx
server {
    listen 80;
    server_name domain-anda.com www.domain-anda.com;

    client_max_body_size 20m;

    location / {
        proxy_pass http://127.0.0.1:7777;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Aktifkan site:

```bash
ln -s /etc/nginx/sites-available/mki /etc/nginx/sites-enabled/mki
nginx -t
systemctl reload nginx
```

---

## 11. Aktifkan HTTPS SSL (Let's Encrypt)

```bash
apt install -y certbot python3-certbot-nginx
certbot --nginx -d domain-anda.com -d www.domain-anda.com
```

Cek auto-renew:

```bash
systemctl status certbot.timer
certbot renew --dry-run
```

---

## 12. Set Firewall (Wajib)

```bash
apt install -y ufw
ufw allow OpenSSH
ufw allow 'Nginx Full'
ufw deny 3307
ufw deny 8080
ufw deny 7777
ufw enable
ufw status
```

Pastikan security group / cloud firewall juga hanya membuka:

- `22` (SSH, idealnya dibatasi IP kantor)
- `80` (HTTP)
- `443` (HTTPS)

---

## 13. Checklist Setelah Go-Live

1. Akses `https://domain-anda.com` berhasil
2. Login admin (`/login`) berhasil
3. Halaman admin (`/adminmki`) tampil normal
4. Cek verifikasi kode dari halaman publik berhasil
5. Cek scan activity masuk ke database
6. Cek upload logo/foto produk berhasil
7. Cek log aplikasi tidak ada error fatal:

```bash
docker compose exec -T app tail -n 200 storage/logs/laravel.log
```

---

## 14. SOP Update Versi Website (Aman)

Saat update kode:

```bash
cd /opt/mki
docker compose exec -T app php artisan down
git pull origin main
npm ci
npm run build
docker compose exec -T app composer install --no-dev --optimize-autoloader
docker compose exec -T app php artisan migrate --force
docker compose exec -T app php artisan optimize:clear
docker compose exec -T app php artisan config:cache
docker compose exec -T app php artisan route:cache
docker compose exec -T app php artisan view:cache
docker compose exec -T app php artisan up
```

---

## 15. SOP Backup Harian Database

Buat folder backup:

```bash
mkdir -p /opt/mki/backups
```

Backup manual:

```bash
cd /opt/mki
docker compose exec -T mysql sh -lc 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" laravel' > backups/backup_$(date +%F_%H%M).sql
```

Saran:

- Simpan backup ke object storage/cloud storage.
- Minimal simpan retensi 7-30 hari.

---

## 16. Troubleshooting Cepat

`Vite manifest not found`:

```bash
cd /opt/mki
npm run build
```

`No application encryption key has been specified`:

```bash
docker compose exec -T app php artisan key:generate
```

Perubahan tidak muncul:

```bash
docker compose exec -T app php artisan optimize:clear
docker compose restart app
```
