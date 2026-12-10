---
type: runbook
topics: [gogs-ci]
status: active
---
# Runbook: Setup Hook Lint Gogs + hoverlint + Jenkins (perintah lengkap)

Dokumen ini untuk mengulang seluruh setup dari nol. Setiap langkah punya: **perintah**, **hasil yang diharapkan**, dan **kalau gagal**. Ikuti urutannya, jangan loncat.

Konvensi:

- `$` artinya dijalankan di **laptop** (host).
- `docker exec -u git rxgogs ...` artinya dijalankan **di dalam container Gogs sebagai user `git`**. Selalu pakai `-u git` untuk apa pun yang menulis file Gogs, kalau tidak file jadi milik root dan Gogs tidak bisa memakainya.
- Huruf kapital seperti `USER`, `REPO`, `TOKEN_BARU` harus kamu ganti.
- Jangan pernah menempel token, password, atau private key ke chat atau catatan umum.

Alamat dan port yang dipakai:

| Apa | Nilai |
|---|---|
| Alamat laptop untuk Docker | `10.254.254.254` |
| Gogs web | `http://10.254.254.254:3000` |
| Gogs SSH | `10.254.254.254` port `52222` |
| hoverlint | `http://10.254.254.254:19435/` |
| Jenkins | `http://10.254.254.254:8080` (nginx: `jenkins.test`) |
| Network Docker | `rxgogsnet` |
| Folder compose Gogs | `~/Devel/001-bficx/sysop/rxgogs/compose/gogs` |
| Folder data Gogs di host | `~/Devel/001-bficx/sysop/rxgogs/compose/gogs/gogsdata` (isi `/data` di container) |

---

## Bagian A. hoverlint

### A1. Jalankan hoverlint

```sh
$ cd ~/Devel/001-bficx/rumpon/hoverlint-local
$ docker compose up -d
$ docker ps --format '{{.Names}} {{.Status}}'
```

Harus muncul: `hoverlint Up ...`.

Compose hoverlint (acuan, jangan hapus `ports:`):

```yaml
services:
    hoverlint:
        image: dreg.bfi.io/hoverlint:latest
        container_name: hoverlint
        ports:
            - "${HOST}:${PORT}:19435"      # HOST=10.254.254.254, PORT=19435 di .env
        restart: unless-stopped
        env_file:
            - ./.env
        environment:
            - UID=1000
            - GHOOKS_LOGFILE=/hostdata/bghook.log
        volumes:
            - ./hostdata:/hostdata
        logging:
            options:
                max-file: "5"
                max-size: "10m"
        networks:
            - rxgogsnet

networks:
    rxgogsnet:
        external: true
```

Kalau gagal:

- `network rxgogsnet not found`: network belum ada. Jalankan Gogs dulu, atau `docker network create rxgogsnet`.
- Log hoverlint kosong atau tidak ada file: pastikan `./hostdata` bisa ditulis UID 1000 (`ls -ld hostdata`).

### A2. Cek hoverlint hidup

```sh
$ docker logs hoverlint --tail 30
```

Harus ada baris `http server started on [::]:19435`.

### A3. Pastikan Gogs dan hoverlint satu network

```sh
$ docker network inspect rxgogsnet --format '{{range .Containers}}{{.Name}} {{end}}'
```

Harus muncul: `hoverlint rxpg rxgogs` (urutan bebas).

Kalau `rxgogs` tidak ada:

```sh
$ docker network connect rxgogsnet rxgogs
```

Ini hilang kalau container dibuat ulang, jadi permanenkan dengan menambah `rxgogsnet` di compose Gogs (lihat B1).

### A4. Tes hoverlint dari dalam Gogs

```sh
$ docker exec rxgogs curl -sv --max-time 5 http://10.254.254.254:19435/ -o /dev/null
```

Harus dijawab `HTTP/1.1 405 Method Not Allowed` dengan `Allow: OPTIONS, POST`. Itu normal (hanya menerima POST).

Tes lint sungguhan dengan file Go yang jelek:

