# Panduan Alur Pengerjaan Estafet & Repository GitHub — Kelompok 4

Dokumen ini menjadi panduan praktis langkah demi langkah bagi seluruh anggota **Kelompok 4** untuk mengerjakan proyek **API Perpustakaan Provinsi Sulawesi Tengah (Perpusda Sulteng)** secara berurutan dari rilis awal **`v1.0.0`** hingga rilis akhir **`v2.0.0`** agar riwayat *branch*, *commit*, *merge*, dan *tag* di GitHub tercatat rapi atas nama masing-masing anggota.

---

## 1. Struktur Isi Repository GitHub (Target Akhir)

Pastikan struktur file yang **terunggah ke GitHub** hanya berisi file proyek dan data awal (bebas dari file rahasia dan `node_modules`).

```text
projek-api-kelompok-4/
├── data/
│   ├── buku.json                 # [ADA DI GITHUB] Katalog awal Perpusda Sulteng
│   └── peminjaman.json           # [ADA DI GITHUB] Data relasi peminjaman awal
├── .gitignore                    # [ADA DI GITHUB] Memblokir file rahasia & node_modules
├── buat-pengguna.js              # [ADA DI GITHUB] CLI pembuat user (hash scryptSync)
├── client-konsol.js              # [ADA DI GITHUB] Client terminal (API Key + Login + Token)
├── openapi.yaml                  # [ADA DI GITHUB] Dokumentasi OpenAPI 3.0.3 (Swagger Editor)
├── package.json                  # [ADA DI GITHUB] Dependencies hanya memuat "graphql"
├── package-lock.json             # [ADA DI GITHUB] Kunci versi dependency graphql
├── postman_collection.json       # [ADA DI GITHUB] Koleksi & test script Collection Runner
├── README.md                     # [ADA DI GITHUB] Panduan instalasi & cara menjalankan
└── server.js                     # [ADA DI GITHUB] Server utama REST v1/v2 + GraphQL + Security
```

**File yang WAJIB diabaikan (TIDAK BOLEH muncul di GitHub):**
* `node_modules/`
* `.env`
* `data/pengguna.json`
* `data/kunci-api.json`

**Daftar Branch & Tag di GitHub:**
* Branch utama: `main`
* Branch fitur (5 anggota):
  1. `feat/keamanan-autentikasi` *(Maira)*
  2. `feat/integrasi-public-api` *(Akbar)*
  3. `feat/rest-versioning` *(Bagus)*
  4. `feat/graphql-client-konsol` *(Andhin)*
  5. `docs/openapi-testing` *(Cuti)*
* Daftar Git Tag:
  * `v1.0.0` *(Fondasi awal API `/v1/books`)*
  * `v2.0.0` *(Rilis final lengkap standar industri Sub-CPMK 5)*

---

## 2. Persiapan Wajib Sebelum Mulai (Untuk Semua Anggota)

### A. Undang Collaborator di GitHub (Dilakukan Akbar)
1. Buka repository GitHub kelompok $\rightarrow$ tab **Settings** $\rightarrow$ **Collaborators**.
2. Klik **Add people**, lalu masukkan username/email GitHub milik **Maira, Bagus, Andhin, dan Cuti**.
3. Pastikan keempat anggota membuka email/notifikasi GitHub dan klik **Accept Invitation**.

### B. Atur Identitas Git di Laptop Masing-Masing
Wajib menggunakan **nama lengkap** dan **email yang sama dengan akun GitHub** agar grafik kontribusi terbaca:

```bash
# Maira (F5512510006)
git config --global user.name "Humaira Islami Risya Adam"
git config --global user.email "email-github-maira@contoh.com"

# Akbar (F5512520037)
git config --global user.name "Moh Akbar Nusantara"
git config --global user.email "email-github-akbar@contoh.com"

# Bagus (F5512510009)
git config --global user.name "Bagus Aldy Putra"
git config --global user.email "email-github-bagus@contoh.com"

# Andhin (F5512510010)
git config --global user.name "Andhin Anggraini Bantulu"
git config --global user.email "email-github-andhin@contoh.com"

# Cuti (F5512510022)
git config --global user.name "Cut Safira"
git config --global user.email "email-github-cuti@contoh.com"
```

