---
type: concept
topics: [gogs-ci]
status: done
sources: ["[[2026-11-05]]"]
---
# Githooks

Script yang jalan otomatis di event git tertentu. Ada dua sisi, dan keduanya perlu.

- **Client side** (`pre-commit`, `commit-msg`, `pre-push`, ...): cuma pengecekan awal. Gampang dilewati dengan `--no-verify`.
- **Server side** (`pre-receive`, `update`, `post-receive`): QC yang sebenarnya. Mencegah commit buruk masuk history dan membuang resource.

Analogi: client side = cek biasa, server side = QC di production line.

## Urutan
- Commit: `pre-commit` → `prepare-commit-msg` → `commit-msg` → `post-commit`
- Push (server): `pre-receive` (seluruh push, bisa menolak semuanya) → `update` (sekali per branch, cocok untuk access control) → `post-receive` (tidak bisa memblokir, untuk trigger CI/CD dan notifikasi)

Detail tabel semua hook ada di [[2026-11-05]].

Dipakai di: [[MOC-Gogs-CI]], [[gogs-pre-receive-ringkasan]]
