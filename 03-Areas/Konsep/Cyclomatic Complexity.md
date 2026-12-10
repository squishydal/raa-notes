---
type: concept
topics: [gogs-ci]
status: done
sources: ["[[2026-11-04]]"]
---
# Cyclomatic Complexity

Metrik untuk mengukur kompleksitas sebuah fungsi: berapa banyak jalur logika yang bisa dilewati sampai akhir fungsi.

Contoh dari catatan: fungsi `switch` dengan belasan `case` punya complexity sekitar 16. Guideline in-house maksimal **9**, jadi fungsi seperti itu harus dipecah.

Dicek otomatis oleh hoverlint sebelum push: [[Hoverlint]].

Dipakai di: [[MOC-Gogs-CI]]