### C. File Rahasia Lokal (Dibuat Manual di Laptop Masing-Masing Saat Uji Coba)
Setiap kali anggota baru melakukan `git clone`, buat ketiga file berikut secara lokal (tidak akan terunggah karena sudah masuk `.gitignore`):

1. **`.env`**
```env
PORT=3000
RAHASIA_TOKEN=kunci-rahasia-perpusda-sulawesi-tengah-2026-aman
```

2. **`data/kunci-api.json`**
```json
[
  { "aplikasi": "Katalog Web Perpusda Sulteng", "kunci": "perpusda-sulteng-web-2026" },
  { "aplikasi": "Client Konsol Pemustaka", "kunci": "perpusda-konsol-7712" }
]
```

3. **`data/pengguna.json`** *(dibuat otomatis setelah Estafet 1 selesai)*:
```bash
node buat-pengguna.js pustakawan1 sulteng2026 admin "Pustakawan Utama Perpusda"
node buat-pengguna.js F5512520037 kaili2026 member "Moh Akbar Nusantara"
```

---

## 3. FASE 1 — Fondasi Versi 1 (`v1.0.0`) oleh AKBAR

**Penanggung Jawab:** Moh Akbar Nusantara (`F5512520037`)  
**Branch:** `main`  
**Target:** Menyediakan struktur proyek, data awal JSON, dan server dasar versi `/v1/books` (format datar lama seperti proyek Sub-CPMK 4), lalu menandainya dengan tag **`v1.0.0`**.

### Langkah 1: Siapkan File Dasar
Buat folder proyek baru (atau bersihkan folder repo), jalankan `npm init -y && npm install graphql@16`, lalu buat file-file berikut:

**1. `.gitignore`**
```text
node_modules/
.env
data/pengguna.json
data/kunci-api.json
```

**2. `data/buku.json`**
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

**3. `data/peminjaman.json`**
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

