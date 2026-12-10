---
type: project
topics: [stub-upgrades]
status: done
---
# Rekap Lengkap: Upgrade stubng ke Angular 22 (Node 26)

Dibuat 24 November 2026, berdasarkan seluruh percakapan dan output terminal yang ditempel. Dokumen ini mencatat apa yang dilakukan, alasan di baliknya, apa yang sudah terbukti, dan apa yang belum.

## 1. Ringkasan

- **Tujuan:** upgrade `stubng` dari Angular 21 ke Angular 22 supaya resmi mendukung Node 26 (hanya Angular 22.x yang mencantumkan Node `^26.0.0`).
- **Tempat kerja:** playground `~/Devel/001-bficx/workflow/cstuff/stubng` (`.git` sengaja dihapus). Repo asli: `~/Devel/001-bficx/workflow/stubng`, branch `upgrade/angular-22`.
- **Status playground:** hijau. `npm ci`, `ng lint`, `ng test` (4/4), `make check`, `make dist` lolos, dan `npx eslint .` bersih tanpa warning.
- **Status repo asli:** belum disentuh. Sync, verifikasi, commit, tes hook Gogs, dan PR masih tersisa (bagian 9).
- **Tiga pekerjaan besar:** (1) `ng update` ke Angular 22 beserta perbaikan build, (2) memperbaiki peluncuran Chrome untuk Karma setelah Puppeteer naik ke 25, (3) migrasi config ESLint dari `.eslint.yaml` ke `eslint.config.js`.

## 2. Tahap A: Install dan upgrade Angular

### A1. Install dependency

1. `PUPPETEER_SKIP_DOWNLOAD=true npm install` gagal. Penyebab: `package.json` punya `postinstall` eksplisit (`npx puppeteer browsers install chrome`), dan variabel itu hanya mematikan unduhan internal Puppeteer, bukan script tersebut. Cache Puppeteer juga berisi folder Chrome yang rusak.
2. `npm install --ignore-scripts` berhasil karena melewati semua lifecycle script. Akibat sampingannya: Chrome tidak terunduh (muncul lagi di tahap B).

### A2. `ng update`

| Percobaan                                                                     | Hasil    | Sebab                                                                           |
| ----------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------- |
| `ng update @angular/cli@^22 @angular/core@^22`                                | Gagal    | `@angular-eslint/builder` dan `schematics` mensyaratkan `@angular/cli` >=21 <22 |
| Ditambah `angular-eslint@^22`                                                 | Gagal    | Paket itu tidak ada; proyek hanya punya paket `@angular-eslint/*`               |
| `ng update @angular/core@^22 @angular/cli@^22 @angular-eslint/schematics@^22` | Berhasil | `@angular-eslint` ikut dinaikkan dalam satu transaksi                           |

Versi hasilnya: `@angular/*` 22.3.0, `@angular-eslint/*` 22.8.0, TypeScript 6.0.3.

Migrasi otomatis yang masuk ke kode:

- `ChangeDetectionStrategy.Eager` di `app.component.ts`, `home.component.ts`, `notfound.component.ts`.
- `withXhr()` pada `provideHttpClient` di `app.module.ts` dan `home.component.spec.ts`.
- Dua diagnostik Angular (`nullishCoalescingNotNullable`, `optionalChainNotNullable`) di-suppress di `tsconfig.app.json` dan `tsconfig.spec.json`.
- `istanbul-lib-instrument` ditambahkan ke devDependencies.

Migrasi opsional `migrate-karma-to-vitest` tidak dipilih (eksperimental, di luar scope). Catatan: alasan persis setiap migrasi berasal dari `ng update`, bukan dari verifikasi manual. Kalau reviewer bertanya kenapa `Eager` dan `withXhr`, jawaban jujurnya: itu hasil migrasi resmi untuk mempertahankan perilaku lama; konfirmasi detailnya di release notes Angular 22.

### A3. Perbaikan build

