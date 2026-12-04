# System Architecture

## Tech Stack

| Component          | Technology            | Purpose                          |
| ------------------ | --------------------- | -------------------------------- |
| Frontend           | React Native + Expo   | Mobile application               |
| Backend            | Express.js            | Custom REST API & business logic |
| Database           | Supabase (PostgreSQL) | Data storage                     |
| Backend Deployment | Vercel                | Deploy Express.js API            |
| Mobile Build       | Expo / EAS            | Build Android `.apk`             |

---

## Architecture Overview

```text
┌─────────────────────────────┐
│     React Native + Expo     │
│                             │
│       Mobile Client         │
└──────────────┬──────────────┘
               │
               │ HTTPS / REST API
               ▼
┌─────────────────────────────┐
│         Express.js          │
│                             │
│      Custom REST API        │
│   Authentication & Logic    │
└──────────────┬──────────────┘
               │
               │ Supabase Client
               ▼
┌─────────────────────────────┐
│          Supabase           │
│                             │
│       PostgreSQL DB         │
└─────────────────────────────┘
```

## Components

### Frontend — React Native + Expo

Responsible for:

* User and admin interfaces
* Navigation
* User input
* Sending requests to the backend
* Displaying API responses

During development, the application can be tested using **Expo Go**.

### Backend — Express.js

Acts as the application's API layer.

Responsible for:

* Authentication and authorization
* Request validation
* Business logic
* Item management
* Borrowing management
* Communication with Supabase

The frontend does not access the database directly.

### Database — Supabase

Supabase provides the PostgreSQL database used to store:

* Users
* Items
* Categories
* Borrowing transactions
* Borrowing status
* Borrowing history

Basic relationship:

```text
Categories
  │
  │ 1:N
  ▼
Items ◄── N:1 ── Borrowings ── 1:N ── Users
```

---

## Borrowing Flow

```text
User
 │
 │ Submit borrowing request
 ▼
Express.js API
 │
 │ Validate & create request
 ▼
Supabase
 │
 ▼
Pending
 │
 ├──────────────► Rejected
 │
 ▼
Approved
 │
 ▼
Borrowed
 │
 ▼
Returned
 │
 ▼
Item Available
```

---

## Deployment

### Backend

```text
Git Repository
      │
      ▼
    Vercel
      │
      ▼
Express.js API
```

The Express.js backend is deployed through Vercel from the Git repository.

- **Root Directory** di Vercel: `apps/api` (repo ini berisi beberapa project).
- **Entry point**: `apps/api/api/index.js` mengekspor app Express untuk fungsi serverless. Tidak ada `app.listen()` di jalur ini.
- **Rewrite**: `apps/api/vercel.json` meneruskan semua URL ke fungsi tersebut, sehingga path tetap `/api/...`.
- **Environment variable** diisi di dashboard Vercel: `DATA_STORE=supabase`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_ANON_KEY`, dan `LOG_LEVEL`.
- Jalan lokal tetap memakai `src/index.js` (`npm run start`).

### Mobile Application

```text
React Native
      │
      ▼
     Expo
      │
      ├──► Expo Go (Development)
      │
      └──► EAS Build → Android APK
```

Environment variables are used for API and database configuration. Sensitive credentials are not stored directly in the source code.

# Struktur Folder

## Gambaran besar (monorepo)

```text
borrow/
├── README.md          deskripsi masalah, fitur, cara menjalankan
├── architecture.md    dokumen ini
├── API.md             daftar endpoint REST
├── package.json       hanya shortcut script (npm run api, npm test, ...), tanpa dependensi
└── apps/
    ├── api/           backend Express.js  → di-deploy ke Vercel
    └── mobile/        aplikasi Expo       → di-build jadi APK lewat EAS
```

**Kenapa satu repo berisi dua aplikasi?**
Backend dan mobile berubah bersamaan. Contohnya, menambah field baru di peminjaman berarti mengubah API dan layar sekaligus. Kalau keduanya ada di satu repo, perubahan itu cukup satu commit dan dokumentasinya juga cukup satu.

**Kenapa tetap dipisah per folder di `apps/`?**
Tiap aplikasi punya `package.json`, `node_modules`, test, dan target deploy sendiri. Vercel cukup melihat `apps/api` dan EAS cukup melihat `apps/mobile`. Paket React Native tidak ikut ter-install di server, dan begitu juga sebaliknya. Root repo sengaja tidak punya dependensi supaya tidak ada aplikasi yang diam-diam bergantung pada root.

---

## Backend — `apps/api`

```text
apps/api/
├── api/index.js        entry point Vercel (serverless, tanpa app.listen)
├── vercel.json         semua URL → api/index.js
├── db/schema.sql       skema tabel + fungsi stok atomik untuk Supabase
├── scripts/            alat bantu sekali jalan (create-admin)
├── tests/
│   ├── unit/           uji service, domain, lib (pakai repo memory)
│   ├── integration/    uji HTTP end-to-end terhadap app Express
│   └── helpers/        factory data uji
└── src/
    ├── index.js        entry point lokal (npm start → app.listen)
    ├── bootstrap.js    merakit app sesuai mode: supabase | memory
    ├── app.js          factory Express: middleware + router (dependensi di-inject)
    │
    ├── routes/         daftar URL + middleware hak akses per URL
    ├── controllers/    terjemahkan HTTP ⇄ pemanggilan service (tipis, tanpa logika)
    ├── middlewares/    auth (cek token & role), upload (multer), error handler
    │
    ├── services/       ATURAN BISNIS: pinjam, approve, stok, role, ...
    ├── domain/         kosakata & aturan murni: konstanta status/role, state machine peminjaman
    │
    ├── repositories/   akses data, dua implementasi dengan kontrak yang sama
    │   ├── memory/     in-memory (mode demo & test)
    │   └── supabase/   PostgreSQL via Supabase (produksi)
    ├── auth/           penyedia login: memory (JWT lokal) | supabase
    ├── storage/        penyimpanan foto: disk lokal | Supabase Storage
    │
    ├── config/         baca .env, buat client Supabase
    └── lib/            utilitas umum: validators, dates, errors, logger