**4. `server.js` (Versi Awal `v1.0.0`)**
```javascript
console.log('Server API Perpustakaan Provinsi Sulawesi Tengah - v1.0.0');

const http = require('http');
const fs = require('fs/promises');
const path = require('path');

const PORT = process.env.PORT || 3000;
const FILE_BUKU = path.join(__dirname, 'data', 'buku.json');
const FILE_PEMINJAMAN = path.join(__dirname, 'data', 'peminjaman.json');

// ---------- helper respons ----------
function kirimJSON(res, statusCode, data) {
  const isiBody = JSON.stringify(data);
  res.writeHead(statusCode, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(isiBody)
  });
  res.end(isiBody);
}

function kirimError(res, statusCode, pesan) {
  kirimJSON(res, statusCode, { error: pesan });
}

// ---------- helper data ----------
async function bacaDataBuku() {
  const isi = await fs.readFile(FILE_BUKU, 'utf8');
  return JSON.parse(isi);
}

async function simpanDataBuku(daftarBuku) {
  await fs.writeFile(FILE_BUKU, JSON.stringify(daftarBuku, null, 2));
}

async function bacaDataPeminjaman() {
  const isi = await fs.readFile(FILE_PEMINJAMAN, 'utf8');
  return JSON.parse(isi);
}

async function simpanDataPeminjaman(daftarPinjam) {
  await fs.writeFile(FILE_PEMINJAMAN, JSON.stringify(daftarPinjam, null, 2));
}

// ---------- helper request ----------
function buatError(statusCode, pesan) {
  const err = new Error(pesan);
  err.statusCode = statusCode;
  return err;
}

function bacaBody(req) {
  return new Promise((resolve, reject) => {
    let potongan = '';
    req.on('data', (chunk) => { potongan += chunk; });
    req.on('end', () => {
      if (potongan === '') return resolve(null);
      try {
        resolve(JSON.parse(potongan));
      } catch {
        reject(buatError(400, 'Body request bukan JSON yang valid'));
      }
    });
    req.on('error', reject);
  });
}

// ---------- format keluaran v1 (flat) ----------
function formatBukuV1(buku) {
  return {
    id: buku.id,
    isbn: buku.isbn,
    title: buku.title,
    author: buku.author,
    category: buku.category,
    stock: buku.availableStock
  };
}

// ---------- router v1 ----------
async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  if (segmen[0] !== 'v1' || segmen[1] !== 'books' || segmen.length > 3) {
    return kirimError(res, 404, 'Endpoint tidak ditemukan (tersedia: /v1/books)');
  }

  const daftarBuku = await bacaDataBuku();

  if (segmen.length === 2) {
    if (req.method === 'GET') {
      return kirimJSON(res, 200, daftarBuku.map(formatBukuV1));
    }
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }

  const id = Number(segmen[2]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
  }

  if (req.method === 'GET') {
    const buku = daftarBuku.find((b) => b.id === id);
    if (!buku) return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
    return kirimJSON(res, 200, formatBukuV1(buku));
  }

  res.setHeader('Allow', 'GET');
  return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
}

// ---------- server ----------
const server = http.createServer(async (req, res) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
  try {
    await router(req, res);
  } catch (err) {
    if (err.statusCode) return kirimError(res, err.statusCode, err.message);
    console.error(err);
    kirimError(res, 500, 'Terjadi kesalahan pada server');
  }
});

server.listen(PORT, () => {
  console.log(`Server Perpusda Sulteng v1 berjalan di http://localhost:${PORT}`);
});
```

### Langkah 2: Commit Pertama & Tag `v1.0.0`
Pastikan `git status` **tidak** menampilkan `.env`, `node_modules/`, `data/pengguna.json`, atau `data/kunci-api.json`:

```bash
git init
git branch -M main
git status
git add .gitignore package.json package-lock.json data/buku.json data/peminjaman.json server.js
git commit -m "feat: inisialisasi proyek dan rilis awal API katalog Perpusda Sulteng v1"
git tag v1.0.0
git remote add origin https://github.com/mohakbarnusantara/projek-api-kelompok-4.git
git push -u origin main
git push origin v1.0.0
```

---

## 4. FASE 2 — Estafet Pengembangan Menuju `v2.0.0`

> **Aturan Estafet:** Anggota berikutnya **baru mulai** setelah anggota sebelumnya selesai melakukan *merge* ke `main` dan `git push origin main`. Hal ini mencegah terjadinya *merge conflict*.

---

### Estafet 1 — MAIRA (`feat/keamanan-autentikasi`)
**Penanggung Jawab:** Humaira Islami Risya Adam (`F5512510006`)  
**Tugas:** Menambahkan script pendaftaran user `buat-pengguna.js` (*password hash* `scryptSync` + *salt*) dan sistem keamanan berlapis di `server.js` (API Key, Login JWT HMAC-SHA256, `wajibLogin`, `wajibPeran`).

#### 1. Tarik Kode Terbaru & Buat Branch
```bash
git clone https://github.com/mohakbarnusantara/projek-api-kelompok-4.git
cd projek-api-kelompok-4
npm install
git switch -c feat/keamanan-autentikasi
```

#### 2. Buat File `buat-pengguna.js`
Salin file `buat-pengguna.js` dari hasil final proyek (pastikan sudah menangani file `pengguna.json` kosong sebelum `JSON.parse`):

```javascript
const crypto = require('crypto');
const fs = require('fs');
const path = require('path');

const FILE_PENGGUNA = path.join(__dirname, 'data', 'pengguna.json');
const PERAN_SAH = ['admin', 'member'];

const [namaPengguna, kataSandi, peran, ...potonganNama] = process.argv.slice(2);
const namaLengkap = potonganNama.join(' ') || namaPengguna;

if (!namaPengguna || !kataSandi || !PERAN_SAH.includes(peran)) {
  console.log('Cara pakai: node buat-pengguna.js <username> <password> <admin|member> [Nama Lengkap]');
  process.exit(1);
}

let daftarPengguna = [];
if (fs.existsSync(FILE_PENGGUNA)) {
  const isiFile = fs.readFileSync(FILE_PENGGUNA, 'utf8').trim();
  if (isiFile) {
    daftarPengguna = JSON.parse(isiFile);
  }
}

if (daftarPengguna.some((p) => p.username === namaPengguna)) {
  console.log(`Username "${namaPengguna}" sudah terdaftar.`);
  process.exit(1);
}

const garam = crypto.randomBytes(16).toString('hex');
const hashSandi = crypto.scryptSync(kataSandi, garam, 32).toString('hex');
const idBaru = daftarPengguna.length === 0 ? 1 : Math.max(...daftarPengguna.map((p) => p.id)) + 1;

daftarPengguna.push({
  id: idBaru,
  username: namaPengguna,
  fullName: namaLengkap,
  role: peran,
  salt: garam,
  passwordHash: hashSandi
});

