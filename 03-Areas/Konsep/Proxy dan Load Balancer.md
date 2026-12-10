---
type: concept
topics: [server-devops]
status: done
sources: ["[[2026-11-05]]", "[[2026-11-10]]"]
---
# Proxy, Reverse Proxy, Load Balancer, Firewall, Tunnel

| Komponen | Duduk di depan | Fungsi utama |
|---|---|---|
| Forward proxy | Klien | Kontrol akses, logging, jalur keluar tunggal, caching, menyamarkan IP klien |
| Reverse proxy | Server | Routing berdasarkan path, SSL termination, caching, menyembunyikan struktur server |
| Load balancer | Beberapa server | Membagi request, deploy tanpa downtime, health check |
| Firewall / WAF | Jaringan | Aturan IP, port, protokol; WAF juga memblok SQL injection dan bot |
| SSH tunnel | Dua mesin | Meneruskan port lewat SSH, misal `ssh -L 5432:db.internal:5432 admin@bastion` |

Analogi: forward proxy = asisten pribadi (melindungi klien), reverse proxy = resepsionis (melindungi server).

Urutan request contoh (Tokoku) ada di [[2026-11-10]]. Pertanyaan yang belum terjawab (NAT, CNAME, TLS, QUIC, SOCKS, dll) ada di daftar Questions [[2026-11-04]].

Dipakai di: [[MOC-Server-Devops]]