```

### Alur satu request

```text
HTTP request
   → routes/          (URL ini butuh login? harus admin?)
   → middlewares/     (cek token, ambil user + role dari DB)
   → controllers/     (ambil req.params / req.body, panggil service)
   → services/        (validasi + aturan bisnis, pakai domain/)
   → repositories/    (baca/tulis data: memory atau supabase)
   ← controllers/     (bungkus hasil jadi JSON { success, data })
   ← middlewares/error (jika ada error → JSON error dengan status yang tepat)
```

### Kenapa disusun berlapis seperti ini?

| Keputusan | Alasan |
| --- | --- |
| **Layered architecture** (routes → controllers → services → repositories) | Tiap lapisan punya satu tugas. Kalau ada bug di aturan stok, cukup cari di `services/`. Kalau URL berubah, cukup ubah `routes/`. Pola ini umum di proyek Express, jadi mudah dikenali orang lain. |
| **Controller tipis, logika di service** | Aturan bisnis tidak tahu apa-apa soal `req`/`res`, jadi bisa diuji langsung tanpa server HTTP. Sebagian besar test unit menguji `services/`. |
| **`domain/` terpisah dari `services/`** | `domain/` berisi hal yang paling jarang berubah dan tidak bergantung pada apa pun: daftar status, role, dan transisi status yang sah (`pending → approved → borrowed → returned`). Service memakainya, bukan sebaliknya. |
| **Repository dengan dua implementasi** | `memory/` membuat app langsung jalan tanpa akun Supabase (demo) dan membuat test cepat serta stabil. `supabase/` dipakai di produksi. Service tidak tahu sedang memakai yang mana. |
| **`auth/` dan `storage/` juga bisa ditukar** | Alasannya sama dengan repository: login dan upload foto bergantung pada layanan luar, jadi dibungkus supaya mode demo/test tidak butuh internet. |
| **Dependency injection lewat factory** (`createApp`, `createServices`) | `bootstrap.js` adalah satu-satunya tempat yang memutuskan "pakai Supabase atau memory". File lain cukup menerima apa yang diberikan, sehingga test bisa menyuntikkan repo palsu atau jam palsu (`clock`). |
| **Dua entry point** (`src/index.js` dan `api/index.js`) | Lokal butuh `app.listen()`, sedangkan Vercel (serverless) justru tidak boleh. Keduanya memanggil `bootstrap.js` yang sama, jadi perilaku app identik. |
| **Satu file router** (`routes/index.js`) | Dengan sekitar 20 endpoint, semua URL dan hak aksesnya bisa dibaca dari atas ke bawah dalam satu layar. Itu lebih mudah diaudit daripada tersebar di banyak file. |

---

## Mobile — `apps/mobile`

```text
apps/mobile/
├── app.json, eas.json  konfigurasi Expo & profil build APK
├── assets/images/      ikon aplikasi & splash screen
├── tests/              uji logika murni & service (tanpa emulator)
└── src/
    ├── app/            RUTE (expo-router: 1 file = 1 layar)
    │   ├── _layout.tsx        root: AuthProvider + proteksi rute
    │   ├── (auth)/            login, register         (hanya saat belum login)
    │   ├── (tabs)/            tab utama: beranda, barang, request, user, profil
    │   ├── item/[id].tsx      detail barang
    │   ├── request/[id].tsx   detail peminjaman
    │   └── admin/item-form    form tambah/edit barang
    │
    ├── features/       isi layar yang besar / dipakai beberapa rute
    │                   (dashboard, item-list, requests-list, profile-form)
    ├── components/     komponen UI kecil yang bisa dipakai ulang (tombol, kartu, picker)
    ├── contexts/       state global: sesi login (AuthProvider)
    ├── hooks/          hook reusable: useLoad (loading, error, cache, refresh)
    │
    ├── services/       SATU-SATUNYA pintu ke backend
    │   ├── http.ts     axios + token + retry GET
    │   ├── api.ts      fungsi per endpoint (items.list, borrows.create, ...)
    │   ├── types.ts    tipe data dari API
    │   └── client.ts   instance siap pakai untuk seluruh app
    ├── lib/            logika murni: format tanggal, label status, validasi, cache, notifikasi
    └── constants/      warna & tema
