# Modul Alur Pengerjaan Proyek Kelompok 4 (Bertahap v1 $\rightarrow$ v2)

Panduan ini disusun agar **5 anggota kelompok** (**Akbar**, **Maira**, **Andhin**, **Bagus**, dan **Cuti**) dapat mengerjakan proyek **API Layanan Katalog & Peminjaman Buku — Perpusda Sulawesi Tengah** secara bertahap di GitHub sehingga:
1. Setiap anggota memiliki **branch**, **commit atas nama sendiri**, dan **riwayat merge** ke `main` (memenuhi syarat 35% nilai individu).
2. Proyek berkembang rapi dari **versi awal `v1` (Sub-CPMK 4)** menjadi **versi standar industri `v2` (Sub-CPMK 5)** tanpa bentrok (*merge conflict*).

---

## Pembagian Peran & Urutan Pengerjaan

| Urutan | Anggota | Branch | Fokus Pekerjaan |
| :---: | :--- | :--- | :--- |
| **Tahap 0** | **Akbar** | `main` (`tag: v1.0.0`) | Inisialisasi repo GitHub, setup dasar `v1` (`/books` flat JSON), `.gitignore`, dan undang 4 kolaborator. |
| **Tahap 1** | **Maira** | `feat/integrasi-public-api` | Integrasi **Open Library API** & **Nager.Date Holiday API** (+ `AbortSignal.timeout(4000)` & *fallback*). |
| **Tahap 2** | **Andhin** | `feat/keamanan-autentikasi` | CLI `buat-pengguna.js`, validasi `x-api-key`, `POST /login` JWT `HS256`, `wajibLogin`, dan `wajibPeran`. |
| **Tahap 3** | **Akbar** | `feat/rest-versioning` | REST `/v2/books` (filter `?title=`, `?isbn=`, `?category=`), `/v2/loans` (stok & jatuh tempo), + header `Sunset` pada `/v1/books`. |
| **Tahap 4** | **Bagus** | `feat/graphql-client-konsol` | Install `graphql@16`, endpoint `POST /graphql` (query, related data, privasi `loans`, mutation), dan `client-konsol.js`. |
| **Tahap 5** | **Cuti** | `docs/openapi-testing` | Dokumentasi `openapi.yaml`, `postman_collection.json`, `README.md`, merge ke `main`, dan rilis `tag: v2.0.0`. |

> **Aturan Emas Tim:** Kerjakan berurutan dari Tahap 0 $\rightarrow$ Tahap 5. Sebelum membuat branch baru, anggota berikutnya wajib menjalankan `git checkout main` lalu `git pull origin main` agar kode selalu terbaru dan bebas konflik.

---

## Persiapan Git (Dilakukan Sekali di Laptop Masing-Masing)

Setiap anggota wajib mengatur identitas Git sesuai **nama lengkap** dan **email akun GitHub** masing-masing:

```bash
git config --global user.name "Nama Lengkap Anda"
git config --global user.email "email-github-anda@contoh.com"
```

---

## TAHAP 0 — Inisialisasi Proyek `v1` & Repository GitHub (Akbar)

Pada tahap ini **Akbar** menyiapkan fondasi `v1` (tanpa auth, tanpa GraphQL, hanya `/books` versi flat) lalu mengunggahnya ke GitHub.

### 0.1 File yang Disiapkan Akbar

1. **`.gitignore`**
```text
node_modules/
.env
data/pengguna.json
data/kunci-api.json
```

2. **`package.json`**
```json
{
  "name": "projek-api-kelompok-4",
  "version": "1.0.0",
  "description": "API Layanan Katalog & Peminjaman Buku — Perpusda Sulteng",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  },
  "author": "Kelompok 4 - Rekayasa API Universitas Tadulako",
  "license": "ISC"
}
```

3. **`data/buku.json`**
```json
[
  {
    "id": 1,
    "isbn": "9789794613344",
    "title": "Sejarah dan Kebudayaan Kaili di Lembah Palu",
    "author": "Masyhuddin Masyuda",
    "category": "Koleksi Deposit Sulteng",
    "shelf": "Lt. 2 - Rak Referensi Daerah",
    "totalStock": 5,
    "availableStock": 4
  },
  {
    "id": 2,
    "isbn": "9786020332956",
    "title": "Misteri Megalitikum Taman Nasional Lore Lindu",
    "author": "Iksam Djorimi",
    "category": "Arkeologi & Sejarah",
    "shelf": "Lt. 2 - Rak Budaya Nusantara",
    "totalStock": 3,
    "availableStock": 3
  },
  {
    "id": 3,
    "isbn": "9786024246945",
    "title": "Laut Biru Kepulauan Togean dan Ekosistem Teluk Tomini",
    "author": "Rizka Ardiansyah",
    "category": "Sains & Lingkungan",
    "shelf": "Lt. 1 - Rak Umum Sains",
    "totalStock": 4,
    "availableStock": 4
  }
]
```