```sh
$ docker exec -u git rxgogs sh -c '
printf "package main\nfunc  main( ){x:=1}\n" > /tmp/bad.go
curl -s --max-time 10 -X POST http://10.254.254.254:19435/ \
  --data-urlencode "fname=bad.go" \
  --data-urlencode "content@/tmp/bad.go" \
  --data-urlencode "rcdata={\"MaxSize\":2097152}"'
```

Harus keluar JSON berisi `bfi-revive ... ok` dan `gofmt ... failed` plus diff-nya.

Kalau gagal:

- `invalid repo config data`: kamu lupa `rcdata`. Pakai perintah persis di atas.
- Timeout atau `Connection refused`: hoverlint mati, port tidak dipublish, atau firewall laptop memblokir. Cek `docker port hoverlint` dan `sudo ufw status`.

---

## Bagian B. Gogs

### B1. Compose Gogs (acuan, sesuaikan dengan file kamu)

File: `~/Devel/001-bficx/sysop/rxgogs/compose/gogs/docker-compose.yaml`. Bagian yang penting:

```yaml
services:
    rxgogs:
        image: dreg.bfi.io/rxgogs:latest
        container_name: rxgogs
        ports:
            - "10.254.254.254:3000:3000"
            - "10.254.254.254:52222:22"
        volumes:
            - ./gogsdata:/data
        networks:
            - rxgogsnet

networks:
    rxgogsnet:
        external: true
```

Ini hanya contoh bentuknya. Yang harus benar: dua mapping port di atas, volume `/data`, dan `rxgogsnet`.

Terapkan perubahan compose:

```sh
$ cd ~/Devel/001-bficx/sysop/rxgogs/compose/gogs
$ docker compose up -d
```

`docker restart rxgogs` **tidak** menerapkan perubahan port, network, atau `extra_hosts`. Selalu pakai `docker compose up -d`.

Cek hasilnya:

```sh
$ docker port rxgogs
$ docker network inspect rxgogsnet --format '{{range .Containers}}{{.Name}} {{end}}'
```

Harus muncul `22/tcp -> 10.254.254.254:52222` dan `3000/tcp -> 10.254.254.254:3000`, dan tiga container di network.

### B2. `app.ini`

File ada di host:

```sh
$ cd ~/Devel/001-bficx/sysop/rxgogs/compose/gogs/gogsdata/gogs/conf
$ cp app.ini{,.bak}          # backup dulu
$ vim app.ini
```

Bagian `[server]`, nilai yang sudah kita cek:

```ini
DOMAIN       = 10.254.254.254
EXTERNAL_URL = http://10.254.254.254:3000/
SSH_PORT     = 52222
```

Di Docker biasanya juga `START_SSH_SERVER = false` dan `SSH_LISTEN_PORT = 22`. `SSH_PORT` hanya mengatur port yang **tampil** di URL clone, jadi harus sama dengan port yang dipublish Docker (52222).

Terapkan:

```sh
$ cd ~/Devel/001-bficx/sysop/rxgogs/compose/gogs
$ docker compose down
$ docker compose up -d
```

Cek nilai yang terbaca:

```sh
$ docker exec -u git rxgogs grep -n -E 'EXTERNAL_URL|ROOT_URL|^DOMAIN|SSH_DOMAIN|SSH_PORT' /data/gogs/conf/app.ini
```

### B3. Cek isi image Gogs

```sh
$ docker exec rxgogs sh -c 'which bghook bghookctl git curl; getent passwd git'
```

Harus ada `/usr/local/bin/bghook`, `bghookctl`, `git`, `curl`, dan user `git` dengan home `/data/git`.

### B4. `lint.json` (pengarah lint ke hoverlint)

Lokasi di container: `/data/git/.config/bfi-ghooks/lint.json`. Tulis:

```sh
$ docker exec -u git rxgogs sh -c 'mkdir -p /data/git/.config/bfi-ghooks && cat > /data/git/.config/bfi-ghooks/lint.json <<EOF
{
  "urls": {
    "bash":   "http://10.254.254.254:19435/",
    "c":      "http://10.254.254.254:19435/",
    "cpp":    "http://10.254.254.254:19435/",
    "go":     "http://10.254.254.254:19435/",
    "java":   "http://10.254.254.254:19435/",
    "js":     "http://10.254.254.254:19435/",
    "php":    "http://10.254.254.254:19435/",
    "python": "http://10.254.254.254:19435/",
    "kotlin": "http://10.254.254.254:19435/"
  }
}
EOF'
```

Cek:

```sh
$ docker exec -u git rxgogs sh -c 'ls -l /data/git/.config/bfi-ghooks/ && cat /data/git/.config/bfi-ghooks/lint.json'
```

Pemiliknya harus `git`. `bghook` membaca file ini setiap hook berjalan, jadi tidak perlu restart.

**Jangan jalankan** `bghookctl reset-lint`, bahkan dengan `-help`. Perintah itu **tidak** menampilkan help, tapi mereset `lint.json` ke pengaturan lokal.

Kalau memakai nama container (`http://hoverlint:19435/`) sebagai ganti IP, hasilnya sama selama kedua container satu network. Dengan IP, `ports:` hoverlint wajib tetap ada.

### B5. Template hook untuk repo baru

Cek:

```sh
$ docker exec -u git rxgogs sh -c 'cat /data/git/.gitconfig; echo ---; cat /data/git/git-templates/custom_hooks/pre-receive; ls -l /data/git/git-templates/custom_hooks/'
```

Harus terlihat:

- `.gitconfig` punya `templatedir = /data/git/git-templates` di bagian `[init]`.
- `pre-receive` berisi dua baris: `#!/bin/bash` dan `/usr/local/bin/bghook pre-receive`, dan bit executable (`-rwxr-xr-x`).

Kalau file hook hilang atau rusak, buat ulang:

```sh
$ docker exec -u git rxgogs bghookctl template -dir /data/git/git-templates -type pre-receive
```

### B6. Pasang hook di repo yang sudah ada sebelum template

Repo yang dibuat sebelum template tidak otomatis punya hook. Lihat flag dulu (aman untuk perintah ini, karena punya flag):

```sh
$ docker exec -u git rxgogs bghookctl rewrite-all -help
```

Lalu jalankan sesuai flag yang tertulis (kemungkinan `-root /data/git/gogs-repositories`, tapi pastikan dari help). Cek hasilnya:

```sh
$ docker exec -u git rxgogs sh -c 'ls -l /data/git/gogs-repositories/*/*.git/custom_hooks/'
```

Setiap repo harus punya `pre-receive`.

### B7. Aturan bawaan hook

- Email committer harus berakhiran `bandungfe.net`, `bfinews.com`, atau `bfi.io`.
- Ukuran file maksimal 2 MB.
- Semua linter bahasa aktif.

Lihat atau ubah aturan satu repo:

```sh
$ docker exec -u git rxgogs bghookctl get -help
$ docker exec -u git rxgogs bghookctl set -help
```

Lalu ikuti flag di help (file aturan per repo ada di `<repo>.git/custom_hooks/repo.json`).

---

## Bagian C. SSH ke Gogs

### C1. Key di laptop

Kalau belum punya key:

```sh
$ ssh-keygen -t ed25519 -C "email@bfi.io"
$ cat ~/.ssh/id_ed25519.pub
```

Salin **seluruh satu baris** (diawali `ssh-ed25519`). Jangan pernah menyalin file tanpa `.pub`, itu private key.

### C2. Daftarkan di Gogs

Browser: `http://10.254.254.254:3000` → login → foto profil → **Your Settings** → **SSH Keys** → **Add Key** → beri nama, tempel, simpan.

### C3. Config SSH di laptop

Tambahkan ke `~/.ssh/config` (atau file di `~/.ssh/conf.d/` kalau config kamu memakai `Include`):

