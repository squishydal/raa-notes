---
type: concept
topics: [server-devops]
status: done
sources: ["[[2026-11-06]]"]
---
# Unbound dan Domi

- **Unbound**: local DNS resolver. Bintang utamanya.
- **Domi**: tool in-house yang mengisi file ad-block list (`zzz-ad-blocklist.conf`) untuk Unbound, dijalankan seminggu sekali lewat cronjob.

## Setup singkat (dari catatan, di devops-165)
1. `sudo apt install unbound`, konfigurasi di `/etc/unbound/unbound.conf.d`. Ganti `interface:` ke IP sendiri (jangan `0.0.0.0` kalau banyak NIC).
2. Log di `/var/log/unbound`, ownership harus `unbound:unbound`. Kalau apparmor aktif, perlu izin rw ke file log-nya.
3. Domi diunduh dari bfi.io, dipasang di `/opt/domi` (`bin/`, `etc/`, `sources.json`, `skip.txt`).
4. Script `unbound-reload` menjalankan `domi` lalu `systemctl restart unbound`, dimasukkan ke cron mingguan.

Tip dari catatan: baca README program sebelum konfigurasi.

Dipakai di: [[MOC-Server-Devops]]