4. **`data/peminjaman.json`**
```json
[
  {
    "id": 1,
    "bookId": 1,
    "userId": 2,
    "borrowerName": "Moh Akbar Nusantara",
    "borrowDate": "2026-11-28",
    "dueDate": "2026-12-05",
    "holidayAdjusted": false,
    "holidayNote": "Jatuh tempo jatuh pada hari layanan Perpusda Sulteng",
    "status": "borrowed"
  }
]
```

5. **`server.js` (Versi Awal `v1` Sederhana)**
```javascript
const http = require('http');
const fs = require('fs/promises');
const path = require('path');

const PORT = Number(process.env.PORT) || 3000;
const FILE_BUKU = path.join(__dirname, 'data', 'buku.json');

function kirimJSON(res, statusCode, data) {
  const body = JSON.stringify(data);
  res.writeHead(statusCode, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body)
  });
  res.end(body);
}

function kirimError(res, statusCode, pesan) {
  kirimJSON(res, statusCode, { error: pesan });
}

async function bacaDataBuku() {
  const isi = (await fs.readFile(FILE_BUKU, 'utf8')).trim();
  return isi ? JSON.parse(isi) : [];
}

function bentukBukuV1(buku) {
  return {
    id: buku.id,
    isbn: buku.isbn,
    title: buku.title,
    author: buku.author,
    category: buku.category,
    stock: buku.availableStock
  };
}

async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  if (segmen[0] !== 'books' || segmen.length > 2) {
    return kirimError(res, 404, 'Endpoint tidak ditemukan');
  }

  const daftarBuku = await bacaDataBuku();

  if (segmen.length === 1) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung`);
    }
    return kirimJSON(res, 200, daftarBuku.map(bentukBukuV1));
  }

  const id = Number(segmen[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
  }

  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }
  return kirimJSON(res, 200, bentukBukuV1(buku));
}

const server = http.createServer(async (req, res) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
  try {
    await router(req, res);
  } catch (err) {
    console.error(err);
    kirimError(res, 500, 'Terjadi kesalahan pada server');
  }
});

server.listen(PORT, () => {
  console.log(`Server v1 berjalan di http://localhost:${PORT}`);
});
```

### 0.2 Perintah Git Akbar (Push `v1` & Undang Kolaborator)

1. Buat repository kosong baru di GitHub (misalnya `api-perpusda-sulteng-kelompok4`).
2. Jalankan perintah berikut di terminal folder proyek:

```bash
git init
git add .gitignore package.json data/buku.json data/peminjaman.json server.js
git status
git commit -m "Kondisi awal v1: API katalog buku Perpusda Sulteng"
git branch -M main
git tag v1.0.0
git remote add origin https://github.com/USERNAME_AKBAR/api-perpusda-sulteng-kelompok4.git
git push -u origin main
git push origin v1.0.0
```

3. Di halaman GitHub repo $\rightarrow$ **Settings** $\rightarrow$ **Collaborators** $\rightarrow$ **Add people**: undang akun GitHub **Maira**, **Andhin**, **Bagus**, dan **Cuti** (pastikan semuanya menekan *Accept Invitation*).

---

## TAHAP 1 — Integrasi 2 Public API dengan Resilience (Maira)

**Tugas Maira:** Menambahkan fungsi pemanggil **Open Library API** dan **Nager.Date Public Holiday API** dengan `AbortSignal.timeout(4000)` dan mekanisme *fallback* agar server tidak crash jika API eksternal lambat/mati.

### 1.1 Ambil Repo & Buat Branch
```bash
git clone https://github.com/USERNAME_AKBAR/api-perpusda-sulteng-kelompok4.git
cd api-perpusda-sulteng-kelompok4
git switch -c feat/integrasi-public-api
```

### 1.2 Kode yang Ditambahkan Maira ke `server.js`
Tambahkan fungsi helper waktu dan 2 Public API berikut di `server.js` (di atas `bentukBukuV1`):

```javascript
// ---------- helper waktu & normalisasi ----------
function normalisasiIsbn(isbn) {
  return String(isbn || '').replace(/[-\s]/g, '').trim().toUpperCase();
}

