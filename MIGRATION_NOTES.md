# Perubahan dari MySQL 8.0.44 (Bookworm) ke MySQL 8.4.7 (Trixie)

## Perubahan Utama

### 1. Base Image
- **Sebelum**: `debian:bookworm-slim`
- **Sekarang**: `debian:trixie-slim`

### 2. MySQL Version
- **Sebelum**: MySQL 8.0 (8.0.44)
- **Sekarang**: MySQL 8.4 LTS (8.4.7)

### 3. Environment Variables
```dockerfile
ENV MYSQL_MAJOR 8.4
ENV MYSQL_VERSION 8.4.7-1debian13
```

### 4. Repository MySQL
- **Sebelum**: `http://repo.mysql.com/apt/debian/ bookworm mysql-8.0`
- **Sekarang**: `http://repo.mysql.com/apt/debian/ trixie mysql-8.4-lts`

### 5. Package Debian Version
- **Sebelum**: `8.0.44-1debian12` (untuk Bookworm)
- **Sekarang**: `8.4.7-1debian13` (untuk Trixie/Debian 13)

## Tambahan Penting

### Instalasi libaio1
Debian Trixie tidak lagi menyertakan paket `libaio1` secara default, padahal MySQL membutuhkannya. 
Solusi: Install dari repository Bookworm:

```dockerfile
RUN set -eux; \
	apt-get update; \
	apt-get install -y --no-install-recommends wget; \
	wget http://deb.debian.org/debian/pool/main/liba/libaio/libaio1_0.3.113-4_amd64.deb; \
	apt install -y ./libaio1_0.3.113-4_amd64.deb; \
	rm libaio1_0.3.113-4_amd64.deb; \
	rm -rf /var/lib/apt/lists/*
```

### Backward Compatibility Symlink (Dihapus)
Pada MySQL 8.0, ada symlink backward compatibility:
```dockerfile
RUN ln -s usr/local/bin/docker-entrypoint.sh /entrypoint.sh # backwards compat
```
**Ini dihapus pada MySQL 8.4** karena sudah tidak diperlukan.

## Komponen Yang Tetap Sama

1. **GOSU_VERSION**: 1.19 (tetap)
2. **GPG Key MySQL**: Tetap menggunakan key yang sama
3. **Exposed Ports**: 3306, 33060 (tetap)
4. **User/Group**: mysql:mysql (tetap)
5. **Volume**: /var/lib/mysql (tetap)
6. **Entrypoint**: docker-entrypoint.sh (tetap)
7. **Dependencies**: bzip2, openssl, perl, xz-utils, zstd (tetap)

## Catatan Build

### Struktur Directory Yang Dibutuhkan
```
.
├── Dockerfile
├── docker-entrypoint.sh
└── config/
    └── (file konfigurasi MySQL Anda)
```

### Cara Build
```bash
docker build -t mysql:8.4.7-trixie .
```

### Cara Run
```bash
docker run -d \
  --name mysql-8.4 \
  -e MYSQL_ROOT_PASSWORD=your_password \
  -p 3306:3306 \
  -v mysql-data:/var/lib/mysql \
  mysql:8.4.7-trixie
```

## Verifikasi Setelah Build

Cek versi MySQL setelah container running:
```bash
docker exec mysql-8.4 mysql -V
# Output: mysql  Ver 8.4.7 for Linux on x86_64 (MySQL Community Server - GPL)
```

Cek Debian version:
```bash
docker exec mysql-8.4 cat /etc/debian_version
# Output: trixie/sid atau 13.x
```

## Compatibility Notes

### MySQL 8.4 vs 8.0
MySQL 8.4 adalah LTS (Long Term Support) release yang menggantikan MySQL 8.0.
Beberapa perbedaan:
- Improved performance
- New features dan bug fixes
- Better Group Replication support
- Extended support lifecycle

### Upgrade Path
Jika Anda upgrade dari MySQL 8.0 ke 8.4:
1. Backup semua database dulu
2. MySQL 8.4 bisa langsung upgrade dari 8.0
3. Jalankan mysql_upgrade atau restart dengan --upgrade=FORCE

## Repository Support Status

✅ MySQL APT repository untuk Debian Trixie sudah tersedia sejak Oktober 2024
✅ MySQL 8.4 LTS packages tersedia untuk Trixie
⚠️ Jika ada masalah dengan repository, bisa fallback ke Bookworm repository dengan adjustment

## Known Issues & Solutions

### Issue 1: libaio1 tidak tersedia di Trixie
**Solusi**: Install dari Bookworm repo (sudah included di Dockerfile)

### Issue 2: Repository trixie kosong (issue lama, sudah resolved)
**Solusi**: Sudah fixed oleh MySQL, trixie repository sekarang populated dengan packages

## Multi-Master Replication Notes

Untuk setup MySQL multi-master replication dengan 3 servers seperti yang Anda kerjakan:

### MySQL 8.4 Group Replication
```sql
-- Server 1
SET GLOBAL group_replication_bootstrap_group=ON;
START GROUP_REPLICATION;
SET GLOBAL group_replication_bootstrap_group=OFF;

-- Server 2 & 3
START GROUP_REPLICATION;
```

### Circular Replication dengan GTID
Config tetap sama seperti di 8.0:
```cnf
[mysqld]
server-id=1
gtid_mode=ON
enforce-gtid-consistency=ON
log-bin=mysql-bin
binlog_format=ROW
```

## Testing Checklist

- [ ] Build image berhasil tanpa error
- [ ] Container bisa start dengan environment variables
- [ ] MySQL service running (port 3306 dan 33060)
- [ ] Bisa connect ke MySQL dari host
- [ ] Data persistence works (volume mounting)
- [ ] Config files di /etc/mysql/ loaded correctly
- [ ] docker-entrypoint.sh execution works
- [ ] Replication setup works (jika applicable)

## Environment Variables Support

Sama seperti MySQL 8.0, mendukung:
- MYSQL_ROOT_PASSWORD
- MYSQL_DATABASE
- MYSQL_USER
- MYSQL_PASSWORD
- MYSQL_ALLOW_EMPTY_PASSWORD
- MYSQL_RANDOM_ROOT_PASSWORD
- MYSQL_ONETIME_PASSWORD
- MYSQL_INITDB_SKIP_TZINFO

## Additional Resources

- MySQL 8.4 Documentation: https://dev.mysql.com/doc/refman/8.4/en/
- MySQL APT Repository: http://repo.mysql.com/apt/debian/
- Debian Trixie Release Info: https://www.debian.org/releases/trixie/