```
Host gogs
    HostName 10.254.254.254
    Port 52222
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Izin file harus ketat:

```sh
$ chmod 600 ~/.ssh/config
$ chmod 600 ~/.ssh/conf.d/*.conf      # kalau pakai conf.d
```

### C4. Tes

```sh
$ nc -zv 10.254.254.254 52222
$ ssh -T gogs
```

- `nc` harus: `Connection ... succeeded!`.
- `ssh -T` harus: `You've successfully authenticated, but Gogs does not provide shell access.` Itu tanda **berhasil**, bukan error.

Pakai SSH di repo:

```sh
$ git remote -v
$ git remote set-url origin gogs:USER/REPO.git
# atau bentuk panjang:
$ git remote set-url origin ssh://git@10.254.254.254:52222/USER/REPO.git
```

Kalau push masih minta username dan password, remote-nya masih `http://...`. Ganti seperti di atas.

---

## Bagian D. Tes hook end-to-end

Pakai repo tes (bukan repo kerja). Buat repo kosong di Gogs lewat web, misalnya `tora/test_repo`, lalu:

### D1. Pastikan hook ada di repo baru

```sh
$ docker exec -u git rxgogs sh -c 'ls -l /data/git/gogs-repositories/*/*.git/custom_hooks/'
```

### D2. Clone dan cek email

```sh
$ cd ~/Devel/003-raa
$ git clone gogs:tora/test_repo.git
$ cd test_repo
$ git config user.email          # harus berakhiran bfi.io / bfinews.com / bandungfe.net
```

Kalau email salah: `git config user.email "kamu@bfi.io"`. **Pastikan kamu benar-benar sudah `cd` ke dalam folder hasil clone** sebelum membuat commit, jangan sampai commit nyasar ke repo lain.

### D3. Tes 1: file jelek harus DITOLAK

```sh
$ printf 'package main\nfunc  main( ){x:=1}\n' > bad.go
$ git add bad.go && git commit -m "test bad go"
$ git push -u origin master
```

Harus muncul `gofmt ... failed`, diff formatnya, `SQUASH`, `FAILED`, lalu `[remote rejected] ... (pre-receive hook declined)`. Teks `Gogs: Internal error` itu **normal**, itu cara Gogs menampilkan penolakan.

### D4. Tes 2: perbaiki dan push harus DITERIMA

```sh
$ gofmt -w bad.go
$ git add bad.go
$ git commit --amend --no-edit
$ git push -u origin master
```

Harus muncul `gofmt ... ok` dan `SUCCESS`. Pakai `--amend` (atau `git reset --soft HEAD~1`), karena hook meminta commit yang jelek tidak tersisa di history.

### D5. Tes 3: hoverlint mati

```sh
$ docker stop hoverlint
$ printf 'package main\nfunc  main( ){x:=1}\n' > bad2.go
$ git add bad2.go && git commit -m "test hoverlint down"
$ git push origin master
```

Harus ditolak dengan `REMOTE LINTER: server down`. Hook ini **fail-closed**: kalau linter tidak terjangkau, push file kode tidak boleh lolos. Pulihkan:

```sh
$ docker start hoverlint
$ git push origin master        # sekarang ditolak karena formatnya jelek, perbaiki dulu seperti D4
```

Bersihkan commit tes yang gagal: `git reset --hard HEAD~1` (hati-hati, ini membuang perubahan yang belum dipush).

### D6. Masalah yang masih terbuka

Baru **Go** yang dicek. File Python, shell, JS, PHP, dan C dijawab `null` oleh hoverlint, jadi push-nya lolos tanpa dicek. Yang sudah dipastikan: semua linter ada di image dan jalan kalau dipanggil manual, `lint.json` hoverlint lengkap, dan `DisablePython` bernilai `false`. Penyebabnya belum ketemu. Langkah berikutnya:

```sh
$ cd ~/Devel/001-bficx/workflow/bfi-ghooks          # HARUS di folder ini
$ git log -3 && git status
$ cat cmd/bgrun/connector.go
$ sed -n 1,60p lint_python.go
```

Dan ganti `GHOOKS_LOGLEVEL` di compose hoverlint (nilai `debug` tidak valid, log penuh `invalid log level`), misalnya ke `trace`, lalu:

```sh
$ cd ~/Devel/001-bficx/rumpon/hoverlint-local
$ docker compose up -d
$ tail -40 hostdata/bghook.log
```

---

## Bagian E. Jenkins

### E1. Instal Jenkins (Debian/Ubuntu)

```sh
$ java -version
$ sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
$ echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
$ sudo apt update
$ sudo apt install jenkins
$ sudo systemctl status jenkins --no-pager
$ sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Buka `http://localhost:8080`, tempel password awal, lanjutkan wizard.