function tanggalHariIniWita() {
  return new Intl.DateTimeFormat('en-CA', {
    timeZone: 'Asia/Makassar',
    year: 'numeric',
    month: '2-digit',
    day: '2-digit'
  }).format(new Date());
}

function formatTanggalUtc(objekTanggal) {
  const tahun = objekTanggal.getUTCFullYear();
  const bulan = String(objekTanggal.getUTCMonth() + 1).padStart(2, '0');
  const hari = String(objekTanggal.getUTCDate()).padStart(2, '0');
  return `${tahun}-${bulan}-${hari}`;
}

// ---------- integrasi 2 public API dengan resilience ----------
async function ambilMetadataOpenLibrary(isbn) {
  const isbnBersih = normalisasiIsbn(isbn);
  const url = `https://openlibrary.org/api/books?bibkeys=ISBN:${encodeURIComponent(isbnBersih)}&format=json&jscmd=data`;
  console.log(`  memanggil Open Library untuk ISBN: ${isbnBersih}`);

  let res;
  try {
    res = await fetch(url, { signal: AbortSignal.timeout(4000) });
  } catch (err) {
    return {
      source: 'Open Library (Fallback)',
      found: false,
      isbn: isbnBersih,
      title: null,
      authors: [],
      publisher: null,
      publishDate: null,
      numberOfPages: null,
      infoUrl: null,
      note: `Fallback aktif: Open Library tidak dapat dihubungi (${err.message})`
    };
  }

  if (!res.ok) {
    return {
      source: 'Open Library (Fallback)',
      found: false,
      isbn: isbnBersih,
      title: null,
      authors: [],
      publisher: null,
      publishDate: null,
      numberOfPages: null,
      infoUrl: null,
      note: `Fallback aktif: Open Library menjawab status ${res.status}`
    };
  }

  const data = await res.json();
  const info = data?.[`ISBN:${isbnBersih}`] || null;
  if (!info) {
    return {
      source: 'Open Library',
      found: false,
      isbn: isbnBersih,
      title: null,
      authors: [],
      publisher: null,
      publishDate: null,
      numberOfPages: null,
      infoUrl: null,
      note: 'ISBN belum terdaftar di Open Library (menggunakan metadata lokal)'
    };
  }

  return {
    source: 'Open Library',
    found: true,
    isbn: isbnBersih,
    title: info.title || null,
    authors: Array.isArray(info.authors) ? info.authors.map((a) => a.name).filter(Boolean) : [],
    publisher: Array.isArray(info.publishers) && info.publishers.length > 0
      ? info.publishers.map((p) => p.name).filter(Boolean).join(', ')
      : null,
    publishDate: info.publish_date || null,
    numberOfPages: typeof info.number_of_pages === 'number' ? info.number_of_pages : null,
    infoUrl: info.url || null,
    note: 'Metadata bibliografi berhasil diperkaya dari Open Library'
  };
}

async function cekHariLiburNager(tahun) {
  const url = `https://date.nager.at/api/v3/PublicHolidays/${tahun}/ID`;
  console.log(`  memanggil Nager.Date untuk kalender libur tahun: ${tahun}`);

  let res;
  try {
    res = await fetch(url, { signal: AbortSignal.timeout(4000) });
  } catch (err) {
    return { berhasil: false, daftarLibur: [], catatanError: `Nager.Date gagal dihubungi (${err.message})` };
  }

  if (!res.ok) {
    return { berhasil: false, daftarLibur: [], catatanError: `Nager.Date status ${res.status}` };
  }

  const daftarLibur = await res.json();
  return { berhasil: true, daftarLibur: Array.isArray(daftarLibur) ? daftarLibur : [], catatanError: null };
}

