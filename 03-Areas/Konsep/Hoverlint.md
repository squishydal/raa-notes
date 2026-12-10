---
type: concept
topics: [gogs-ci]
status: active
sources: ["[[2026-11-04]]", "[[2026-11-05]]"]
---
# Hoverlint

Penjaga pertama sebelum push: kalau kode tidak sesuai guideline, tidak bisa di-push. Aturannya termasuk [[Cyclomatic Complexity]].

## Masalah yang pernah memakan 2 hari
- Mount point / data host ternyata dimiliki **root**. Pastikan mount point dimiliki user yang sesuai, bukan root.
- Butuh dummy network untuk menjalankannya lewat Docker.
- Kadang service perlu di-reset: masuk container dengan `docker exec -it <nama-container> /bin/bash`, lalu jalankan `bglint -reset` dan `bghooksctl -reset-lint`. Alasan harus di-reset belum dipahami (catatan asli: "i dunno why").

Setup lengkap: [[gogs-runbook-perintah-lengkap]]. Konsep terkait: [[Githooks]].

Dipakai di: [[MOC-Gogs-CI]]