### E2. Pastikan container Gogs bisa menjangkau Jenkins

```sh
$ ss -ltn | grep 8080
$ docker exec rxgogs curl -sI --max-time 5 http://10.254.254.254:8080/login | head -1
```

Harus `HTTP/1.1 200 OK`. Kalau timeout: cek `sudo ufw status`. Kalau Jenkins hanya listen di `127.0.0.1`, set `JENKINS_LISTEN_ADDRESS` lewat `sudo systemctl edit jenkins` lalu restart.

### E3. nginx untuk `jenkins.test` (opsional, untuk akses browser)

```sh
$ cd /etc/nginx/sites-available
$ sudo cp pikachu.test jenkins.test      # salin dari site lain, lalu edit
$ sudo vim jenkins.test                  # server_name jenkins.test; proxy_pass http://127.0.0.1:8080;
$ sudo ln -s `pwd`/jenkins.test /etc/nginx/sites-enabled
$ sudo nginx -t
$ sudo systemctl reload nginx
$ sudo vim /etc/hosts                    # tambah: 127.0.0.1 jenkins.test
```

Selalu `sudo nginx -t` sebelum reload. Kenapa Gogs tidak memakai `jenkins.test`: di dalam container, `127.0.0.1` adalah container itu sendiri dan `/etc/hosts` laptop tidak dipakai. Karena itu webhook memakai `10.254.254.254:8080`. (Kalau tetap mau pakai nama, tambahkan di service `rxgogs`: `extra_hosts: ["jenkins.test:10.254.254.254"]`, lalu `docker compose up -d`.)

### E4. Izin Docker untuk Jenkins (kalau pipeline menjalankan Docker)

```sh
$ sudo usermod -aG docker jenkins
$ sudo systemctl restart jenkins
```

Group `docker` setara akses root di mesin itu. Di laptop dev tidak masalah, di server bersama pikirkan lagi.

### E5. Key SSH khusus Jenkins (untuk clone)

Jenkins berjalan sebagai user `jenkins`, tidak bisa memakai key kamu.

```sh
$ ssh-keygen -t ed25519 -C "jenkins-gogs" -f ~/.ssh/jenkins_gogs -N ""
$ cat ~/.ssh/jenkins_gogs.pub
```

1. Gogs: repo → **Settings** → **Deploy Keys** → **Add Deploy Key** → tempel isi `jenkins_gogs.pub`, **write access dimatikan**.
2. Tes:

```sh
$ ssh -i ~/.ssh/jenkins_gogs -o IdentitiesOnly=yes -p 52222 -T git@10.254.254.254
```

Harus muncul pesan "authenticated, but Gogs does not provide shell access".

3. Jenkins: **Manage Jenkins** → **Credentials** → **System** → **Global credentials** → **Add Credentials**: Kind `SSH Username with private key`, ID `gogs-ssh`, Username `git`, Private Key → *Enter directly* → tempel isi `cat ~/.ssh/jenkins_gogs`.
4. Percayai host key Gogs: **Manage Jenkins** → **Security** → **Git Host Key Verification Configuration** → *Accept first connected key*. Atau lewat shell:

```sh
$ sudo -u jenkins mkdir -p /var/lib/jenkins/.ssh
$ ssh-keyscan -p 52222 10.254.254.254 | sudo -u jenkins tee -a /var/lib/jenkins/.ssh/known_hosts
```

(Ganti path kalau `getent passwd jenkins | cut -d: -f6` menunjukkan home lain.)

### E6. Job multibranch