- `ng build` gagal karena `build.prod.ts` tidak ada di file replacement. File itu dibuat oleh `make dist` dan memang tidak ada di source tree. Solusinya memakai `--configuration development` untuk build harian, dan `make dist` untuk build produksi.
- TS 6 menolak `baseUrl` (TS5101, deprecated menuju TS 7). Baris `"baseUrl": "./"` dihapus dari `tsconfig.json`. Alasan aman: proyek tidak punya `paths`, jadi `baseUrl` tidak melakukan apa-apa. Alternatif `ignoreDeprecations: "6.0"` ditolak karena hanya menunda masalah.
- Snippet internet `"paths": { "*": ["./*"] }` ditolak karena wildcard itu mengacaukan resolusi `node_modules`.

## 3. Tahap B: Test runner dan Chrome

Rantai masalahnya berurutan, jadi urutan ini penting untuk dijelaskan:

1. `ng test` gagal: binary Chrome tidak ada (efek `--ignore-scripts`).
2. Firefox dicoba (`karma-firefox-launcher`, `FirefoxHeadless`) dan 4/4 lolos. Ini bukti bahwa masalahnya di Chrome, bukan di tes. Lalu direvert karena proyek memang memakai Chrome dan Firefox hanya alat diagnosis.
3. Unduh ulang Chrome gagal diam-diam: progres 100% tetapi binary `chrome` tidak ada. Akar masalah: bug `extract-zip` di Puppeteer <=24 pada Node baru, ekstraksi terpotong setelah entri pertama dan tetap exit 0. Diperbaiki di `@puppeteer/browsers` 3.0.0 (Puppeteer 25) yang memakai `unzip`/`tar` native.
4. Puppeteer dinaikkan ke 25.18.1, cache dihapus, Chrome 157.0.8103.78 terpasang dengan benar.
5. Muncul error baru: `Can not find the binary [object Promise]`. Di Puppeteer 25, `executablePath()` menjadi async, sedangkan `karma.conf.js` lama menaruh hasilnya langsung ke `process.env.CHROME_BIN`.

Kenapa tidak turun ke Puppeteer 24: bug ekstraksi akan kembali, padahal tujuan upgrade justru kompatibilitas Node baru.

## 4. Tahap C: Solusi akhir `karma.conf.js`

### Opsi yang dipertimbangkan

| Opsi | Keputusan | Alasan |
| --- | --- | --- |
| Hardcode path Chrome | Ditolak | Hanya jalan di satu mesin; versi di path berubah tiap update |
| Async IIFE | Ditolak | Config Karma dibaca sinkron; ada race condition |
| Turun ke Puppeteer 24 | Ditolak | Bug ekstraksi kembali |
| Ganti ke Firefox | Ditolak | Mengganti browser tanpa alasan kuat, tambah dependency |
| Lookup sinkron di cache Puppeteer | **Dipilih** | Deterministik, otomatis mengambil Chrome terbaru |
| Hapus baris `CHROME_BIN` dan atur lewat environment | Alternatif | Nol kode, tapi tiap developer wajib set sendiri; keputusan tim |

### Kode yang dipakai

```js
const { execSync } = require('child_process');
const os = require('os');
const path = require('path');

function findPuppeteerChrome() {
	const cache = process.env.PUPPETEER_CACHE_DIR
		|| path.join(os.homedir(), '.cache', 'puppeteer');
	try {
		return execSync(
			`find "${cache}/chrome" -name chrome -type f ` +
			'2>/dev/null | sort -V | tail -n1',
			{ encoding: 'utf-8' }
		).trim();
	} catch {
		return '';
	}
}

if (!process.env.CHROME_BIN) {
	const found = findPuppeteerChrome();
	if (found) {
		process.env.CHROME_BIN = found;
	}
}
```

Alasan tiap bagian: `CHROME_BIN` yang sudah di-set (misalnya di CI) dihormati; `PUPPETEER_CACHE_DIR` dengan fallback `~/.cache/puppeteer` adalah lokasi default Puppeteer; `sort -V | tail -n1` mengambil versi terbaru; `try/catch` supaya config tidak crash jika Chrome tidak ketemu (launcher lalu mencari Chrome sistem); sinkron karena config dibaca sinkron. Keterbatasan: memakai `find` dan `sort`, jadi hanya Linux/macOS.