fs.writeFileSync(FILE_PENGGUNA, JSON.stringify(daftarPengguna, null, 2));
console.log(`Pengguna "${namaPengguna}" (${namaLengkap}) dengan role "${peran}" berhasil dibuat.`);
```

#### 3. Tambahkan Modul Keamanan ke `server.js`
Di `server.js`:
* Import `const crypto = require('crypto');` dan tambahkan konstanta `FILE_KUNCI_API`, `FILE_PENGGUNA`, `RAHASIA_TOKEN = process.env.RAHASIA_TOKEN`, `MASA_BERLAKU_TOKEN = 3600` (beserta pengecekan `if (!RAHASIA_TOKEN) process.exit(1)`).
* Tambahkan fungsi keamanan: `bacaDaftarPengguna`, `periksaKunciApi`, `bandingkanAman`, `kataSandiCocok`, `keBase64Url`, `buatTandaTangan`, `buatToken`, `bacaToken`, `ambilPenggunaDariHeader`, `wajibLogin`, `wajibPeran`, dan handler `tanganiLogin`.
* Di awal `router(req, res)`, pasang pemeriksaan API key dan route `/login`:
  ```javascript
  const klien = await periksaKunciApi(req);
  console.log(`aplikasi: ${klien.aplikasi}`);

  if (segmen[0] === 'login' && segmen.length === 1) {
    return tanganiLogin(req, res);
  }
  ```

#### 4. Commit, Push, dan Merge ke `main`
```bash
git status
git add buat-pengguna.js server.js
git commit -m "feat: tambah sistem keamanan API key, hash password scrypt, login JWT, dan otorisasi role"
git push -u origin feat/keamanan-autentikasi
git switch main
git merge feat/keamanan-autentikasi
git push origin main
```

---

### Estafet 2 — AKBAR (`feat/integrasi-public-api`)
**Penanggung Jawab:** Moh Akbar Nusantara (`F5512520037`)  
**Tugas:** Menambahkan integrasi 2 Public API (**Open Library API** untuk metadata & auto-fill judul/penulis dari ISBN + **Nager.Date Public Holiday API** untuk cek hari libur nasional & geser tanggal jatuh tempo otomatis) beserta *timeout* 4 detik dan *fallback* agar server tahan gangguan.

#### 1. Tarik Update Terbaru dari Maira & Buat Branch
```bash
git switch main
git pull origin main
git switch -c feat/integrasi-public-api
```

#### 2. Tambahkan Fungsi Integrasi 2 Public API ke `server.js`
Sisipkan blok fungsi berikut di atas bagian `router` pada `server.js`:
* `ambilMetadataOpenLibrary(isbn)` — memanggil `https://openlibrary.org/api/books?bibkeys=ISBN:${isbn}&format=json&jscmd=data` dengan `AbortSignal.timeout(4000)` dan mengembalikan `title`, `author`, `publisher`, `publishDate`, `numberOfPages` (atau objek *fallback* saat gagal).
* `cekHariLiburNager(tanggalISO)` — memanggil `https://date.nager.at/api/v3/PublicHolidays/${tahun}/ID` dengan `AbortSignal.timeout(4000)` dan *fallback* saat gagal.
* `hitungJatuhTempoKerja(tanggalPinjamISO, durasiHari = 7)` — menggeser tanggal jatuh tempo jika jatuh pada hari libur nasional Indonesia atau hari Minggu.

#### 3. Commit, Push, dan Merge ke `main`
```bash
git add server.js
git commit -m "feat: integrasi Open Library API dan Nager.Date Holiday API dengan timeout dan fallback"
git push -u origin feat/integrasi-public-api
git switch main
git merge feat/integrasi-public-api
git push origin main
```

---

### Estafet 3 — BAGUS (`feat/rest-versioning`)
**Penanggung Jawab:** Bagus Aldy Putra (`F5512510009`)  
**Tugas:** Membangun logika bisnis bersama (`periksaDataBuku`, `tambahDataBuku` dengan auto-fill ISBN, `tambahDataPeminjaman`), penerjemah `bentukKeluarBuku` (*breaking change* `/v2`), seluruh endpoint CRUD `/v2/books` (beserta filter `?title=`, `?isbn=`, `?category=`), CRUD relasi `/v2/loans` (otomatisasi stok & jatuh tempo), serta menyisipkan header `Sunset` pada `/v1/books`.