1. Install plugin **Multibranch Scan Webhook Trigger**.
2. **New Item** → **Multibranch Pipeline**.
3. **Branch Sources** → **Git**: Project Repository `ssh://git@10.254.254.254:52222/USER/REPO.git`, Credentials `gogs-ssh`.
4. **Scan Multibranch Pipeline Triggers** → centang **Scan by webhook**, isi token baru: `openssl rand -hex 16`.
5. Pastikan repo punya `Jenkinsfile` di root.
6. Klik **Scan Multibranch Pipeline Now**, lalu baca **Scan Multibranch Pipeline Log**. Harus terdaftar branch `master`.

### E7. Webhook di Gogs

Repo → **Settings** → **Webhooks** → **Add Webhook** → **Gogs**:

- Payload URL: `http://10.254.254.254:8080/multibranch-webhook-trigger/invoke?token=TOKEN_BARU`
- Content type: `application/json`
- Event: push

**Awas: port 8080 (Jenkins), bukan 3000 (Gogs).** Kalau salah pakai 3000, Gogs menjawab halaman 404 dan gagal merendernya (`template: base/footer ... PageStartTime: invalid value`). Itu hanya akibat dari port yang salah.

Cek: klik **Test Delivery**, buka **Recent Deliveries** → pilih delivery → tab **Response**. `200` berarti berhasil, lalu lihat scan baru di log job. Kalau muncul "address not allowed", tambahkan `LOCAL_NETWORK_ALLOWLIST = 10.254.254.254` di bagian `[security]` `app.ini`, lalu `docker compose down && docker compose up -d` (belum pasti didukung versi Gogs kamu).

Webhook hanya jalan setelah hook lint **menerima** push. Jadi build hanya dipicu untuk kode yang lolos lint.

### E8. Post-build processing (paket internal)

```sh
$ git clone git@cx.bfi.io:sysop/jenkins-postproc.git
$ cd jenkins-postproc
$ make deb
$ sudo dpkg -i dist/bfi-jenkins-postproc_1.0.0_all.deb
$ ls /etc/bfi-jenkins-postproc/postproc/ /etc/bfi-jenkins-postproc/postbuild-failure/
$ sudo chmod +x /etc/bfi-jenkins-postproc/postproc/tora--repositori-golang
$ sudo chmod +x /etc/bfi-jenkins-postproc/postbuild-failure/tora--repositori-golang
```

Satu script per repo, namanya `<org>--<repo>`, dan wajib executable.

---

## Bagian F. Troubleshooting