## 5. Tahap D: Migrasi ESLint ke flat config

### Kenapa harus pindah

`package.json` memakai ESLint 9. ESLint 9 membaca flat config (`eslint.config.js`) secara default; format lama hanya hidup lewat opt-out dan dihapus di ESLint 10. Selain itu `.eslint.yaml` adalah nama non-standar yang hanya berfungsi karena `angular.json` menunjuknya lewat `eslintConfig`. Setelah migrasi, `angular.json` menunjuk `eslint.config.js`.

### Pemetaan keputusan

| Config lama | Config baru | Alasan |
| --- | --- | --- |
| `env` (browser, node, es6, jasmine, protractor, worker) | paket `globals` | Flat config tidak punya `env` |
| `extends: eslint:recommended` | `@eslint/js` `configs.recommended` | Padanan resmi |
| `parser: @babel/eslint-parser` | Dibuang | `requireConfigFile: false` berarti tidak ada plugin Babel aktif; espree cukup untuk ES2020 |
| `overrides` untuk `*.ts` | `typescript-eslint` presets yang di-`map` dengan `files: ['**/*.ts']` | Flat config tidak punya `overrides`/`extends` |
| `no-unused-vars` untuk TS | Core dimatikan, versi `@typescript-eslint` dipakai | Preset legacy melakukan ini otomatis |
| `ecmaFeatures.legacyDecorators` | Dibuang | Parser TypeScript menangani decorator sendiri |
| Aturan gaya (`indent`, `semi`, `max-len`, `space-*`, dst.) | Dipertahankan apa adanya | Paritas perilaku; migrasi ke `@stylistic` adalah pekerjaan terpisah |
| Tidak ada ignore | `dist/**`, `coverage/**`, `docs/**`, `build.prod.ts` (+ `.angular/**`) | Flat config tidak meng-ignore folder-folder ini otomatis |

### Evaluasi saran DeepSeek

- **Parser Babel untuk `.js`:** ditolak. `karma.conf.js` adalah CommonJS biasa; Babel hanya menambah dependency. Keputusan diuji dengan menjalankan `npx eslint .`, bukan ditebak.
- **Template rules `angular-eslint`:** ditunda. Config lama tidak melint template, jadi menambahkannya adalah perilaku baru, bukan migrasi. Snippet `extends` miliknya juga tidak bekerja dalam array biasa.
- **`make test`/`make check` gagal karena Karma:** benar sebagian, itu masalah `CHROME_BIN` (tahap C), bukan ESLint.

### Temuan dari menjalankannya

1. `npx eslint .` pertama melaporkan satu error di `build.prod.ts` (`space-infix-ops`). File itu dihasilkan `make dist` dan ditimpa tiap build, jadi diabaikan lewat `ignores`, bukan diperbaiki.
2. `ng lint` lolos setelah itu.
3. Tes sabotase (`const a = ( 1 );` di `src/zz.ts`) menghasilkan 3 error, membuktikan aturan benar-benar aktif dan bukan sekadar "lolos karena tidak ada yang dilint". File itu sudah dihapus.
4. Setelah file lama dihapus, ESLint 9 mulai melaporkan `Unused eslint-disable directive` di `pipes.ts` baris 77 (default `reportUnusedDisableDirectives` di v9 adalah `warn`, di v8 mati). Jalan keluar yang dipilih: `{ linterOptions: { reportUnusedDisableDirectives: 'off' } }`, supaya perilakunya sama dengan config lama dan `pipes.ts` tidak disentuh.

## 6. Tahap E: Audit menyeluruh

Audit dilakukan dengan grep dan diff, lalu hasilnya diperbaiki:

| Temuan | Perbaikan |
| --- | --- |
| `@eslint/js` dan `globals` dipakai config tetapi belum ada di `package.json` (hanya kebetulan ter-hoist) | `npm i -D @eslint/js@^9 globals` |
| `karma-firefox-launcher` masih di `devDependencies` | `npm uninstall` |
| `@typescript-eslint/eslint-plugin` dan `/parser` sisa config lama | `npm uninstall`; `typescript-eslint` menggantikan |
| `.eslint.yaml.bak` tertinggal | Dihapus |
| `.gitignore` memakai pola whitelist dengan `!.eslint.yaml` | Diganti `!eslint.config.js`; tanpa ini file config baru tidak ikut commit |
| `src/zz.ts` (file tes) masih ada karena `rm` meminta konfirmasi | `rm -f` |
| `src/app/pipes.ts` berubah padahal tidak ada di rekap | Diselidiki: hanya `// eslint-disable-line` yang hilang. Cap waktunya sama dengan file yang diubah `eslint . --fix`, jadi hampir pasti dari `--fix`. Dikembalikan ke versi repo asli |
| Puppeteer dipakai di tempat lain? | Tidak: hanya `karma.conf.js` dan `postinstall` |
| Dukungan Node 26 | `ng version` tanpa warning; tidak ada `engines`, `.nvmrc`, Dockerfile, Jenkinsfile di stubng |
| Vulnerabilities | Awal 40; sekarang 14 (1 low, 12 moderate, 1 high), semuanya di devDependencies; `npm audit --omit=dev` = 0. Tidak di-`audit fix --force` karena di luar scope |

Pemeriksaan hook Gogs: `bfi-ghooks` memanggil **`bfi-eslint`** lewat stdin (`lint_ecmascript.go`), yaitu tool dan aturan BFI sendiri (proyek `codeconv-ecmascript`), jadi hook tampaknya tidak membaca `eslint.config.js` repo. **Ini belum terbukti**: isi `lint_ecmascript.go` belum dibaca dan push belum dites.

Clean build dari nol (`rm -rf node_modules dist .angular build.prod.ts`, lalu `npm ci`, `make check`, `make dist`) lolos, dan `npm ci` yang sukses membuktikan `package.json` dan `package-lock.json` sinkron.

## 7. Perbandingan akhir playground vs repo asli

Setelah `pipes.ts` dikembalikan, `rsync -avnc` (dry run, checksum) menunjukkan tepat 14 file:

- **Root (9):** `.gitignore`, `angular.json`, `eslint.config.js` (baru), `karma.conf.js`, `package-lock.json`, `package.json`, `tsconfig.json`, `tsconfig.app.json`, `tsconfig.spec.json`.
- **src (5):** `app.component.ts`, `app.module.ts`, `home.component.ts`, `home.component.spec.ts`, `notfound.component.ts`.
- **Dihapus:** `.eslint.yaml` (lewat `git rm`).

Diff tiap file dicocokkan satu per satu dengan rekap dan tidak ada perubahan di luar yang tercatat. Catatan: dry run `rsync -a` tanpa `-c` sempat menampilkan puluhan file yang isinya sama (hanya waktu modifikasinya beda); itu bukan perubahan sungguhan.

## 8. Koreksi dan batas pengetahuan

- Draft commit message awal saya sebut ada baris body >72 karakter. **Itu salah**; semua baris <=72. Cek tetap bisa dilakukan dengan awk.
- Hitungan `git status` yang saya sebut sempat membingungkan. Yang benar: 13 file *modified* (termasuk `package-lock.json`), 1 *untracked* (`eslint.config.js`), 1 *deleted* (`.eslint.yaml`).
- Saran memisah commit ESLint dari upgrade ada syaratnya: setiap commit harus lolos `make check` sendiri.
- **Tidak terverifikasi:** isi akhir `eslint.config.js` (apakah `linterOptions` dan `.angular/**` sudah ditambahkan; output bersih mengindikasikan `linterOptions` sudah, tetapi cek dengan `grep -n "linterOptions\|.angular" eslint.config.js`), perilaku hook Gogs, kondisi repo asli, dan alasan resmi migrasi Angular (`Eager`, `withXhr`).
- `make check` hanya menjalankan `ng lint` (pola di `angular.json`), jadi `karma.conf.js` dan `eslint.config.js` hanya terlint oleh `npx eslint .`. Keduanya sudah bersih.