```

### Kenapa disusun seperti ini?

| Keputusan | Alasan |
| --- | --- |
| **`src/app/` hanya berisi rute** | Expo Router menjadikan setiap file di `app/` sebagai layar. Kalau komponen biasa ikut ditaruh di sana, komponen itu ikut jadi URL. Karena itu file rute dibuat tipis: cek hak akses lalu render dari `features/`. Contohnya `(tabs)/items.tsx` cuma 8 baris. |
| **Grup `(auth)` dan `(tabs)`** | Tanda kurung tidak masuk ke URL. Gunanya untuk mengelompokkan layar yang punya layout sama: layar login tanpa tab, layar utama dengan tab bar. |
| **`features/` dipisah dari `components/`** | `components/` berisi potongan UI generik yang tidak tahu soal peminjaman, misalnya tombol atau kartu. `features/` berisi layar yang tahu soal bisnis: memanggil API dan menampilkan daftar barang. Satu fitur bisa dipakai beberapa rute, misalnya `ItemList` untuk user dan admin. |
| **`services/` sebagai satu pintu ke API** | Layar tidak pernah memanggil axios langsung. Kalau base URL, token, atau format respons berubah, cukup ubah di satu folder ini. `api.ts` menerima client HTTP dari luar, jadi bisa diuji dengan HTTP palsu. |
| **`lib/` berisi fungsi murni** | Fungsi seperti format tanggal, label status, dan validasi form tidak bergantung pada React Native, sehingga bisa diuji dengan `npm test` (test runner bawaan Node) tanpa emulator. |
| **`contexts/` hanya untuk sesi login** | Sesi login adalah satu-satunya state yang dibutuhkan hampir semua layar. Data lain dimuat per layar lewat `useLoad`, jadi tidak perlu Redux atau state manager tambahan. |

---

## Prinsip yang dipakai di kedua aplikasi

1. **Pisahkan "apa" dari "bagaimana".** Aturan bisnis (`services/`, `domain/`, `lib/`) tidak bergantung pada framework. Express, Supabase, dan React Native hanya ada di pinggir.
2. **Yang paling penting paling mudah diuji.** Logika peminjaman dan stok bisa diuji tanpa database, tanpa server, dan tanpa HP.
3. **Satu tempat untuk satu keputusan.** Pemilihan mode data ada di `bootstrap.js`, alamat API ada di `services/client.ts`, dan daftar status ada di `domain/constants.js`.
4. **Ikuti konvensi framework.** Pola `routes/controllers/services` adalah pola umum Express, dan `src/app/` adalah konvensi Expo Router. Orang yang baru membuka repo tidak perlu mempelajari struktur baru.

## Alur status peminjaman
```
pending ──approve──▶ approved ──pickup──▶ borrowed ──return──▶ returned
   │                    │
   ├──reject──▶ rejected└──cancel (admin)──▶ cancelled
   └──cancel (peminjam/admin)──▶ cancelled
```
Stok: ditahan saat **approve**, dikembalikan saat **return** atau **cancel** pada status approved.
Perubahan status memakai compare-and-set (`transition(id, fromStatuses, patch)`) dan stok memakai `adjustStock` atomik,
sehingga dua admin menekan tombol yang sama tidak menggandakan pengurangan stok.

## Keputusan desain
- **Dua mode data**: `memory` membuat app langsung jalan & mudah diuji; `supabase` untuk produksi. Pilihan otomatis dari `.env`.
- **Role selalu dibaca dari DB** pada setiap request (bukan dari token), jadi perubahan role langsung berlaku.
- Barang/user yang punya riwayat tidak dihapus (integritas riwayat); barang cukup dinonaktifkan.
- **Offline hanya baca**: data yang disimpan di device (cache) hanya untuk tampilan saat server tidak bisa dihubungi. Aksi tulis (ajukan pinjaman, approve, pickup, return, cancel) selalu ke server; tanpa jawaban server, aksi dianggap belum terjadi. Server tetap memvalidasi stok dan duplikasi.
- **Retry hanya GET**: request baca yang gagal karena jaringan/5xx diulang maksimal 2 kali. POST/PUT/DELETE tidak diulang agar tidak terjadi dobel.
- **Logging**: API menulis satu baris JSON per event dan per request (method, path, status, durasi). Header, token, dan body tidak pernah dicatat.
- **Notifikasi lokal**: pengingat H-1 tanggal kembali dijadwalkan di perangkat, tanpa server push. Web tidak didukung.