| Gejala                                              | Kemungkinan penyebab                                             | Cek / perbaikan                                                                           |
| --------------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `Gogs: You do not have sufficient authorization`    | Push ke remote yang salah (repo lain) atau key belum didaftarkan | `git remote -v`; `ssh -T gogs`                                                            |
| Push minta username dan password                    | Remote masih `http://`                                           | `git remote set-url origin gogs:USER/REPO.git`                                            |
| `Permission denied (publickey)`                     | Key tidak didaftarkan atau SSH memakai key lain                  | Tambah key di Gogs; `IdentityFile` dan `IdentitiesOnly yes` di config                     |
| SSH diam atau menolak config                        | Izin file config terlalu longgar                                 | `chmod 600 ~/.ssh/config ~/.ssh/conf.d/*.conf`                                            |
| Port 22 vs 52222 salah                              | Mapping Docker tidak sama dengan `SSH_PORT`                      | `docker port rxgogs`; samakan, lalu `docker compose up -d`                                |
| `REMOTE LINTER: server down`                        | hoverlint mati, lambat (>4 detik), atau tak terjangkau           | `docker ps`; `docker start hoverlint`; `docker logs hoverlint --tail 30`; tes curl A4     |
| `invalid repo config data`                          | POST tanpa `rcdata`                                              | Pakai perintah curl lengkap di A4                                                         |
| Push lolos tanpa baris linter (Python, dll.)        | Masalah terbuka D6, hoverlint menjawab `null` untuk selain Go    | Lihat D6                                                                                  |
| `Gogs: Internal error` saat push ditolak            | Normal, tampilan penolakan hook                                  | Baca baris `remote:` di atasnya                                                           |
| Hook minta "squash or soft-reset"                   | Commit jelek masih di history                                    | `git commit --amend --no-edit` atau `git reset --soft HEAD~1`, lalu push                  |
| Push ditolak karena email                           | Domain email bukan `bfi.io`, `bfinews.com`, `bandungfe.net`      | `git config user.email "kamu@bfi.io"`, lalu `git commit --amend --reset-author --no-edit` |
| Kontainer Gogs tidak bisa jangkau hoverlint/Jenkins | Beda network, port tidak dipublish, atau firewall                | A3, A4, E2; `sudo ufw status`                                                             |
| Setelah `compose up` hoverlint tidak terjangkau     | `rxgogs` lepas dari `rxgogsnet`                                  | Tambah network di compose Gogs; A3                                                        |
| Webhook: halaman 404 Gogs dengan error template     | Payload URL memakai port 3000                                    | Ganti ke port 8080 (E7)                                                                   |
| Webhook "address not allowed"                       | Gogs memblokir alamat lokal                                      | `LOCAL_NETWORK_ALLOWLIST` (E7)                                                            |
| Webhook 403                                         | Token di URL tidak sama dengan token di job                      | Samakan token                                                                             |
| Webhook 404 dari Jenkins                            | Plugin belum ada atau "Scan by webhook" belum aktif              | E6 langkah 1 dan 4                                                                        |
| Scan: `Host key verification failed`                | Host key Gogs belum dipercaya                                    | E5 langkah 4                                                                              |
| Scan: `Permission denied (publickey)`               | Credential Jenkins atau deploy key salah                         | E5; tes SSH dengan key Jenkins                                                            |
| `docker exec` gagal dengan opsi aneh                | Urutan opsi salah                                                | Opsi sebelum nama container: `docker exec -it rxgogs /bin/bash`                           |
| File config Gogs dimiliki root                      | `docker exec` tanpa `-u git`                                     | Ulangi dengan `-u git`, atau `chown` ke user `git`                                        |
| Commit tes nyasar ke repo kerja                     | `cd` gagal lalu perintah berikutnya tetap jalan                  | Hapus dengan `git log -1` lalu `git reset --hard HEAD~1`; pakai satu perintah per baris   |

---

## Bagian G. Contekan cepat

```sh
# Status semua container
$ docker ps --format '{{.Names}} {{.Status}}'

# Port yang dipublish
$ docker port rxgogs
$ docker port hoverlint

# Siapa saja di network
$ docker network inspect rxgogsnet --format '{{range .Containers}}{{.Name}} {{end}}'

# Log
$ docker logs hoverlint --tail 30
$ docker logs rxgogs --tail 50
$ tail -40 ~/Devel/001-bficx/rumpon/hoverlint-local/hostdata/bghook.log

# Masuk ke container Gogs
$ docker exec -it rxgogs /bin/bash

# Terapkan perubahan compose
$ docker compose up -d

# Ulang total stack Gogs (setelah ubah app.ini)
$ docker compose down && docker compose up -d

# Lihat config hook satu repo
$ docker exec -u git rxgogs cat /data/git/gogs-repositories/USER/REPO.git/custom_hooks/repo.json

# Jenkins
$ sudo systemctl status jenkins --no-pager
$ sudo systemctl restart jenkins

# nginx
$ sudo nginx -t && sudo systemctl reload nginx
```

## Urutan singkat kalau mulai dari nol

1. hoverlint: `docker compose up -d` (A1), cek log dan network (A2, A3), tes curl (A4).
2. Gogs: compose, port 52222 dan 3000, volume, network (B1), `app.ini` (B2), `docker compose down && up -d`.
3. `lint.json` (B4), cek template hook (B5), repo lama pakai `rewrite-all` (B6).
4. SSH: key, daftar di Gogs, config, tes (Bagian C).
5. Tes end-to-end: tolak, terima, hoverlint mati (Bagian D).
6. Jenkins: instal, cek jangkauan dari container, key deploy, job multibranch, webhook port 8080 (Bagian E).