## 9. Yang masih harus dikerjakan

1. Sync ke repo asli: `rsync -avc` (tanpa `-n`, dengan exclude `node_modules`, `dist`, `docs`, `.angular`, `build.prod.ts`), lalu `git rm .eslint.yaml`.
2. Di repo asli: `git status` (pola di atas), `git check-ignore -v eslint.config.js` (harus kosong), `npm ci`, `make check`, `make dist`. Versi di `build.prod.ts` harus dari git tag, bukan `devel`, dan `git status` tidak boleh menampilkan `build.prod.ts`, `dist/`, `docs/`.
3. Baca `bfi-ghooks/lint_ecmascript.go` untuk memastikan config mana yang dipakai hook.
4. Commit sesuai alur BFITech (judul imperatif <=60 karakter, body <=72 karakter per baris, tanpa ID Gogs/Kanboard). Usulan: (a) upgrade Angular 22 dan dependency, (b) Karma/Puppeteer, (c) ESLint flat config. Verifikasi dengan `git rebase -i master --exec "make check"`; jika ESLint ikut ter-bump di commit (a) sehingga lint pecah, gabungkan (c) ke (a).
5. Push branch ke repo uji dulu untuk mengetes hook, lalu merge ke `master`, `git push fork master`, buka PR di Gogs.

### Draft commit untuk Karma

```
Find Chrome synchronously for karma

Puppeteer 25 made executablePath() async, so assigning it to
CHROME_BIN produced "[object Promise]" and karma could not
launch Chrome. Look up the newest Chrome in the Puppeteer
cache with a synchronous find instead, honoring PUPPETEER_CACHE_DIR
and an already set CHROME_BIN. Fall back to the system Chrome
when nothing is found. Linux and macOS only.
```

## 10. Pertanyaan yang mungkin ditanyakan reviewer

- **Kenapa upgrade ke Angular 22?** Hanya 22.x yang resmi mendukung Node 26.
- **Kenapa `--ignore-scripts` saat install?** `postinstall` Puppeteer gagal karena cache Chrome rusak; dipakai hanya untuk install awal, lalu Chrome dipasang benar setelah Puppeteer 25.
- **Kenapa `baseUrl` dihapus?** TS 6 menandainya deprecated, dan proyek tidak punya `paths` sehingga tidak berfungsi.
- **Kenapa Puppeteer 25?** Bug ekstraksi `extract-zip` di versi <=24 pada Node baru.
- **Kenapa `karma.conf.js` begitu panjang?** `executablePath()` jadi async dan config Karma sinkron; lookup sinkron adalah satu-satunya opsi yang deterministik. Alternatif tanpa kode: set `CHROME_BIN` dari environment (keputusan tim).
- **Kenapa config ESLint diganti?** ESLint 9 memakai flat config; format lama tidak dibaca secara default.
- **Kenapa Babel parser dibuang?** Tidak ada plugin Babel aktif, jadi espree menghasilkan hasil yang sama; terbukti `npx eslint .` bersih.
- **Kenapa aturan gaya core dipertahankan?** Paritas dengan config lama; migrasi ke `@stylistic` terpisah.
- **Kenapa `reportUnusedDisableDirectives` dimatikan?** ESLint 9 mengubah default-nya menjadi warning; dimatikan agar perilaku sama dengan config lama.
- **Kenapa 14 vulnerability masih ada?** Semuanya di devDependencies (`--omit=dev` = 0), dan `audit fix --force` berisiko di luar scope.
- **Kenapa ESLint 9.39.5 "deprecated"?** Naik ke ESLint 10 adalah perubahan mayor tersendiri, di luar scope upgrade ini.