async function statusLayananHariIni() {
  const tanggal = tanggalHariIniWita();
  const [tahun, bulan, hari] = tanggal.split('-').map(Number);
  const hariMinggu = new Date(Date.UTC(tahun, bulan - 1, hari)).getUTCDay() === 0;
  const hasilNager = await cekHariLiburNager(tahun);
  const liburHariIni = hasilNager.daftarLibur.find((h) => h.date === tanggal) || null;
  const isOpen = !hariMinggu && !liburHariIni;

  let note = 'Buka layanan normal Perpusda Sulteng (08.00 - 16.00 WITA)';
  if (!hasilNager.berhasil) {
    note = `Jadwal lokal (Fallback aktif: ${hasilNager.catatanError})`;
  } else if (liburHariIni) {
    note = `Tutup layanan karena Libur Nasional: ${liburHariIni.localName}`;
  } else if (hariMinggu) {
    note = 'Tutup layanan rutin hari Minggu';
  }

  return {
    date: tanggal,
    timezone: 'Asia/Makassar (WITA)',
    isOpen,
    isSunday: hariMinggu,
    isNationalHoliday: Boolean(liburHariIni),
    holidayName: liburHariIni ? liburHariIni.localName : null,
    source: hasilNager.berhasil ? 'Nager.Date Public Holiday API' : 'Fallback Kalender Lokal',
    note
  };
}