#### 1. Tarik Update Terbaru & Buat Branch
```bash
git clone https://github.com/mohakbarnusantara/projek-api-kelompok-4.git
cd projek-api-kelompok-4
npm install
git switch -c feat/rest-versioning
```
*(Jika sudah pernah clone sebelumnya, cukup `git switch main && git pull origin main && git switch -c feat/rest-versioning`.)*

#### 2. Perbarui `server.js`
Tambahkan bagian REST `/v2` dan versioning `/v1` dari kode final proyek:
* Konstanta `TANGGAL_V1_BERAKHIR = '2027-06-30T00:00:00Z'`.
* Fungsi logika bersama: `periksaDataBuku`, `tambahDataBuku`, `tambahDataPeminjaman`.
* Fungsi penerjemah versi: `bentukKeluarBuku` (format flat untuk `/v1` dan nested `inventory` + `externalMetadata` untuk `/v2`).
* Handler REST lengkap: `tanganiDaftarBuku` (filter `title`, `isbn`, `category` + status layanan Nager.Date + referensi Open Library), `tanganiDetailBuku`, `tanganiTambahBuku` (`admin`), `tanganiUbahBuku` (`admin`), `tanganiHapusBuku` (`admin`), dan `tanganiPeminjaman` (`/v2/loans` dengan pembatasan role & relasi stok).
* Perbarui `router(req, res)` agar melayani `/v1/books` (dengan header `Sunset`) dan `/v2/books` serta `/v2/loans` secara berdampingan.

#### 3. Kembalikan Data Uji (Jika Berubah), Commit, Push, dan Merge ke `main`
```bash
git restore data/buku.json data/peminjaman.json
git add server.js
git commit -m "feat: implementasi REST v2 books-loans berelasi, filter title/isbn, dan header Sunset v1"
git push -u origin feat/rest-versioning
git switch main
git merge feat/rest-versioning
git push origin main
```

---

### Estafet 4 — ANDHIN (`feat/graphql-client-konsol`)
**Penanggung Jawab:** Andhin Anggraini Bantulu (`F5512510010`)  
**Tugas:** Menambahkan endpoint `POST /graphql` (*schema*, *query* dengan argumen pencarian, relasi dua arah `Book.loans` & `Loan.book`, serta *mutation* terproteksi `createLoan` & `addBook`) pada `server.js`, serta memasukkan file `client-konsol.js` yang sudah mendukung API Key, login, token, penolakan langsung menu tambah buku non-admin, dan auto-fill penulis dari ISBN.

#### 1. Tarik Update Terbaru & Buat Branch
```bash
git clone https://github.com/mohakbarnusantara/projek-api-kelompok-4.git
cd projek-api-kelompok-4
npm install
git switch -c feat/graphql-client-konsol
```

#### 2. Perbarui `server.js` & Tambahkan `client-konsol.js`
* **Pada `server.js`:**
  * Import `const { buildSchema, graphql } = require('graphql');`.
  * Tambahkan `skemaGraphQL`, fungsi pelengkap relasi (`lengkapiBukuGraphQL`, `lengkapiPeminjamanGraphQL`), `resolverGraphQL`, dan `tanganiGraphQL` (meneruskan `contextValue: { pengguna }`).
  * Daftarkan route `/graphql` di dalam `router(req, res)`.
  * *(Tips praktis: pada titik ini, isi `server.js` sudah sama persis dengan `server.js` final yang telah selesai diuji pada proyek Antigravity!)*
* **Tambahkan file `client-konsol.js`** dari hasil final proyek kalian.

#### 3. Commit, Push, dan Merge ke `main`
```bash
git restore data/buku.json data/peminjaman.json
git add server.js client-konsol.js
git commit -m "feat: tambah endpoint GraphQL dengan relasi data dan perbarui client-konsol"
git push -u origin feat/graphql-client-konsol
git switch main
git merge feat/graphql-client-konsol
git push origin main
```

---

### Estafet 5 — CUTI (`docs/openapi-testing`)
**Penanggung Jawab:** Cut Safira (`F5512510022`)  
**Tugas:** Menambahkan dokumentasi OpenAPI 3.0.3 (`openapi.yaml` yang lolos Swagger Editor tanpa error), koleksi pengujian otomatis Postman (`postman_collection.json`), dan panduan proyek (`README.md`).