async function hitungJatuhTempoKerja(tanggalPinjam) {
  const [thn, bln, hr] = tanggalPinjam.split('-').map(Number);
  const kandidat = new Date(Date.UTC(thn, bln - 1, hr));
  kandidat.setUTCDate(kandidat.getUTCDate() + 7);

  const cacheTahun = new Map();
  let adaFallback = false;
  let alasanFallback = '';

  async function liburTahun(y) {
    if (!cacheTahun.has(y)) {
      const h = await cekHariLiburNager(y);
      if (!h.berhasil) { adaFallback = true; alasanFallback = h.catatanError; }
      cacheTahun.set(y, h.daftarLibur);
    }
    return cacheTahun.get(y);
  }

  const alasanGeser = [];
  for (let i = 0; i < 30; i++) {
    const tglStr = formatTanggalUtc(kandidat);
    const libur = (await liburTahun(kandidat.getUTCFullYear())).find((h) => h.date === tglStr);
    if (libur) {
      alasanGeser.push(`${tglStr} (${libur.localName})`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }
    if (kandidat.getUTCDay() === 0) {
      alasanGeser.push(`${tglStr} (Hari Minggu)`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }
    break;
  }

  return {
    dueDate: formatTanggalUtc(kandidat),
    holidayAdjusted: alasanGeser.length > 0,
    holidayNote: alasanGeser.length > 0
      ? `Jatuh tempo digeser otomatis melewati: ${alasanGeser.join(', ')}`
      : (adaFallback ? `Kalender lokal (Fallback: ${alasanFallback})` : 'Jatuh tempo jatuh pada hari layanan Perpusda Sulteng')
  };
}
```

### 1.3 Commit & Merge ke `main` (Maira)
```bash
git add server.js
git commit -m "Tambah integrasi Open Library dan Nager.Date dengan timeout serta fallback"
git push -u origin feat/integrasi-public-api
git checkout main
git merge feat/integrasi-public-api
git push origin main
```

---

## TAHAP 2 — Keamanan Berlapis & Autentikasi (Andhin)

**Tugas Andhin:** Membuat `buat-pengguna.js`, menambahkan validasi `x-api-key`, `POST /login` (JWT `HS256`), serta middleware `wajibLogin` dan `wajibPeran`.

### 2.1 Tarik Perubahan Terbaru & Buat Branch
```bash
git clone https://github.com/USERNAME_AKBAR/api-perpusda-sulteng-kelompok4.git
cd api-perpusda-sulteng-kelompok4
git checkout main
git pull origin main
git switch -c feat/keamanan-autentikasi
```

### 2.2 File Baru & Konfigurasi Lokal Andhin
1. Buat file **`buat-pengguna.js`** (akan di-commit ke Git) — memakai `crypto.randomBytes(16)` + `crypto.scryptSync`, serta aman jika `data/pengguna.json` kosong. *(Salin lengkap dari `buat-pengguna.js` proyek).*
2. Buat file lokal **`.env`** dan **`data/kunci-api.json`** (TIDAK di-commit karena masuk `.gitignore`), lalu daftarkan 2 akun awal:
```bash
node buat-pengguna.js pustakawan1 sulteng2026 admin "Pustakawan Utama Perpusda"
node buat-pengguna.js F5512520037 kaili2026 member "Moh Akbar Nusantara"
```

### 2.3 Kode yang Ditambahkan Andhin ke `server.js`
1. Di bagian atas `server.js`, impor `crypto` dan baca `RAHASIA_TOKEN` dari `.env`:
```javascript
const crypto = require('crypto');
const RAHASIA_TOKEN = process.env.RAHASIA_TOKEN;
const MASA_TOKEN = 3600;
if (!RAHASIA_TOKEN) {
  console.error('RAHASIA_TOKEN belum diatur. Jalankan: node --watch --env-file=.env server.js');
  process.exit(1);
}
const FILE_PENGGUNA = path.join(__dirname, 'data', 'pengguna.json');
const FILE_KUNCI_API = path.join(__dirname, 'data', 'kunci-api.json');
```
2. Tambahkan fungsi keamanan (`periksaKunciApi`, `bandingkanAman`, `passwordCocok`, `keBase64Url`, `tandaTangan`, `buatToken`, `bacaToken`, `bacaPengguna`, `wajibLogin`, `wajibPeran`) dan handler `tanganiLogin` di `server.js`.
3. Pasang `await periksaKunciApi(req)` dan route `POST /login` di awal fungsi `router`.

### 2.4 Commit & Merge ke `main` (Andhin)
Pastikan `.env`, `data/pengguna.json`, dan `data/kunci-api.json` **tidak** muncul di `git status`!
```bash
git status
git add buat-pengguna.js server.js
git commit -m "Tambah buat-pengguna.js, validasi x-api-key, login JWT HS256, dan middleware role"
git push -u origin feat/keamanan-autentikasi
git checkout main
git pull origin main
git merge feat/keamanan-autentikasi
git push origin main
```

---

## TAHAP 3 — REST `/v2` Berelasi & Deprecation `/v1` (Akbar)

**Tugas Akbar:** Mengembangkan endpoint `/v2/books` (filter `?title=`, `?isbn=`, `?category=`, `openLibraryReference`, auto-fill dari Open Library) dan `/v2/loans` (otomatisasi stok & jatuh tempo Nager.Date + isolasi kepemilikan `member`), serta memindahkan `/books` lama menjadi `/v1/books` dengan header `Sunset`.

### 3.1 Tarik Perubahan Terbaru & Buat Branch
```bash
git checkout main
git pull origin main
git switch -c feat/rest-versioning
```

### 3.2 Perubahan di `server.js` oleh Akbar
1. Tambahkan konstanta `TANGGAL_V1_BERAKHIR = '2027-06-30T00:00:00Z'` dan `FILE_PEMINJAMAN = path.join(__dirname, 'data', 'peminjaman.json')`.
2. Tambahkan `bentukBukuV2`, `siapkanDataBukuBersih`, `tambahDataBuku`, `ubahDataBuku`, `hapusDataBuku`, `tambahDataPeminjaman`, `kembalikanDataPeminjaman`, `hapusDataPeminjaman`, `saringKoleksiBuku`.
3. Tambahkan handler `tanganiBukuV1`, `daftarBukuV2`, `detailBukuV2`, `tambahBukuV2`, `ubahBukuV2`, `hapusBukuV2`, serta 5 handler `PeminjamanV2`.
4. Perbarui `router` agar semua endpoint REST wajib diawali `/v1` atau `/v2`, serta menyisipkan `res.setHeader('Sunset', new Date(TANGGAL_V1_BERAKHIR).toUTCString())` untuk `/v1`.

### 3.3 Commit & Merge ke `main` (Akbar)
```bash
git add server.js
git commit -m "Tambah REST /v2/books, /v2/loans berelasi, dan header Sunset pada /v1/books"
git push -u origin feat/rest-versioning
git checkout main
git pull origin main
git merge feat/rest-versioning
git push origin main
```

---

## TAHAP 4 — GraphQL & Client Console (Bagus)

**Tugas Bagus:** Memasang `graphql@16`, membangun endpoint `POST /graphql` (query, related data, privasi `loans`, mutation terproteksi), dan membuat aplikasi client terminal `client-konsol.js`.

### 4.1 Tarik Perubahan Terbaru, Buat Branch, & Install `graphql@16`
```bash
git clone https://github.com/USERNAME_AKBAR/api-perpusda-sulteng-kelompok4.git
cd api-perpusda-sulteng-kelompok4
git checkout main
git pull origin main
git switch -c feat/graphql-client-konsol
npm install graphql@16
```

### 4.2 Perubahan di `server.js` & File Baru `client-konsol.js` (Bagus)
1. Impor `{ buildSchema, graphql } = require('graphql')` di `server.js`.
2. Tambahkan `schema`, `saringPeminjamanUntukPengguna`, `lengkapiPeminjaman`, `lengkapiBuku`, `resolver` (`books`, `book`, `loans`, `createLoan`, `addBook`), dan `tanganiGraphQL`, lalu daftarkan `/graphql` pada `router`.
3. Perbarui `package.json` (`scripts.start`, `scripts.dev`, `scripts.client`).
4. Buat file **`client-konsol.js`** yang mendukung `x-api-key`, `POST /login`, Bearer token, pencarian katalog, peminjaman, dan validasi awal Menu 5 (tolak `401`/`403` tanpa meminta input buku).

### 4.3 Commit & Merge ke `main` (Bagus)
```bash
git add package.json package-lock.json server.js client-konsol.js
git commit -m "Tambah endpoint POST /graphql terproteksi dan aplikasi client-konsol.js"
git push -u origin feat/graphql-client-konsol
git checkout main
git pull origin main
git merge feat/graphql-client-konsol
git push origin main
```

---

## TAHAP 5 — Dokumentasi OpenAPI, Pengujian Postman, & Tag Rilis `v2.0.0` (Cuti)

**Tugas Cuti:** Menyusun kontrak `openapi.yaml` (OpenAPI 3.0.3), koleksi pengujian otomatis `postman_collection.json` (positif & negatif), `README.md`, serta memberi tag rilis akhir `v2.0.0`.

### 5.1 Tarik Perubahan Terbaru & Buat Branch
```bash
git clone https://github.com/USERNAME_AKBAR/api-perpusda-sulteng-kelompok4.git
cd api-perpusda-sulteng-kelompok4
git checkout main
git pull origin main
git switch -c docs/openapi-testing
```

### 5.2 File yang Ditambahkan Cuti
1. **`openapi.yaml`** — Dokumentasi OpenAPI 3.0.3 (`/login`, `/v2/books`, `/v2/books/{id}`, `/v2/loans`, `/v2/loans/{id}`, `/v1/books` & `/v1/books/{id}` bertanda `deprecated: true`, serta `ApiKeyAuth` + `BearerAuth`).
2. **`postman_collection.json`** — Koleksi Postman lengkap (44 request: `TC1`–`TC10` *idempotent*, 25 skenario negatif/error `400`/`401`/`403`/`404`/`405`, serta 8 skenario GraphQL).
3. **`README.md`** — Panduan setup `.env`, `data/kunci-api.json`, `buat-pengguna.js`, cara menjalankan server, dan matriks keamanan.

### 5.3 Uji Akhir, Commit, Merge ke `main`, & Tag Rilis `v2.0.0` (Cuti)
1. Uji `openapi.yaml` di `https://editor.swagger.io` (pastikan bebas error, lalu screenshot untuk laporan).
2. Jalankan server (`node --watch --env-file=.env server.js`) lalu jalankan **Collection Runner** di Postman menggunakan `postman_collection.json` (pastikan semua lolos).
3. Pastikan `data/buku.json` dan `data/peminjaman.json` bersih seperti awal, lalu commit, merge, dan beri tag:

```bash
git restore data/buku.json data/peminjaman.json
git add openapi.yaml postman_collection.json README.md
git commit -m "Tambah dokumentasi OpenAPI 3.0.3, koleksi Postman lengkap, dan README"
git push -u origin docs/openapi-testing
git checkout main
git pull origin main
git merge docs/openapi-testing
git tag v2.0.0
git push origin main
git push origin v2.0.0
```

---

## Verifikasi Akhir Sebelum Demo & Pengumpulan Laporan

Jalankan perintah berikut untuk mengambil screenshot riwayat Git (wajib masuk Laporan Bab 7 & Bab 9):

```bash
git log --oneline --graph --all
git tag
```

Pastikan pada output `git log`:
- Kelima nama anggota (**Akbar**, **Maira**, **Andhin**, **Bagus**, **Cuti**) tercatat sebagai pembuat commit.
- Seluruh branch sudah tergabung ke `main` dan tag `v1.0.0` serta `v2.0.0` tampil.
- File `.env`, `data/pengguna.json`, `data/kunci-api.json`, dan `node_modules/` **tidak ada** di GitHub.