#### 1. Tarik Update Terbaru & Buat Branch
```bash
git clone https://github.com/mohakbarnusantara/projek-api-kelompok-4.git
cd projek-api-kelompok-4
npm install
git switch -c docs/openapi-testing
```

#### 2. Tambahkan 3 File Dokumentasi & Pengujian Final
Salin ketiga file final dari folder proyek yang sudah lulus uji:
1. **`openapi.yaml`** — Pastikan sudah diverifikasi ulang di `https://editor.swagger.io/` tanpa satu pun error dan endpoint `/v1/...` bertanda `deprecated: true`.
2. **`postman_collection.json`** — Pastikan seluruh test case (positif & negatif) lulus 100% ketika dijalankan berulang kali lewat Postman Collection Runner.
3. **`README.md`** — Pastikan memuat panduan instalasi (`npm install`), contoh file `.env`, `data/kunci-api.json`, cara menjalankan `node buat-pengguna.js`, cara menjalankan `node --watch --env-file=.env server.js`, daftar versi API (`/v1` & `/v2`), serta tanggal berakhirnya `/v1`.

#### 3. Commit, Push, dan Merge ke `main`
```bash
git add openapi.yaml postman_collection.json README.md
git commit -m "docs: tambah dokumentasi OpenAPI 3.0, Postman test collection, dan README"
git push -u origin docs/openapi-testing
git switch main
git merge docs/openapi-testing
git push origin main
```

---

## 5. FASE 3 — Finalisasi & Pemberian Tag Rilis `v2.0.0`

Setelah seluruh 5 *branch* tergabung ke `main`, lakukan pengecekan akhir dan pasang tag rilis **`v2.0.0`** (dilakukan oleh Akbar atau Cuti):

```bash
git switch main
git pull origin main
git status
```

Pastikan output berakhir dengan `nothing to commit, working tree clean`. Lalu buat dan kirim tag rilis akhir:

```bash
git tag v2.0.0
git push origin v2.0.0
```

### Mengambil Bukti Screenshot untuk Laporan Bab 7
Jalankan perintah berikut di terminal untuk di-*screenshot* dan dilampirkan pada **Bab 7 Laporan Pengembangan Proyek**:

```bash
git log --oneline --graph --all
git tag -l
```

Periksa halaman repository di GitHub untuk memastikan:
1. Tidak ada file `.env`, `node_modules/`, `data/pengguna.json`, dan `data/kunci-api.json`.
2. Tab **Commits** menampilkan riwayat commit dari **kelima nama anggota** (Akbar, Maira, Bagus, Andhin, Cuti).
3. Tab **Tags** menampilkan **`v1.0.0`** dan **`v2.0.0`**.

---

## 6. Checklist Penguasaan Materi Wawancara per Anggota

| Anggota | Bagian Kode yang Wajib Dikuasai Saat Wawancara |
| :--- | :--- |
| **Moh Akbar Nusantara (`F5512520037`)** | Alur `fetch` + `AbortSignal.timeout(4000)`, perbedaan *network error* vs *HTTP error*, cara kerja *fallback* Open Library & Nager.Date, serta manajemen tag `v1.0.0` & `v2.0.0`. |
| **Humaira Islami Risya Adam (`F5512510006`)** | Cara kerja `crypto.scryptSync` + *salt* di `buat-pengguna.js`, `crypto.timingSafeEqual`, struktur JWT `HS256` (`header.payload.signature`), serta perbedaan `401` dan `403`. |
| **Bagus Aldy Putra (`F5512510009`)** | Routing manual `http.createServer` tanpa framework, filter query `?title=` & `?isbn=`, relasi pengurangan/penambahan stok pada `/v2/loans`, *breaking change* `/v1` vs `/v2`, dan header `Sunset`. |
| **Andhin Anggraini Bantulu (`F5512510010`)** | Cara GraphQL mengatasi *over-fetching* dan *under-fetching*, *resolver* relasi dua arah `Book.loans` & `Loan.book`, pengiriman `contextValue` ke *mutation*, dan alur autentikasi `client-konsol.js`. |
| **Cut Safira (`F5512510022`)** | Struktur dokumen `openapi.yaml` (`paths`, `components.schemas`, `securitySchemes`, `deprecated`), cara kerja Pre-request & Post-response `pm.test` di Postman, serta bukti kesesuaian dokumentasi dengan hasil Collection Runner. |
