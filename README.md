# Modul Alur Pengerjaan Proyek Kelompok 4 (Panduan Tempel & Ganti Baris demi Baris)

Repository GitHub Kelompok 4: `https://github.com/mohakbarnusantara/project-base-2-api-kelompok-4.git`

Panduan ini dirancang seperti **Modul Praktikum** agar setiap anggota (**Akbar**, **Maira**, **Andhin**, **Bagus**, **Cuti**) tahu persis:
1. **Di atas / di bawah baris komentar apa** sebuah kode harus ditempel, atau **bagian mana sampai mana** yang harus dihapus dan diganti.
2. **Kode utuh `server.js` pada akhir setiap tahap**, sehingga jika anggota ragu saat menyisipkan potongan kode, ia cukup menyalin bagian **"Kode Utuh `server.js` Hasil Akhir Tahap Ini"** dan `git diff` tetap hanya mencatat bagian miliknya.

---

## Ringkasan Urutan Pengerjaan Tim

| Tahap | Anggota | Branch | Ringkasan Tugas |
| :---: | :--- | :--- | :--- |
| **Tahap 0** | **Akbar** | `main` (`tag: v1.0.0`) | Buat repo awal `v1` (`/books` flat JSON), `.gitignore`, `package.json`, `data/buku.json`, `data/peminjaman.json`, push ke GitHub, & undang kolaborator. |
| **Tahap 1** | **1. Maira** | `feat/integrasi-public-api` | Sisipkan helper waktu/ISBN & integrasi **Open Library** + **Nager.Date** (`AbortSignal.timeout(4000)` + *fallback*) di `server.js`. |
| **Tahap 2** | **2. Akbar** | `feat/keamanan-autentikasi` | Buat `buat-pengguna.js`, file lokal `.env` & `data/kunci-api.json`, serta tambahkan `x-api-key`, `scryptSync`, JWT `HS256`, `wajibLogin`, `wajibPeran`, dan `POST /login` di `server.js`. |
| **Tahap 3** | **3. Bagus** | `feat/rest-versioning` | Tambahkan `bentukBukuV2`, logika bisnis buku & peminjaman, CRUD `/v2/books` & `/v2/loans`, serta ubah `/books` lama menjadi `/v1/books` + header `Sunset`. |
| **Tahap 4** | **4. Andhin** | `feat/graphql-client-konsol` | Pasang `graphql@16`, sisipkan schema & resolver `POST /graphql` di `server.js`, dan buat aplikasi `client-konsol.js`. |
| **Tahap 5** | **5. Cuti** | `docs/openapi-testing` (`tag: v2.0.0`) | Buat `openapi.yaml`, `postman_collection.json`, `README.md`, merge ke `main`, dan beri tag rilis `v2.0.0`. |

---

## Pengaturan Identitas Git (Wajib Dijalankan Sekali di Laptop Masing-Masing)

```bash
git config --global user.name "Nama Lengkap Anda"
git config --global user.email "email-github-anda@contoh.com"
```

---

# TAHAP 0 — Inisialisasi Proyek `v1` & Repository GitHub (Akbar)

Pada tahap ini **Akbar** membuat 5 file awal di folder proyek kosong lalu mengunggahnya ke GitHub sebagai versi `v1.0.0`.

### Langkah 1 — Buat File `.gitignore` (sejajar dengan `server.js`)
```text
node_modules/
.env
data/pengguna.json
data/kunci-api.json
```

### Langkah 2 — Buat File `package.json` (sejajar dengan `server.js`)
```json
{
  "name": "projek-api-kelompok-4",
  "version": "1.0.0",
  "description": "API Layanan Katalog & Peminjaman Buku — Dinas Perpustakaan dan Kearsipan Provinsi Sulawesi Tengah (Perpusda Sulteng)",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  },
  "author": "Kelompok 4 - Rekayasa API Universitas Tadulako",
  "license": "ISC"
}
```

### Langkah 3 — Buat Folder `data` lalu Buat File `data/buku.json`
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
    "availableStock": 2
  },
  {
    "id": 3,
    "isbn": "9786024246945",
    "title": "Laut Biru Kepulauan Togean dan Ekosistem Teluk Tomini",
    "author": "Rizka Ardiansyah",
    "category": "Sains & Lingkungan",
    "shelf": "Lt. 1 - Rak Umum Sains",
    "totalStock": 4,
    "availableStock": 3
  },
  {
    "id": 4,
    "isbn": "9780201616224",
    "title": "The Pragmatic Programmer",
    "author": "Andrew Hunt, Dave Thomas",
    "category": "Rekayasa Perangkat Lunak",
    "shelf": "Lt. 1 - Rak Komputer & Pemrograman",
    "totalStock": 3,
    "availableStock": 3
  }
]
```

### Langkah 4 — Buat File `data/peminjaman.json` di dalam Folder `data`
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
    "status": "returned",
    "returnDate": "2026-11-30"
  },
  {
    "id": 2,
    "bookId": 1,
    "userId": 2,
    "borrowerName": "Moh Akbar Nusantara",
    "borrowDate": "2026-11-30",
    "dueDate": "2026-12-07",
    "holidayAdjusted": false,
    "holidayNote": "Jatuh tempo jatuh pada hari layanan Perpusda Sulteng",
    "status": "borrowed"
  },
  {
    "id": 3,
    "bookId": 3,
    "userId": 2,
    "borrowerName": "Moh Akbar Nusantara",
    "borrowDate": "2026-11-30",
    "dueDate": "2026-12-07",
    "holidayAdjusted": false,
    "holidayNote": "Jatuh tempo jatuh pada hari layanan Perpusda Sulteng",
    "status": "borrowed"
  },
  {
    "id": 4,
    "bookId": 2,
    "userId": 1,
    "borrowerName": "Pustakawan Utama Perpusda",
    "borrowDate": "2026-11-30",
    "dueDate": "2026-12-07",
    "holidayAdjusted": false,
    "holidayNote": "Jatuh tempo jatuh pada hari layanan Perpusda Sulteng",
    "status": "borrowed"
  }
]
```

### Langkah 5 — Buat File `server.js` (Kondisi Awal `v1`)
```javascript
const http = require('http');
const fs = require('fs/promises');
const path = require('path');

// ---------- konfigurasi & konstanta ----------
const PORT = Number(process.env.PORT) || 3000;
const FILE_BUKU = path.join(__dirname, 'data', 'buku.json');

console.log('==============================================================');
console.log('API Layanan Katalog & Peminjaman Buku — Perpusda Sulteng');
console.log('Kelompok 4 — Mata Kuliah Rekayasa API (F09252013)');
console.log('==============================================================');

// ---------- helper respons ----------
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


// ---------- helper data ----------
async function bacaDataBuku() {
  const isi = (await fs.readFile(FILE_BUKU, 'utf8')).trim();
  return isi ? JSON.parse(isi) : [];
}

// ---------- penerjemah bentuk versi (/v1 vs /v2) ----------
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

// ---------- router ----------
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
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /books`);
    }
    return kirimJSON(res, 200, daftarBuku.map(bentukBukuV1));
  }

  const id = Number(segmen[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
  }

  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /books/:id`);
  }

  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }

  return kirimJSON(res, 200, bentukBukuV1(buku));
}

// ---------- server ----------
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
  console.log(`Server berjalan di http://localhost:${PORT}`);
});
```

### Langkah 6 — Perintah Git Akbar (Tahap 0)
```bash
git init
git add .gitignore package.json data/buku.json data/peminjaman.json server.js
git status
git commit -m "Kondisi awal v1: API katalog buku Perpusda Sulteng"
git branch -M main
git tag v1.0.0
git remote add origin https://github.com/mohakbarnusantara/project-base-2-api-kelompok-4.git
git push -u origin main
git push origin v1.0.0
```
> Setelah push selesai, buka `https://github.com/mohakbarnusantara/project-base-2-api-kelompok-4/settings/access` lalu undang akun GitHub **Maira**, **Andhin**, **Bagus**, dan **Cuti**.

---

# TAHAP 1 — Integrasi 2 Public API Lanjutan (1. Maira)

**Branch:** `feat/integrasi-public-api`
Pada tahap ini **Maira** hanya perlu menyisipkan **1 blok kode** ke dalam `server.js`. Tidak ada kode lama yang dihapus.

### Langkah 1 — Clone Repository & Buat Branch `feat/integrasi-public-api`
```bash
git clone https://github.com/mohakbarnusantara/project-base-2-api-kelompok-4.git
cd project-base-2-api-kelompok-4
git checkout main
git pull origin main
git switch -c feat/integrasi-public-api
```

### Langkah 2 — Sisipkan Kode Integrasi 2 Public API di `server.js`

1. Buka file `server.js`.
2. **Cari baris komentar berikut** (berada tepat di bawah fungsi `bacaDataBuku`):
   ```javascript
   // ---------- penerjemah bentuk versi (/v1 vs /v2) ----------
   function bentukBukuV1(buku) {
   ```
3. **Tempelkan kode berikut TEPAT DI ATAS baris `// ---------- penerjemah bentuk versi (/v1 vs /v2) ----------`** (yakni di antara kurung kurawal penutup `bacaDataBuku` dan `// ---------- penerjemah bentuk versi (/v1 vs /v2) ----------`):

```javascript
// ---------- helper request & waktu ----------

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
    console.warn(`  [fallback Open Library] Network/timeout error: ${err.message}`);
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
      note: `Fallback aktif: Open Library tidak dapat dihubungi (${err.message}). Menampilkan data katalog lokal Perpusda Sulteng`
    };
  }

  if (!res.ok) {
    console.warn(`  [fallback Open Library] HTTP error status ${res.status}`);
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
      note: `Fallback aktif: Open Library menjawab dengan status ${res.status}. Menampilkan data katalog lokal Perpusda Sulteng`
    };
  }

  let data;
  try {
    data = await res.json();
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
      note: 'Fallback aktif: respons Open Library bukan JSON yang valid'
    };
  }

  const kunci = `ISBN:${isbnBersih}`;
  const info = data && data[kunci] ? data[kunci] : null;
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
      note: 'ISBN belum terdaftar pada katalog publik Open Library (menggunakan metadata lokal Perpusda Sulteng)'
    };
  }

  const daftarPenulis = Array.isArray(info.authors)
    ? info.authors.map((a) => a.name).filter(Boolean)
    : [];
  const penerbit = Array.isArray(info.publishers) && info.publishers.length > 0
    ? info.publishers.map((p) => p.name).filter(Boolean).join(', ')
    : null;

  return {
    source: 'Open Library',
    found: true,
    isbn: isbnBersih,
    title: info.title || null,
    authors: daftarPenulis,
    publisher: penerbit,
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
    console.warn(`  [fallback Nager.Date] Network/timeout error: ${err.message}`);
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: `Nager.Date tidak dapat dihubungi (${err.message})`
    };
  }

  if (!res.ok) {
    console.warn(`  [fallback Nager.Date] HTTP error status ${res.status}`);
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: `Nager.Date menjawab dengan status ${res.status}`
    };
  }

  try {
    const daftarLibur = await res.json();
    return {
      berhasil: true,
      daftarLibur: Array.isArray(daftarLibur) ? daftarLibur : [],
      catatanError: null
    };
  } catch (err) {
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: 'Respons Nager.Date bukan JSON yang valid'
    };
  }
}

async function statusLayananHariIni() {
  const tanggal = tanggalHariIniWita();
  const [tahun, bulan, hari] = tanggal.split('-').map(Number);
  const objekTanggal = new Date(Date.UTC(tahun, bulan - 1, hari));
  const hariMinggu = objekTanggal.getUTCDay() === 0;

  const hasilNager = await cekHariLiburNager(tahun);
  const liburHariIni = hasilNager.daftarLibur.find((h) => h.date === tanggal) || null;
  const hariLiburNasional = Boolean(liburHariIni);
  const buka = !hariMinggu && !hariLiburNasional;

  let catatan;
  if (!hasilNager.berhasil) {
    catatan = hariMinggu
      ? `Tutup layanan rutin hari Minggu (Fallback lokal aktif: ${hasilNager.catatanError})`
      : `Buka layanan berdasarkan jadwal lokal Senin-Sabtu (Fallback aktif: ${hasilNager.catatanError})`;
  } else if (hariLiburNasional) {
    catatan = `Tutup layanan karena Libur Nasional: ${liburHariIni.localName} (${liburHariIni.name})`;
  } else if (hariMinggu) {
    catatan = 'Tutup layanan rutin hari Minggu';
  } else {
    catatan = 'Buka layanan normal Perpusda Sulteng (08.00 - 16.00 WITA)';
  }

  return {
    date: tanggal,
    timezone: 'Asia/Makassar (WITA)',
    isOpen: buka,
    isSunday: hariMinggu,
    isNationalHoliday: hariLiburNasional,
    holidayName: liburHariIni ? liburHariIni.localName : null,
    source: hasilNager.berhasil ? 'Nager.Date Public Holiday API' : 'Fallback Kalender Lokal',
    note: catatan
  };
}

async function hitungJatuhTempoKerja(tanggalPinjam) {
  const [tahunAwal, bulanAwal, hariAwal] = tanggalPinjam.split('-').map(Number);
  const kandidat = new Date(Date.UTC(tahunAwal, bulanAwal - 1, hariAwal));
  kandidat.setUTCDate(kandidat.getUTCDate() + 7);

  const petaLiburTahun = new Map();
  let adaFallbackNager = false;
  let alasanFallback = '';

  async function ambilLiburTahun(thn) {
    if (!petaLiburTahun.has(thn)) {
      const hasil = await cekHariLiburNager(thn);
      if (!hasil.berhasil) {
        adaFallbackNager = true;
        alasanFallback = hasil.catatanError;
      }
      petaLiburTahun.set(thn, hasil.daftarLibur);
    }
    return petaLiburTahun.get(thn);
  }

  const alasanGeser = [];
  let batasIterasi = 30;

  while (batasIterasi > 0) {
    batasIterasi--;
    const tglStr = formatTanggalUtc(kandidat);
    const daftarLibur = await ambilLiburTahun(kandidat.getUTCFullYear());
    const libur = daftarLibur.find((h) => h.date === tglStr);
    const adalahMinggu = kandidat.getUTCDay() === 0;

    if (libur) {
      alasanGeser.push(`${tglStr} (${libur.localName})`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }

    if (adalahMinggu) {
      alasanGeser.push(`${tglStr} (Hari Minggu)`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }

    break;
  }

  const dueDate = formatTanggalUtc(kandidat);
  const holidayAdjusted = alasanGeser.length > 0;

  let holidayNote;
  if (holidayAdjusted && adaFallbackNager) {
    holidayNote = `Jatuh tempo digeser melewati ${alasanGeser.join(', ')} (Fallback lokal aktif: ${alasanFallback})`;
  } else if (holidayAdjusted) {
    holidayNote = `Jatuh tempo digeser otomatis karena melewati: ${alasanGeser.join(', ')}`;
  } else if (adaFallbackNager) {
    holidayNote = `Jatuh tempo dihitung dengan kalender lokal tanpa hari Minggu (Fallback aktif: ${alasanFallback})`;
  } else {
    holidayNote = 'Jatuh tempo jatuh pada hari layanan Perpusda Sulteng';
  }

  return {
    dueDate,
    holidayAdjusted,
    holidayNote
  };
}

```

### (Alternatif Anti-Bingung Maira) Kode Utuh `server.js` Hasil Akhir Tahap 1
Jika Maira ingin memastikan posisi barisnya 100% tepat, Maira dapat langsung mengganti seluruh isi `server.js` dengan kode utuh Tahap 1 berikut:

```javascript
const http = require('http');
const fs = require('fs/promises');
const path = require('path');

// ---------- konfigurasi & konstanta ----------
const PORT = Number(process.env.PORT) || 3000;
const FILE_BUKU = path.join(__dirname, 'data', 'buku.json');

console.log('==============================================================');
console.log('API Layanan Katalog & Peminjaman Buku — Perpusda Sulteng');
console.log('Kelompok 4 — Mata Kuliah Rekayasa API (F09252013)');
console.log('==============================================================');

// ---------- helper respons ----------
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


// ---------- helper data ----------
async function bacaDataBuku() {
  const isi = (await fs.readFile(FILE_BUKU, 'utf8')).trim();
  return isi ? JSON.parse(isi) : [];
}

// ---------- helper request & waktu ----------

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
    console.warn(`  [fallback Open Library] Network/timeout error: ${err.message}`);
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
      note: `Fallback aktif: Open Library tidak dapat dihubungi (${err.message}). Menampilkan data katalog lokal Perpusda Sulteng`
    };
  }

  if (!res.ok) {
    console.warn(`  [fallback Open Library] HTTP error status ${res.status}`);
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
      note: `Fallback aktif: Open Library menjawab dengan status ${res.status}. Menampilkan data katalog lokal Perpusda Sulteng`
    };
  }

  let data;
  try {
    data = await res.json();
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
      note: 'Fallback aktif: respons Open Library bukan JSON yang valid'
    };
  }

  const kunci = `ISBN:${isbnBersih}`;
  const info = data && data[kunci] ? data[kunci] : null;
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
      note: 'ISBN belum terdaftar pada katalog publik Open Library (menggunakan metadata lokal Perpusda Sulteng)'
    };
  }

  const daftarPenulis = Array.isArray(info.authors)
    ? info.authors.map((a) => a.name).filter(Boolean)
    : [];
  const penerbit = Array.isArray(info.publishers) && info.publishers.length > 0
    ? info.publishers.map((p) => p.name).filter(Boolean).join(', ')
    : null;

  return {
    source: 'Open Library',
    found: true,
    isbn: isbnBersih,
    title: info.title || null,
    authors: daftarPenulis,
    publisher: penerbit,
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
    console.warn(`  [fallback Nager.Date] Network/timeout error: ${err.message}`);
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: `Nager.Date tidak dapat dihubungi (${err.message})`
    };
  }

  if (!res.ok) {
    console.warn(`  [fallback Nager.Date] HTTP error status ${res.status}`);
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: `Nager.Date menjawab dengan status ${res.status}`
    };
  }

  try {
    const daftarLibur = await res.json();
    return {
      berhasil: true,
      daftarLibur: Array.isArray(daftarLibur) ? daftarLibur : [],
      catatanError: null
    };
  } catch (err) {
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: 'Respons Nager.Date bukan JSON yang valid'
    };
  }
}

async function statusLayananHariIni() {
  const tanggal = tanggalHariIniWita();
  const [tahun, bulan, hari] = tanggal.split('-').map(Number);
  const objekTanggal = new Date(Date.UTC(tahun, bulan - 1, hari));
  const hariMinggu = objekTanggal.getUTCDay() === 0;

  const hasilNager = await cekHariLiburNager(tahun);
  const liburHariIni = hasilNager.daftarLibur.find((h) => h.date === tanggal) || null;
  const hariLiburNasional = Boolean(liburHariIni);
  const buka = !hariMinggu && !hariLiburNasional;

  let catatan;
  if (!hasilNager.berhasil) {
    catatan = hariMinggu
      ? `Tutup layanan rutin hari Minggu (Fallback lokal aktif: ${hasilNager.catatanError})`
      : `Buka layanan berdasarkan jadwal lokal Senin-Sabtu (Fallback aktif: ${hasilNager.catatanError})`;
  } else if (hariLiburNasional) {
    catatan = `Tutup layanan karena Libur Nasional: ${liburHariIni.localName} (${liburHariIni.name})`;
  } else if (hariMinggu) {
    catatan = 'Tutup layanan rutin hari Minggu';
  } else {
    catatan = 'Buka layanan normal Perpusda Sulteng (08.00 - 16.00 WITA)';
  }

  return {
    date: tanggal,
    timezone: 'Asia/Makassar (WITA)',
    isOpen: buka,
    isSunday: hariMinggu,
    isNationalHoliday: hariLiburNasional,
    holidayName: liburHariIni ? liburHariIni.localName : null,
    source: hasilNager.berhasil ? 'Nager.Date Public Holiday API' : 'Fallback Kalender Lokal',
    note: catatan
  };
}

async function hitungJatuhTempoKerja(tanggalPinjam) {
  const [tahunAwal, bulanAwal, hariAwal] = tanggalPinjam.split('-').map(Number);
  const kandidat = new Date(Date.UTC(tahunAwal, bulanAwal - 1, hariAwal));
  kandidat.setUTCDate(kandidat.getUTCDate() + 7);

  const petaLiburTahun = new Map();
  let adaFallbackNager = false;
  let alasanFallback = '';

  async function ambilLiburTahun(thn) {
    if (!petaLiburTahun.has(thn)) {
      const hasil = await cekHariLiburNager(thn);
      if (!hasil.berhasil) {
        adaFallbackNager = true;
        alasanFallback = hasil.catatanError;
      }
      petaLiburTahun.set(thn, hasil.daftarLibur);
    }
    return petaLiburTahun.get(thn);
  }

  const alasanGeser = [];
  let batasIterasi = 30;

  while (batasIterasi > 0) {
    batasIterasi--;
    const tglStr = formatTanggalUtc(kandidat);
    const daftarLibur = await ambilLiburTahun(kandidat.getUTCFullYear());
    const libur = daftarLibur.find((h) => h.date === tglStr);
    const adalahMinggu = kandidat.getUTCDay() === 0;

    if (libur) {
      alasanGeser.push(`${tglStr} (${libur.localName})`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }

    if (adalahMinggu) {
      alasanGeser.push(`${tglStr} (Hari Minggu)`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }

    break;
  }

  const dueDate = formatTanggalUtc(kandidat);
  const holidayAdjusted = alasanGeser.length > 0;

  let holidayNote;
  if (holidayAdjusted && adaFallbackNager) {
    holidayNote = `Jatuh tempo digeser melewati ${alasanGeser.join(', ')} (Fallback lokal aktif: ${alasanFallback})`;
  } else if (holidayAdjusted) {
    holidayNote = `Jatuh tempo digeser otomatis karena melewati: ${alasanGeser.join(', ')}`;
  } else if (adaFallbackNager) {
    holidayNote = `Jatuh tempo dihitung dengan kalender lokal tanpa hari Minggu (Fallback aktif: ${alasanFallback})`;
  } else {
    holidayNote = 'Jatuh tempo jatuh pada hari layanan Perpusda Sulteng';
  }

  return {
    dueDate,
    holidayAdjusted,
    holidayNote
  };
}


// ---------- penerjemah bentuk versi (/v1 vs /v2) ----------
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

// ---------- router ----------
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
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /books`);
    }
    return kirimJSON(res, 200, daftarBuku.map(bentukBukuV1));
  }

  const id = Number(segmen[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
  }

  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /books/:id`);
  }

  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }

  return kirimJSON(res, 200, bentukBukuV1(buku));
}

// ---------- server ----------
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
  console.log(`Server berjalan di http://localhost:${PORT}`);
});
```

### Langkah 3 — Perintah Git Commit & Merge Maira
```bash
git add server.js
git commit -m "Tambah integrasi Open Library dan Nager.Date dengan timeout serta fallback"
git push -u origin feat/integrasi-public-api
git checkout main
git pull origin main
git merge feat/integrasi-public-api
git push origin main
```

---

# TAHAP 2 — Keamanan & Autentikasi (2. Akbar)

**Branch:** `feat/keamanan-autentikasi`
Pada tahap ini **Akbar** membuat file `buat-pengguna.js`, membuat file rahasia lokal (`.env` dan `data/kunci-api.json`), serta memperbarui `server.js` untuk menambahkan keamanan `x-api-key`, `scryptSync`, JWT `HS256`, `wajibLogin`, `wajibPeran`, dan `POST /login`.

### Langkah 1 — Tarik Update `main` & Buat Branch `feat/keamanan-autentikasi`
```bash
git checkout main
git pull origin main
git switch -c feat/keamanan-autentikasi
```

### Langkah 2 — Buat File Baru `buat-pengguna.js` (Sejajar dengan `server.js`)
Buat file baru bernama `buat-pengguna.js` lalu tempelkan seluruh kode berikut:

```javascript
const crypto = require('crypto');
const fs = require('fs');
const path = require('path');

const FILE_PENGGUNA = path.join(__dirname, 'data', 'pengguna.json');
const PERAN_SAH = ['admin', 'member'];
const [username, password, role, ...bagianNama] = process.argv.slice(2);
const fullName = bagianNama.join(' ').trim();

if (!username || !password || !PERAN_SAH.includes(role) || !fullName) {
  console.log('Cara pakai: node buat-pengguna.js <username> <password> <admin|member> "<nama lengkap>"');
  process.exit(1);
}

const folderData = path.dirname(FILE_PENGGUNA);
if (!fs.existsSync(folderData)) {
  fs.mkdirSync(folderData, { recursive: true });
}

let daftarPengguna = [];
if (fs.existsSync(FILE_PENGGUNA)) {
  const isiMentah = fs.readFileSync(FILE_PENGGUNA, 'utf8').trim();
  if (isiMentah !== '') {
    let hasilParse;
    try {
      hasilParse = JSON.parse(isiMentah);
    } catch (err) {
      console.error('File data/pengguna.json rusak (bukan JSON valid):', err.message);
      process.exit(1);
    }
    if (Array.isArray(hasilParse)) {
      daftarPengguna = hasilParse;
    }
  }
}

if (daftarPengguna.some((u) => u.username === username)) {
  console.log(`Username ${username} sudah terdaftar`);
  process.exit(1);
}

const salt = crypto.randomBytes(16).toString('hex');
const passwordHash = crypto.scryptSync(password, salt, 32).toString('hex');
const idBaru = daftarPengguna.length === 0 ? 1 : Math.max(...daftarPengguna.map((u) => u.id)) + 1;

daftarPengguna.push({
  id: idBaru,
  username: username,
  fullName: fullName,
  role: role,
  salt: salt,
  passwordHash: passwordHash
});

fs.writeFileSync(FILE_PENGGUNA, JSON.stringify(daftarPengguna, null, 2));
console.log(`Pengguna ${username} (${fullName}) dengan role ${role} berhasil dibuat`);
```

### Langkah 3 — Buat File Lokal `.env`, `data/kunci-api.json`, dan Daftarkan Akun
*(Catatan: Ketiga file lokal di langkah ini sudah otomatis diabaikan oleh `.gitignore` sehingga tidak akan ikut ke GitHub. Anggota lain juga wajib membuat ketiga file ini di laptopnya saat akan menjalankan server).*

1. Buat file **`.env`** (sejajar dengan `server.js`):
```env
PORT=3000
RAHASIA_TOKEN=kunci-rahasia-perpusda-sulawesi-tengah-2026-aman
```

2. Buat file **`data/kunci-api.json`** (di dalam folder `data/`):
```json
[
  { "aplikasi": "Katalog Web Perpusda Sulteng", "kunci": "perpusda-sulteng-web-2026" },
  { "aplikasi": "Client Konsol Pemustaka", "kunci": "perpusda-konsol-7712" }
]
```

3. Jalankan 2 perintah berikut di terminal untuk membuat **`data/pengguna.json`**:
```bash
node buat-pengguna.js pustakawan1 sulteng2026 admin "Pustakawan Utama Perpusda"
node buat-pengguna.js F5512520037 kaili2026 member "Moh Akbar Nusantara"
```

### Langkah 4 — Perubahan pada `server.js` oleh Akbar (5 Titik Jelas)

#### Titik 1: Ganti Bagian Kepala `server.js` (Konfigurasi & Konstanta)
* **Hapus** bagian paling atas `server.js` mulai dari baris pertama `const http = require('http');` **sampai tepat di atas** baris `// ---------- helper respons ----------`.
* **Gantikan** dengan kode berikut:
```javascript
const http = require('http');
const fs = require('fs/promises');
const path = require('path');
const crypto = require('crypto');

// ---------- konfigurasi & konstanta ----------
const PORT = Number(process.env.PORT) || 3000;
const RAHASIA_TOKEN = process.env.RAHASIA_TOKEN;
const MASA_TOKEN = 3600;
const TANGGAL_V1_BERAKHIR = '2027-06-30T00:00:00Z';
const NAMA_INSTITUSI = 'Dinas Perpustakaan dan Kearsipan Provinsi Sulawesi Tengah';

if (!RAHASIA_TOKEN) {
  console.error('RAHASIA_TOKEN belum diatur. Jalankan: node --watch --env-file=.env server.js');
  process.exit(1);
}

const FILE_BUKU = path.join(__dirname, 'data', 'buku.json');
const FILE_PEMINJAMAN = path.join(__dirname, 'data', 'peminjaman.json');
const FILE_PENGGUNA = path.join(__dirname, 'data', 'pengguna.json');
const FILE_KUNCI_API = path.join(__dirname, 'data', 'kunci-api.json');

console.log('==============================================================');
console.log('API Layanan Katalog & Peminjaman Buku — Perpusda Sulteng');
console.log('Kelompok 4 — Mata Kuliah Rekayasa API (F09252013)');
console.log('==============================================================');

```

#### Titik 2: Ganti Bagian `// ---------- helper data ----------` dan Tambahkan `buatError` & `bacaBody`
* **Cari** bagian `// ---------- helper data ----------` yang berisi `bacaDataBuku` lama, sampai baris `// ---------- helper request & waktu ----------`:
  ```javascript
  // ---------- helper data ----------
  async function bacaDataBuku() {
    const isi = (await fs.readFile(FILE_BUKU, 'utf8')).trim();
    return isi ? JSON.parse(isi) : [];
  }

  // ---------- helper request & waktu ----------
  ```
* **Gantikan** blok tersebut dengan kode berikut (sehingga `buatError` dan `bacaBody` berada tepat di atas `normalisasiIsbn`):
```javascript
// ---------- helper data ----------
async function bacaJsonArrayAman(lokasiFile, namaFileLog) {
  try {
    const isi = (await fs.readFile(lokasiFile, 'utf8')).trim();
    if (isi === '') {
      return [];
    }
    const data = JSON.parse(isi);
    return Array.isArray(data) ? data : [];
  } catch (err) {
    if (err.code === 'ENOENT') {
      console.warn(`  [peringatan] File ${namaFileLog} belum tersedia di folder data/`);
      return [];
    }
    throw err;
  }
}

async function bacaDataBuku() {
  return bacaJsonArrayAman(FILE_BUKU, 'buku.json');
}

async function simpanDataBuku(data) {
  await fs.writeFile(FILE_BUKU, JSON.stringify(data, null, 2));
}

async function bacaDataPeminjaman() {
  return bacaJsonArrayAman(FILE_PEMINJAMAN, 'peminjaman.json');
}

async function simpanDataPeminjaman(data) {
  await fs.writeFile(FILE_PEMINJAMAN, JSON.stringify(data, null, 2));
}

async function bacaDataPengguna() {
  return bacaJsonArrayAman(FILE_PENGGUNA, 'pengguna.json');
}

async function bacaDataKunciApi() {
  return bacaJsonArrayAman(FILE_KUNCI_API, 'kunci-api.json');
}


// ---------- helper request & waktu ----------
function buatError(statusCode, pesan) {
  const err = new Error(pesan);
  err.statusCode = statusCode;
  return err;
}

function bacaBody(req) {
  return new Promise((resolve, reject) => {
    let body = '';
    req.on('data', (chunk) => {
      body += chunk;
    });
    req.on('end', () => {
      if (body.trim() === '') return resolve(null);
      try {
        resolve(JSON.parse(body));
      } catch (err) {
        reject(buatError(400, 'Body request bukan JSON yang valid'));
      }
    });
    req.on('error', reject);
  });
}
```

#### Titik 3: Sisipkan Fungsi Keamanan Tepat di Atas `// ---------- integrasi 2 public API dengan resilience ----------`
* **Cari** baris komentar `// ---------- integrasi 2 public API dengan resilience ----------`.
* **Tempelkan** kode keamanan berikut **TEPAT DI ATAS** baris `// ---------- integrasi 2 public API dengan resilience ----------`:
```javascript
// ---------- keamanan (Lapis 1: API Key, Lapis 2: JWT, Lapis 3: Role) ----------
async function periksaKunciApi(req) {
  const kunci = req.headers['x-api-key'];
  if (!kunci) {
    throw buatError(401, 'API key tidak disertakan. Kirim melalui header x-api-key');
  }

  const daftarKunci = await bacaDataKunciApi();
  const pemilik = daftarKunci.find((k) => (k.kunci || k.key) === kunci);
  if (!pemilik) {
    throw buatError(401, 'API key tidak dikenal');
  }
  return pemilik;
}

function bandingkanAman(a, b) {
  const x = Buffer.from(String(a));
  const y = Buffer.from(String(b));
  return x.length === y.length && crypto.timingSafeEqual(x, y);
}

function passwordCocok(password, pengguna) {
  const hash = crypto.scryptSync(password, pengguna.salt, 32).toString('hex');
  return bandingkanAman(hash, pengguna.passwordHash);
}

function keBase64Url(data) {
  return Buffer.from(JSON.stringify(data)).toString('base64url');
}

function tandaTangan(teks) {
  return crypto.createHmac('sha256', RAHASIA_TOKEN).update(teks).digest('base64url');
}

function buatToken(pengguna) {
  const header = keBase64Url({ alg: 'HS256', typ: 'JWT' });
  const payload = keBase64Url({
    sub: String(pengguna.id),
    username: pengguna.username,
    fullName: pengguna.fullName || pengguna.username,
    role: pengguna.role,
    exp: Math.floor(Date.now() / 1000) + MASA_TOKEN
  });
  const ttd = tandaTangan(`${header}.${payload}`);
  return `${header}.${payload}.${ttd}`;
}

function bacaToken(token) {
  const bagian = token.split('.');
  if (bagian.length !== 3 || bagian.some((b) => b === '')) {
    throw buatError(401, 'Format token tidak valid');
  }

  const [header, payload, ttd] = bagian;
  if (!bandingkanAman(ttd, tandaTangan(`${header}.${payload}`))) {
    throw buatError(401, 'Tanda tangan token tidak cocok');
  }

  let isi;
  try {
    isi = JSON.parse(Buffer.from(payload, 'base64url').toString('utf8'));
  } catch (err) {
    throw buatError(401, 'Format payload token tidak valid');
  }

  if (typeof isi.exp !== 'number' || isi.exp < Math.floor(Date.now() / 1000)) {
    throw buatError(401, 'Token sudah kedaluwarsa, silakan login kembali');
  }
  return isi;
}

function bacaPengguna(req) {
  const nilai = req.headers['authorization'];
  if (!nilai) {
    return null;
  }
  if (!nilai.startsWith('Bearer ')) {
    throw buatError(401, 'Format header Authorization harus berupa Bearer <token>');
  }
  const token = nilai.slice(7).trim();
  if (!token) {
    throw buatError(401, 'Token Bearer tidak boleh kosong');
  }
  return bacaToken(token);
}

function wajibLogin(pengguna) {
  if (!pengguna) {
    throw buatError(401, 'Anda belum login. Kirim token melalui header Authorization');
  }
  return pengguna;
}

function wajibPeran(pengguna, daftarPeranDiizinkan) {
  wajibLogin(pengguna);
  if (!daftarPeranDiizinkan.includes(pengguna.role)) {
    throw buatError(403, `Role ${pengguna.role} tidak berhak melakukan tindakan ini`);
  }
  return pengguna;
}

```

#### Titik 4: Sisipkan Handler `tanganiLogin` Tepat di Atas `// ---------- router ----------`
* **Cari** baris komentar `// ---------- router ----------`.
* **Tempelkan** kode berikut **TEPAT DI ATAS** baris `// ---------- router ----------`:
```javascript
// ---------- handler REST ----------
async function tanganiLogin(req, res) {
  if (req.method !== 'POST') {
    res.setHeader('Allow', 'POST');
    return kirimError(res, 405, 'Endpoint /login hanya menerima method POST');
  }

  const input = await bacaBody(req);
  const lengkap = input !== null
    && typeof input === 'object'
    && !Array.isArray(input)
    && typeof input.username === 'string'
    && input.username.trim() !== ''
    && typeof input.password === 'string'
    && input.password !== '';

  if (!lengkap) {
    return kirimError(res, 400, 'Body harus memuat username dan password');
  }

  const daftarPengguna = await bacaDataPengguna();
  const pengguna = daftarPengguna.find((u) => u.username === input.username.trim());
  if (!pengguna || !passwordCocok(input.password, pengguna)) {
    return kirimError(res, 401, 'Username atau password salah');
  }

  kirimJSON(res, 200, {
    token: buatToken(pengguna),
    tokenType: 'Bearer',
    expiresIn: MASA_TOKEN
  });
}
```

#### Titik 5: Ganti Bagian `router` (Tambah `periksaKunciApi` & `/login`) dan Blok `catch` pada `server`
* **Cari** dari baris `// ---------- router ----------` **sampai baris paling bawah file `server.js`**.
* **Gantikan** dengan kode berikut:
```javascript
// ---------- router ----------
async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  const aplikasi = await periksaKunciApi(req);
  console.log(`  aplikasi: ${aplikasi.aplikasi || aplikasi.client}`);

  if (segmen[0] === 'login' && segmen.length === 1) {
    return tanganiLogin(req, res);
  }

  if (segmen[0] !== 'books' || segmen.length > 2) {
    return kirimError(res, 404, 'Endpoint tidak ditemukan');
  }

  const daftarBuku = await bacaDataBuku();

  if (segmen.length === 1) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /books`);
    }
    return kirimJSON(res, 200, daftarBuku.map(bentukBukuV1));
  }

  const id = Number(segmen[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
  }

  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /books/:id`);
  }

  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }

  return kirimJSON(res, 200, bentukBukuV1(buku));
}

// ---------- server ----------
const server = http.createServer(async (req, res) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
  try {
    await router(req, res);
  } catch (err) {
    if (err.statusCode) {
      return kirimError(res, err.statusCode, err.message);
    }
    console.error(err);
    kirimError(res, 500, 'Terjadi kesalahan pada server');
  }
});

server.listen(PORT, () => {
  console.log(`Server berjalan di http://localhost:${PORT}`);
});
```

### (Alternatif Anti-Bingung Akbar) Kode Utuh `server.js` Hasil Akhir Tahap 2
Jika Akbar ingin langsung menempel tanpa takut salah baris, cukup salin dan ganti seluruh isi `server.js` dengan kode utuh Tahap 2 berikut:

```javascript
const http = require('http');
const fs = require('fs/promises');
const path = require('path');
const crypto = require('crypto');

// ---------- konfigurasi & konstanta ----------
const PORT = Number(process.env.PORT) || 3000;
const RAHASIA_TOKEN = process.env.RAHASIA_TOKEN;
const MASA_TOKEN = 3600;
const TANGGAL_V1_BERAKHIR = '2027-06-30T00:00:00Z';
const NAMA_INSTITUSI = 'Dinas Perpustakaan dan Kearsipan Provinsi Sulawesi Tengah';

if (!RAHASIA_TOKEN) {
  console.error('RAHASIA_TOKEN belum diatur. Jalankan: node --watch --env-file=.env server.js');
  process.exit(1);
}

const FILE_BUKU = path.join(__dirname, 'data', 'buku.json');
const FILE_PEMINJAMAN = path.join(__dirname, 'data', 'peminjaman.json');
const FILE_PENGGUNA = path.join(__dirname, 'data', 'pengguna.json');
const FILE_KUNCI_API = path.join(__dirname, 'data', 'kunci-api.json');

console.log('==============================================================');
console.log('API Layanan Katalog & Peminjaman Buku — Perpusda Sulteng');
console.log('Kelompok 4 — Mata Kuliah Rekayasa API (F09252013)');
console.log('==============================================================');


// ---------- helper respons ----------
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


// ---------- helper data ----------
async function bacaJsonArrayAman(lokasiFile, namaFileLog) {
  try {
    const isi = (await fs.readFile(lokasiFile, 'utf8')).trim();
    if (isi === '') {
      return [];
    }
    const data = JSON.parse(isi);
    return Array.isArray(data) ? data : [];
  } catch (err) {
    if (err.code === 'ENOENT') {
      console.warn(`  [peringatan] File ${namaFileLog} belum tersedia di folder data/`);
      return [];
    }
    throw err;
  }
}

async function bacaDataBuku() {
  return bacaJsonArrayAman(FILE_BUKU, 'buku.json');
}

async function simpanDataBuku(data) {
  await fs.writeFile(FILE_BUKU, JSON.stringify(data, null, 2));
}

async function bacaDataPeminjaman() {
  return bacaJsonArrayAman(FILE_PEMINJAMAN, 'peminjaman.json');
}

async function simpanDataPeminjaman(data) {
  await fs.writeFile(FILE_PEMINJAMAN, JSON.stringify(data, null, 2));
}

async function bacaDataPengguna() {
  return bacaJsonArrayAman(FILE_PENGGUNA, 'pengguna.json');
}

async function bacaDataKunciApi() {
  return bacaJsonArrayAman(FILE_KUNCI_API, 'kunci-api.json');
}


// ---------- helper request & waktu ----------
function buatError(statusCode, pesan) {
  const err = new Error(pesan);
  err.statusCode = statusCode;
  return err;
}

function bacaBody(req) {
  return new Promise((resolve, reject) => {
    let body = '';
    req.on('data', (chunk) => {
      body += chunk;
    });
    req.on('end', () => {
      if (body.trim() === '') return resolve(null);
      try {
        resolve(JSON.parse(body));
      } catch (err) {
        reject(buatError(400, 'Body request bukan JSON yang valid'));
      }
    });
    req.on('error', reject);
  });
}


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


// ---------- keamanan (Lapis 1: API Key, Lapis 2: JWT, Lapis 3: Role) ----------
async function periksaKunciApi(req) {
  const kunci = req.headers['x-api-key'];
  if (!kunci) {
    throw buatError(401, 'API key tidak disertakan. Kirim melalui header x-api-key');
  }

  const daftarKunci = await bacaDataKunciApi();
  const pemilik = daftarKunci.find((k) => (k.kunci || k.key) === kunci);
  if (!pemilik) {
    throw buatError(401, 'API key tidak dikenal');
  }
  return pemilik;
}

function bandingkanAman(a, b) {
  const x = Buffer.from(String(a));
  const y = Buffer.from(String(b));
  return x.length === y.length && crypto.timingSafeEqual(x, y);
}

function passwordCocok(password, pengguna) {
  const hash = crypto.scryptSync(password, pengguna.salt, 32).toString('hex');
  return bandingkanAman(hash, pengguna.passwordHash);
}

function keBase64Url(data) {
  return Buffer.from(JSON.stringify(data)).toString('base64url');
}

function tandaTangan(teks) {
  return crypto.createHmac('sha256', RAHASIA_TOKEN).update(teks).digest('base64url');
}

function buatToken(pengguna) {
  const header = keBase64Url({ alg: 'HS256', typ: 'JWT' });
  const payload = keBase64Url({
    sub: String(pengguna.id),
    username: pengguna.username,
    fullName: pengguna.fullName || pengguna.username,
    role: pengguna.role,
    exp: Math.floor(Date.now() / 1000) + MASA_TOKEN
  });
  const ttd = tandaTangan(`${header}.${payload}`);
  return `${header}.${payload}.${ttd}`;
}

function bacaToken(token) {
  const bagian = token.split('.');
  if (bagian.length !== 3 || bagian.some((b) => b === '')) {
    throw buatError(401, 'Format token tidak valid');
  }

  const [header, payload, ttd] = bagian;
  if (!bandingkanAman(ttd, tandaTangan(`${header}.${payload}`))) {
    throw buatError(401, 'Tanda tangan token tidak cocok');
  }

  let isi;
  try {
    isi = JSON.parse(Buffer.from(payload, 'base64url').toString('utf8'));
  } catch (err) {
    throw buatError(401, 'Format payload token tidak valid');
  }

  if (typeof isi.exp !== 'number' || isi.exp < Math.floor(Date.now() / 1000)) {
    throw buatError(401, 'Token sudah kedaluwarsa, silakan login kembali');
  }
  return isi;
}

function bacaPengguna(req) {
  const nilai = req.headers['authorization'];
  if (!nilai) {
    return null;
  }
  if (!nilai.startsWith('Bearer ')) {
    throw buatError(401, 'Format header Authorization harus berupa Bearer <token>');
  }
  const token = nilai.slice(7).trim();
  if (!token) {
    throw buatError(401, 'Token Bearer tidak boleh kosong');
  }
  return bacaToken(token);
}

function wajibLogin(pengguna) {
  if (!pengguna) {
    throw buatError(401, 'Anda belum login. Kirim token melalui header Authorization');
  }
  return pengguna;
}

function wajibPeran(pengguna, daftarPeranDiizinkan) {
  wajibLogin(pengguna);
  if (!daftarPeranDiizinkan.includes(pengguna.role)) {
    throw buatError(403, `Role ${pengguna.role} tidak berhak melakukan tindakan ini`);
  }
  return pengguna;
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
    console.warn(`  [fallback Open Library] Network/timeout error: ${err.message}`);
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
      note: `Fallback aktif: Open Library tidak dapat dihubungi (${err.message}). Menampilkan data katalog lokal Perpusda Sulteng`
    };
  }

  if (!res.ok) {
    console.warn(`  [fallback Open Library] HTTP error status ${res.status}`);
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
      note: `Fallback aktif: Open Library menjawab dengan status ${res.status}. Menampilkan data katalog lokal Perpusda Sulteng`
    };
  }

  let data;
  try {
    data = await res.json();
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
      note: 'Fallback aktif: respons Open Library bukan JSON yang valid'
    };
  }

  const kunci = `ISBN:${isbnBersih}`;
  const info = data && data[kunci] ? data[kunci] : null;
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
      note: 'ISBN belum terdaftar pada katalog publik Open Library (menggunakan metadata lokal Perpusda Sulteng)'
    };
  }

  const daftarPenulis = Array.isArray(info.authors)
    ? info.authors.map((a) => a.name).filter(Boolean)
    : [];
  const penerbit = Array.isArray(info.publishers) && info.publishers.length > 0
    ? info.publishers.map((p) => p.name).filter(Boolean).join(', ')
    : null;

  return {
    source: 'Open Library',
    found: true,
    isbn: isbnBersih,
    title: info.title || null,
    authors: daftarPenulis,
    publisher: penerbit,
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
    console.warn(`  [fallback Nager.Date] Network/timeout error: ${err.message}`);
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: `Nager.Date tidak dapat dihubungi (${err.message})`
    };
  }

  if (!res.ok) {
    console.warn(`  [fallback Nager.Date] HTTP error status ${res.status}`);
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: `Nager.Date menjawab dengan status ${res.status}`
    };
  }

  try {
    const daftarLibur = await res.json();
    return {
      berhasil: true,
      daftarLibur: Array.isArray(daftarLibur) ? daftarLibur : [],
      catatanError: null
    };
  } catch (err) {
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: 'Respons Nager.Date bukan JSON yang valid'
    };
  }
}

async function statusLayananHariIni() {
  const tanggal = tanggalHariIniWita();
  const [tahun, bulan, hari] = tanggal.split('-').map(Number);
  const objekTanggal = new Date(Date.UTC(tahun, bulan - 1, hari));
  const hariMinggu = objekTanggal.getUTCDay() === 0;

  const hasilNager = await cekHariLiburNager(tahun);
  const liburHariIni = hasilNager.daftarLibur.find((h) => h.date === tanggal) || null;
  const hariLiburNasional = Boolean(liburHariIni);
  const buka = !hariMinggu && !hariLiburNasional;

  let catatan;
  if (!hasilNager.berhasil) {
    catatan = hariMinggu
      ? `Tutup layanan rutin hari Minggu (Fallback lokal aktif: ${hasilNager.catatanError})`
      : `Buka layanan berdasarkan jadwal lokal Senin-Sabtu (Fallback aktif: ${hasilNager.catatanError})`;
  } else if (hariLiburNasional) {
    catatan = `Tutup layanan karena Libur Nasional: ${liburHariIni.localName} (${liburHariIni.name})`;
  } else if (hariMinggu) {
    catatan = 'Tutup layanan rutin hari Minggu';
  } else {
    catatan = 'Buka layanan normal Perpusda Sulteng (08.00 - 16.00 WITA)';
  }

  return {
    date: tanggal,
    timezone: 'Asia/Makassar (WITA)',
    isOpen: buka,
    isSunday: hariMinggu,
    isNationalHoliday: hariLiburNasional,
    holidayName: liburHariIni ? liburHariIni.localName : null,
    source: hasilNager.berhasil ? 'Nager.Date Public Holiday API' : 'Fallback Kalender Lokal',
    note: catatan
  };
}

async function hitungJatuhTempoKerja(tanggalPinjam) {
  const [tahunAwal, bulanAwal, hariAwal] = tanggalPinjam.split('-').map(Number);
  const kandidat = new Date(Date.UTC(tahunAwal, bulanAwal - 1, hariAwal));
  kandidat.setUTCDate(kandidat.getUTCDate() + 7);

  const petaLiburTahun = new Map();
  let adaFallbackNager = false;
  let alasanFallback = '';

  async function ambilLiburTahun(thn) {
    if (!petaLiburTahun.has(thn)) {
      const hasil = await cekHariLiburNager(thn);
      if (!hasil.berhasil) {
        adaFallbackNager = true;
        alasanFallback = hasil.catatanError;
      }
      petaLiburTahun.set(thn, hasil.daftarLibur);
    }
    return petaLiburTahun.get(thn);
  }

  const alasanGeser = [];
  let batasIterasi = 30;

  while (batasIterasi > 0) {
    batasIterasi--;
    const tglStr = formatTanggalUtc(kandidat);
    const daftarLibur = await ambilLiburTahun(kandidat.getUTCFullYear());
    const libur = daftarLibur.find((h) => h.date === tglStr);
    const adalahMinggu = kandidat.getUTCDay() === 0;

    if (libur) {
      alasanGeser.push(`${tglStr} (${libur.localName})`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }

    if (adalahMinggu) {
      alasanGeser.push(`${tglStr} (Hari Minggu)`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }

    break;
  }

  const dueDate = formatTanggalUtc(kandidat);
  const holidayAdjusted = alasanGeser.length > 0;

  let holidayNote;
  if (holidayAdjusted && adaFallbackNager) {
    holidayNote = `Jatuh tempo digeser melewati ${alasanGeser.join(', ')} (Fallback lokal aktif: ${alasanFallback})`;
  } else if (holidayAdjusted) {
    holidayNote = `Jatuh tempo digeser otomatis karena melewati: ${alasanGeser.join(', ')}`;
  } else if (adaFallbackNager) {
    holidayNote = `Jatuh tempo dihitung dengan kalender lokal tanpa hari Minggu (Fallback aktif: ${alasanFallback})`;
  } else {
    holidayNote = 'Jatuh tempo jatuh pada hari layanan Perpusda Sulteng';
  }

  return {
    dueDate,
    holidayAdjusted,
    holidayNote
  };
}


// ---------- penerjemah bentuk versi (/v1 vs /v2) ----------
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

// ---------- handler REST ----------
async function tanganiLogin(req, res) {
  if (req.method !== 'POST') {
    res.setHeader('Allow', 'POST');
    return kirimError(res, 405, 'Endpoint /login hanya menerima method POST');
  }

  const input = await bacaBody(req);
  const lengkap = input !== null
    && typeof input === 'object'
    && !Array.isArray(input)
    && typeof input.username === 'string'
    && input.username.trim() !== ''
    && typeof input.password === 'string'
    && input.password !== '';

  if (!lengkap) {
    return kirimError(res, 400, 'Body harus memuat username dan password');
  }

  const daftarPengguna = await bacaDataPengguna();
  const pengguna = daftarPengguna.find((u) => u.username === input.username.trim());
  if (!pengguna || !passwordCocok(input.password, pengguna)) {
    return kirimError(res, 401, 'Username atau password salah');
  }

  kirimJSON(res, 200, {
    token: buatToken(pengguna),
    tokenType: 'Bearer',
    expiresIn: MASA_TOKEN
  });
}

// ---------- router ----------
async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  const aplikasi = await periksaKunciApi(req);
  console.log(`  aplikasi: ${aplikasi.aplikasi || aplikasi.client}`);

  if (segmen[0] === 'login' && segmen.length === 1) {
    return tanganiLogin(req, res);
  }

  if (segmen[0] !== 'books' || segmen.length > 2) {
    return kirimError(res, 404, 'Endpoint tidak ditemukan');
  }

  const daftarBuku = await bacaDataBuku();

  if (segmen.length === 1) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /books`);
    }
    return kirimJSON(res, 200, daftarBuku.map(bentukBukuV1));
  }

  const id = Number(segmen[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
  }

  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /books/:id`);
  }

  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }

  return kirimJSON(res, 200, bentukBukuV1(buku));
}

// ---------- server ----------
const server = http.createServer(async (req, res) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
  try {
    await router(req, res);
  } catch (err) {
    if (err.statusCode) {
      return kirimError(res, err.statusCode, err.message);
    }
    console.error(err);
    kirimError(res, 500, 'Terjadi kesalahan pada server');
  }
});

server.listen(PORT, () => {
  console.log(`Server berjalan di http://localhost:${PORT}`);
});
```

### Langkah 5 — Perintah Git Commit & Merge Akbar (Tahap 2)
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

# TAHAP 3 — REST `/v2` Berelasi & Deprecation `/v1` (3. Bagus)

**Branch:** `feat/rest-versioning`
Pada tahap ini **Bagus** menambahkan `bentukBukuV2`, logika bisnis buku & peminjaman, seluruh handler REST `/v1/books`, `/v2/books`, dan `/v2/loans`, serta memperbarui `router` agar mendukung versioning `/v1` (dengan header `Sunset`) dan `/v2`.

### Langkah 1 — Clone / Pull Repository & Buat Branch `feat/rest-versioning`
```bash
git clone https://github.com/mohakbarnusantara/project-base-2-api-kelompok-4.git
cd project-base-2-api-kelompok-4
git checkout main
git pull origin main
git switch -c feat/rest-versioning
```

### Langkah 2 — Perubahan pada `server.js` oleh Bagus (3 Titik Jelas)

#### Titik 1: Sisipkan `bentukBukuV2` serta Logika Bisnis Buku & Peminjaman
* **Cari** fungsi `bentukBukuV1(buku)` dan baris komentar `// ---------- handler REST ----------` yang berada tepat di bawahnya:
  ```javascript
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

  // ---------- handler REST ----------
  ```
* **Tempelkan** kode berikut **TEPAT DI BAWAH kurung kurawal penutup `bentukBukuV1`** (yakni **TEPAT DI ATAS** baris `// ---------- handler REST ----------`):
```javascript
async function bentukBukuV2(buku) {
  const externalMetadata = await ambilMetadataOpenLibrary(buku.isbn);
  return {
    id: buku.id,
    isbn: buku.isbn,
    title: buku.title,
    author: buku.author,
    category: buku.category,
    inventory: {
      shelf: buku.shelf,
      totalStock: buku.totalStock,
      availableStock: buku.availableStock
    },
    externalMetadata: externalMetadata
  };
}


// ---------- logika bisnis buku ----------
async function siapkanDataBukuBersih(input, bukuLama = null) {
  if (input === null || typeof input !== 'object' || Array.isArray(input)) {
    throw buatError(400, 'Body data buku harus berupa object JSON');
  }

  const objekInventory = input.inventory && typeof input.inventory === 'object' && !Array.isArray(input.inventory)
    ? input.inventory
    : null;

  const isbnMentah = typeof input.isbn === 'string' ? input.isbn.trim() : '';
  const kategoriMentah = typeof input.category === 'string' ? input.category.trim() : '';
  const rakMentah = objekInventory && typeof objekInventory.shelf === 'string'
    ? objekInventory.shelf.trim()
    : (typeof input.shelf === 'string' ? input.shelf.trim() : '');

  const totalStokMentah = objekInventory && objekInventory.totalStock !== undefined
    ? Number(objekInventory.totalStock)
    : Number(input.totalStock);

  const kurang = [];
  if (!isbnMentah) kurang.push('isbn');
  if (!kategoriMentah) kurang.push('category');
  if (!rakMentah) kurang.push('shelf');
  if (kurang.length > 0) {
    throw buatError(400, `Field wajib belum diisi: ${kurang.join(', ')}`);
  }

  const isbnBersih = normalisasiIsbn(isbnMentah);
  if (!/^[0-9]{9}[0-9X]$|^[0-9]{13}$/.test(isbnBersih)) {
    throw buatError(400, 'Format isbn tidak valid (gunakan ISBN-10 atau ISBN-13)');
  }

  if (!Number.isInteger(totalStokMentah) || totalStokMentah < 1) {
    throw buatError(400, 'totalStock harus berupa bilangan bulat positif minimal 1');
  }

  const judulManual = typeof input.title === 'string' ? input.title.trim() : '';
  const penulisManual = typeof input.author === 'string' ? input.author.trim() : '';

  let judulAkhir = judulManual;
  let penulisAkhir = penulisManual;

  if (!judulAkhir || !penulisAkhir) {
    const metadata = await ambilMetadataOpenLibrary(isbnBersih);
    if (!judulAkhir && metadata.found && metadata.title) {
      judulAkhir = metadata.title.trim();
    }
    if (!penulisAkhir && metadata.found && metadata.authors.length > 0) {
      penulisAkhir = metadata.authors.join(', ');
    }
  }

  if (!judulAkhir) {
    throw buatError(400, 'Judul buku (title) tidak ditemukan di Open Library dan wajib diisi secara manual');
  }
  if (!penulisAkhir) {
    penulisAkhir = bukuLama ? bukuLama.author : 'Penulis Tidak Diketahui';
  }

  const adaAvailableInput = (objekInventory && objekInventory.availableStock !== undefined)
    || input.availableStock !== undefined;

  let availableStockAkhir;
  if (adaAvailableInput) {
    availableStockAkhir = objekInventory && objekInventory.availableStock !== undefined
      ? Number(objekInventory.availableStock)
      : Number(input.availableStock);

    if (!Number.isInteger(availableStockAkhir) || availableStockAkhir < 0 || availableStockAkhir > totalStokMentah) {
      throw buatError(400, 'availableStock harus berupa bilangan bulat antara 0 hingga totalStock');
    }
  } else if (bukuLama) {
    const sedangDipinjam = Math.max(0, bukuLama.totalStock - bukuLama.availableStock);
    if (totalStokMentah < sedangDipinjam) {
      throw buatError(400, `totalStock tidak boleh lebih kecil dari jumlah buku yang sedang dipinjam (${sedangDipinjam})`);
    }
    availableStockAkhir = totalStokMentah - sedangDipinjam;
  } else {
    availableStockAkhir = totalStokMentah;
  }

  return {
    isbn: isbnBersih,
    title: judulAkhir,
    author: penulisAkhir,
    category: kategoriMentah,
    shelf: rakMentah,
    totalStock: totalStokMentah,
    availableStock: availableStockAkhir
  };
}

async function tambahDataBuku(input) {
  const bersih = await siapkanDataBukuBersih(input, null);
  const daftarBuku = await bacaDataBuku();
  const idBaru = daftarBuku.length === 0 ? 1 : Math.max(...daftarBuku.map((b) => b.id)) + 1;
  const bukuBaru = { id: idBaru, ...bersih };

  daftarBuku.push(bukuBaru);
  await simpanDataBuku(daftarBuku);
  return bukuBaru;
}

async function ubahDataBuku(id, input) {
  const daftarBuku = await bacaDataBuku();
  const index = daftarBuku.findIndex((b) => b.id === id);
  if (index === -1) {
    throw buatError(404, `Buku dengan id ${id} tidak ditemukan`);
  }

  const bersih = await siapkanDataBukuBersih(input, daftarBuku[index]);
  daftarBuku[index] = { id: id, ...bersih };
  await simpanDataBuku(daftarBuku);
  return daftarBuku[index];
}

async function hapusDataBuku(id) {
  const daftarBuku = await bacaDataBuku();
  const index = daftarBuku.findIndex((b) => b.id === id);
  if (index === -1) {
    throw buatError(404, `Buku dengan id ${id} tidak ditemukan`);
  }

  const daftarPeminjaman = await bacaDataPeminjaman();
  const masihDipinjam = daftarPeminjaman.some((p) => p.bookId === id && p.status === 'borrowed');
  if (masihDipinjam) {
    throw buatError(400, `Buku dengan id ${id} tidak dapat dihapus karena masih berstatus dipinjam`);
  }

  daftarBuku.splice(index, 1);
  await simpanDataBuku(daftarBuku);
}


// ---------- logika bisnis peminjaman ----------
async function tambahDataPeminjaman(input, pengguna) {
  if (input === null || typeof input !== 'object' || Array.isArray(input)) {
    throw buatError(400, 'Body peminjaman harus berupa object JSON yang memuat bookId');
  }

  const bookId = Number(input.bookId);
  if (!Number.isInteger(bookId) || bookId < 1) {
    throw buatError(400, 'bookId harus berupa bilangan bulat positif');
  }

  const daftarBuku = await bacaDataBuku();
  const indexBuku = daftarBuku.findIndex((b) => b.id === bookId);
  if (indexBuku === -1) {
    throw buatError(404, `Buku dengan id ${bookId} tidak ditemukan`);
  }

  const buku = daftarBuku[indexBuku];
  if (buku.availableStock < 1) {
    throw buatError(400, `Stok buku "${buku.title}" sedang habis (availableStock: 0)`);
  }

  const borrowDate = tanggalHariIniWita();
  const infoJatuhTempo = await hitungJatuhTempoKerja(borrowDate);

  daftarBuku[indexBuku] = {
    ...buku,
    availableStock: buku.availableStock - 1
  };
  await simpanDataBuku(daftarBuku);

  const daftarPeminjaman = await bacaDataPeminjaman();
  const idBaru = daftarPeminjaman.length === 0 ? 1 : Math.max(...daftarPeminjaman.map((p) => p.id)) + 1;

  const peminjamanBaru = {
    id: idBaru,
    bookId: buku.id,
    userId: Number(pengguna.sub),
    borrowerName: pengguna.fullName || pengguna.username,
    borrowDate: borrowDate,
    dueDate: infoJatuhTempo.dueDate,
    holidayAdjusted: infoJatuhTempo.holidayAdjusted,
    holidayNote: infoJatuhTempo.holidayNote,
    status: 'borrowed'
  };

  daftarPeminjaman.push(peminjamanBaru);
  await simpanDataPeminjaman(daftarPeminjaman);
  return peminjamanBaru;
}

async function kembalikanDataPeminjaman(id, bodyOpsional) {
  if (bodyOpsional !== null && (typeof bodyOpsional !== 'object' || Array.isArray(bodyOpsional))) {
    throw buatError(400, 'Body pengembalian harus berupa object JSON');
  }

  const daftarPeminjaman = await bacaDataPeminjaman();
  const indexPinjam = daftarPeminjaman.findIndex((p) => p.id === id);
  if (indexPinjam === -1) {
    throw buatError(404, `Transaksi peminjaman dengan id ${id} tidak ditemukan`);
  }

  const pinjam = daftarPeminjaman[indexPinjam];
  if (pinjam.status === 'returned') {
    throw buatError(400, `Transaksi peminjaman dengan id ${id} sudah berstatus returned`);
  }

  const returnDate = bodyOpsional && typeof bodyOpsional.returnDate === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(bodyOpsional.returnDate)
    ? bodyOpsional.returnDate
    : tanggalHariIniWita();

  const daftarBuku = await bacaDataBuku();
  const indexBuku = daftarBuku.findIndex((b) => b.id === pinjam.bookId);
  if (indexBuku !== -1) {
    const buku = daftarBuku[indexBuku];
    daftarBuku[indexBuku] = {
      ...buku,
      availableStock: Math.min(buku.totalStock, buku.availableStock + 1)
    };
    await simpanDataBuku(daftarBuku);
  }

  daftarPeminjaman[indexPinjam] = {
    ...pinjam,
    returnDate: returnDate,
    status: 'returned'
  };
  await simpanDataPeminjaman(daftarPeminjaman);
  return daftarPeminjaman[indexPinjam];
}

async function hapusDataPeminjaman(id) {
  const daftarPeminjaman = await bacaDataPeminjaman();
  const indexPinjam = daftarPeminjaman.findIndex((p) => p.id === id);
  if (indexPinjam === -1) {
    throw buatError(404, `Transaksi peminjaman dengan id ${id} tidak ditemukan`);
  }

  const pinjam = daftarPeminjaman[indexPinjam];
  if (pinjam.status === 'borrowed') {
    const daftarBuku = await bacaDataBuku();
    const indexBuku = daftarBuku.findIndex((b) => b.id === pinjam.bookId);
    if (indexBuku !== -1) {
      const buku = daftarBuku[indexBuku];
      daftarBuku[indexBuku] = {
        ...buku,
        availableStock: Math.min(buku.totalStock, buku.availableStock + 1)
      };
      await simpanDataBuku(daftarBuku);
    }
  }

  daftarPeminjaman.splice(indexPinjam, 1);
  await simpanDataPeminjaman(daftarPeminjaman);
}

function saringKoleksiBuku(daftarBuku, { title, isbn, category }) {
  let hasil = daftarBuku;
  if (title) {
    const kataKunci = title.trim().toLowerCase();
    hasil = hasil.filter((b) => b.title.toLowerCase().includes(kataKunci));
  }
  if (isbn) {
    const targetIsbn = normalisasiIsbn(isbn);
    hasil = hasil.filter((b) => normalisasiIsbn(b.isbn) === targetIsbn);
  }
  if (category) {
    const targetKategori = category.trim().toLowerCase();
    hasil = hasil.filter((b) => b.category.toLowerCase().includes(targetKategori));
  }
  return hasil;
}

```

#### Titik 2: Sisipkan Seluruh Handler REST `v1` dan `v2`
* **Cari** akhir fungsi `tanganiLogin(req, res)` dan baris komentar `// ---------- router ----------` yang berada tepat di bawahnya:
  ```javascript
    kirimJSON(res, 200, {
      token: buatToken(pengguna),
      tokenType: 'Bearer',
      expiresIn: MASA_TOKEN
    });
  }

  // ---------- router ----------
  ```
* **Tempelkan** kode berikut **TEPAT DI BAWAH kurung kurawal penutup `tanganiLogin`** (yakni **TEPAT DI ATAS** baris `// ---------- router ----------`):
```javascript
async function tanganiBukuV1(req, res, url, alamat) {
  if (alamat.length === 1) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /v1/books (versi lama hanya baca)`);
    }

    const daftarBuku = await bacaDataBuku();
    const tersaring = saringKoleksiBuku(daftarBuku, {
      title: url.searchParams.get('title'),
      isbn: url.searchParams.get('isbn'),
      category: url.searchParams.get('category')
    });
    return kirimJSON(res, 200, tersaring.map(bentukBukuV1));
  }

  const id = Number(alamat[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
  }

  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /v1/books/:id`);
  }

  const daftarBuku = await bacaDataBuku();
  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }

  kirimJSON(res, 200, bentukBukuV1(buku));
}

async function daftarBukuV2(req, res, url) {
  const queryTitle = url.searchParams.get('title');
  const queryIsbn = url.searchParams.get('isbn');
  const queryCategory = url.searchParams.get('category');

  const [daftarBuku, serviceStatus] = await Promise.all([
    bacaDataBuku(),
    statusLayananHariIni()
  ]);

  const tersaring = saringKoleksiBuku(daftarBuku, {
    title: queryTitle,
    isbn: queryIsbn,
    category: queryCategory
  });

  const dataV2 = await Promise.all(tersaring.map((buku) => bentukBukuV2(buku)));

  const respons = {
    institution: NAMA_INSTITUSI,
    serviceStatus: serviceStatus,
    total: dataV2.length,
    data: dataV2
  };

  if (queryIsbn && dataV2.length === 0) {
    const referensi = await ambilMetadataOpenLibrary(queryIsbn);
    respons.openLibraryReference = {
      ...referensi,
      note: referensi.found
        ? 'Buku belum tersedia di rak lokal Perpusda Sulteng, menampilkan referensi dari Open Library'
        : referensi.note
    };
  }

  kirimJSON(res, 200, respons);
}

async function detailBukuV2(req, res, id) {
  const daftarBuku = await bacaDataBuku();
  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }
  kirimJSON(res, 200, await bentukBukuV2(buku));
}

async function tambahBukuV2(req, res) {
  const input = await bacaBody(req);
  const bukuBaru = await tambahDataBuku(input);
  res.setHeader('Location', `/v2/books/${bukuBaru.id}`);
  kirimJSON(res, 201, await bentukBukuV2(bukuBaru));
}

async function ubahBukuV2(req, res, id) {
  const input = await bacaBody(req);
  const bukuDiperbarui = await ubahDataBuku(id, input);
  kirimJSON(res, 200, await bentukBukuV2(bukuDiperbarui));
}

async function hapusBukuV2(req, res, id) {
  await hapusDataBuku(id);
  res.writeHead(204);
  res.end();
}

async function daftarPeminjamanV2(req, res, url, pengguna) {
  let daftar = await bacaDataPeminjaman();

  if (pengguna.role !== 'admin') {
    daftar = daftar.filter((p) => p.userId === Number(pengguna.sub));
  }

  const filterStatus = url.searchParams.get('status');
  if (filterStatus) {
    daftar = daftar.filter((p) => p.status === filterStatus);
  }

  kirimJSON(res, 200, daftar);
}

async function detailPeminjamanV2(req, res, id, pengguna) {
  const daftar = await bacaDataPeminjaman();
  const pinjam = daftar.find((p) => p.id === id);
  if (!pinjam) {
    return kirimError(res, 404, `Transaksi peminjaman dengan id ${id} tidak ditemukan`);
  }

  if (pengguna.role !== 'admin' && pinjam.userId !== Number(pengguna.sub)) {
    return kirimError(res, 403, 'Anda tidak berhak mengakses data peminjaman milik anggota lain');
  }

  kirimJSON(res, 200, pinjam);
}

async function tambahPeminjamanV2(req, res, pengguna) {
  const input = await bacaBody(req);
  const pinjamBaru = await tambahDataPeminjaman(input, pengguna);
  res.setHeader('Location', `/v2/loans/${pinjamBaru.id}`);
  kirimJSON(res, 201, pinjamBaru);
}

async function kembalikanPeminjamanV2(req, res, id) {
  const bodyOpsional = await bacaBody(req);
  const pinjamDiperbarui = await kembalikanDataPeminjaman(id, bodyOpsional);
  kirimJSON(res, 200, pinjamDiperbarui);
}

async function hapusPeminjamanV2(req, res, id) {
  await hapusDataPeminjaman(id);
  res.writeHead(204);
  res.end();
}

```

#### Titik 3: Ganti Fungsi `router` dengan Router Berversi `/v1` & `/v2`
* **Hapus** fungsi `router` yang lama, mulai dari baris `// ---------- router ----------` **sampai tepat di atas** baris `// ---------- server ----------`.
* **Gantikan** dengan kode `router` berikut:
```javascript
// ---------- router ----------
async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  const aplikasi = await periksaKunciApi(req);
  console.log(`  aplikasi: ${aplikasi.aplikasi || aplikasi.client}`);

  if (segmen[0] === 'login' && segmen.length === 1) {
    return tanganiLogin(req, res);
  }

  // Seluruh endpoint REST wajib diawali versi /v1 atau /v2
  const versi = segmen[0];
  if (versi !== 'v1' && versi !== 'v2') {
    return kirimError(res, 404, 'Alamat REST harus diawali /v1 atau /v2');
  }

  const alamat = segmen.slice(1);

  if (versi === 'v1') {
    res.setHeader('Sunset', new Date(TANGGAL_V1_BERAKHIR).toUTCString());
    if (alamat[0] === 'books' && alamat.length >= 1 && alamat.length <= 2) {
      return tanganiBukuV1(req, res, url, alamat);
    }
    return kirimError(res, 404, 'Endpoint tidak ditemukan pada versi v1. Gunakan /v2/books atau /v2/loans');
  }

  // Routing /v2/books
  if (alamat[0] === 'books' && alamat.length >= 1 && alamat.length <= 2) {
    if (alamat.length === 1) {
      if (req.method === 'GET') return daftarBukuV2(req, res, url);
      if (req.method === 'POST') {
        wajibPeran(bacaPengguna(req), ['admin']);
        return tambahBukuV2(req, res);
      }
      res.setHeader('Allow', 'GET, POST');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }

    const idBuku = Number(alamat[1]);
    if (!Number.isInteger(idBuku) || idBuku < 1) {
      return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
    }

    if (req.method === 'GET') return detailBukuV2(req, res, idBuku);
    if (req.method === 'PUT') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return ubahBukuV2(req, res, idBuku);
    }
    if (req.method === 'DELETE') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return hapusBukuV2(req, res, idBuku);
    }
    res.setHeader('Allow', 'GET, PUT, DELETE');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }

  // Routing /v2/loans
  if (alamat[0] === 'loans' && alamat.length >= 1 && alamat.length <= 2) {
    if (alamat.length === 1) {
      if (req.method === 'GET') {
        const pengguna = wajibPeran(bacaPengguna(req), ['admin', 'member']);
        return daftarPeminjamanV2(req, res, url, pengguna);
      }
      if (req.method === 'POST') {
        const pengguna = wajibPeran(bacaPengguna(req), ['admin', 'member']);
        return tambahPeminjamanV2(req, res, pengguna);
      }
      res.setHeader('Allow', 'GET, POST');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }

    const idPinjam = Number(alamat[1]);
    if (!Number.isInteger(idPinjam) || idPinjam < 1) {
      return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
    }

    if (req.method === 'GET') {
      const pengguna = wajibPeran(bacaPengguna(req), ['admin', 'member']);
      return detailPeminjamanV2(req, res, idPinjam, pengguna);
    }
    if (req.method === 'PUT') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return kembalikanPeminjamanV2(req, res, idPinjam);
    }
    if (req.method === 'DELETE') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return hapusPeminjamanV2(req, res, idPinjam);
    }
    res.setHeader('Allow', 'GET, PUT, DELETE');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }

  return kirimError(res, 404, 'Endpoint tidak ditemukan');
}

```

### (Alternatif Anti-Bingung Bagus) Kode Utuh `server.js` Hasil Akhir Tahap 3
Atau langsung salin dan ganti seluruh isi `server.js` dengan kode utuh Tahap 3 berikut:

```javascript
const http = require('http');
const fs = require('fs/promises');
const path = require('path');
const crypto = require('crypto');

// ---------- konfigurasi & konstanta ----------
const PORT = Number(process.env.PORT) || 3000;
const RAHASIA_TOKEN = process.env.RAHASIA_TOKEN;
const MASA_TOKEN = 3600;
const TANGGAL_V1_BERAKHIR = '2027-06-30T00:00:00Z';
const NAMA_INSTITUSI = 'Dinas Perpustakaan dan Kearsipan Provinsi Sulawesi Tengah';

if (!RAHASIA_TOKEN) {
  console.error('RAHASIA_TOKEN belum diatur. Jalankan: node --watch --env-file=.env server.js');
  process.exit(1);
}

const FILE_BUKU = path.join(__dirname, 'data', 'buku.json');
const FILE_PEMINJAMAN = path.join(__dirname, 'data', 'peminjaman.json');
const FILE_PENGGUNA = path.join(__dirname, 'data', 'pengguna.json');
const FILE_KUNCI_API = path.join(__dirname, 'data', 'kunci-api.json');

console.log('==============================================================');
console.log('API Layanan Katalog & Peminjaman Buku — Perpusda Sulteng');
console.log('Kelompok 4 — Mata Kuliah Rekayasa API (F09252013)');
console.log('==============================================================');


// ---------- helper respons ----------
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


// ---------- helper data ----------
async function bacaJsonArrayAman(lokasiFile, namaFileLog) {
  try {
    const isi = (await fs.readFile(lokasiFile, 'utf8')).trim();
    if (isi === '') {
      return [];
    }
    const data = JSON.parse(isi);
    return Array.isArray(data) ? data : [];
  } catch (err) {
    if (err.code === 'ENOENT') {
      console.warn(`  [peringatan] File ${namaFileLog} belum tersedia di folder data/`);
      return [];
    }
    throw err;
  }
}

async function bacaDataBuku() {
  return bacaJsonArrayAman(FILE_BUKU, 'buku.json');
}

async function simpanDataBuku(data) {
  await fs.writeFile(FILE_BUKU, JSON.stringify(data, null, 2));
}

async function bacaDataPeminjaman() {
  return bacaJsonArrayAman(FILE_PEMINJAMAN, 'peminjaman.json');
}

async function simpanDataPeminjaman(data) {
  await fs.writeFile(FILE_PEMINJAMAN, JSON.stringify(data, null, 2));
}

async function bacaDataPengguna() {
  return bacaJsonArrayAman(FILE_PENGGUNA, 'pengguna.json');
}

async function bacaDataKunciApi() {
  return bacaJsonArrayAman(FILE_KUNCI_API, 'kunci-api.json');
}


// ---------- helper request & waktu ----------
function buatError(statusCode, pesan) {
  const err = new Error(pesan);
  err.statusCode = statusCode;
  return err;
}

function bacaBody(req) {
  return new Promise((resolve, reject) => {
    let body = '';
    req.on('data', (chunk) => {
      body += chunk;
    });
    req.on('end', () => {
      if (body.trim() === '') return resolve(null);
      try {
        resolve(JSON.parse(body));
      } catch (err) {
        reject(buatError(400, 'Body request bukan JSON yang valid'));
      }
    });
    req.on('error', reject);
  });
}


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


// ---------- keamanan (Lapis 1: API Key, Lapis 2: JWT, Lapis 3: Role) ----------
async function periksaKunciApi(req) {
  const kunci = req.headers['x-api-key'];
  if (!kunci) {
    throw buatError(401, 'API key tidak disertakan. Kirim melalui header x-api-key');
  }

  const daftarKunci = await bacaDataKunciApi();
  const pemilik = daftarKunci.find((k) => (k.kunci || k.key) === kunci);
  if (!pemilik) {
    throw buatError(401, 'API key tidak dikenal');
  }
  return pemilik;
}

function bandingkanAman(a, b) {
  const x = Buffer.from(String(a));
  const y = Buffer.from(String(b));
  return x.length === y.length && crypto.timingSafeEqual(x, y);
}

function passwordCocok(password, pengguna) {
  const hash = crypto.scryptSync(password, pengguna.salt, 32).toString('hex');
  return bandingkanAman(hash, pengguna.passwordHash);
}

function keBase64Url(data) {
  return Buffer.from(JSON.stringify(data)).toString('base64url');
}

function tandaTangan(teks) {
  return crypto.createHmac('sha256', RAHASIA_TOKEN).update(teks).digest('base64url');
}

function buatToken(pengguna) {
  const header = keBase64Url({ alg: 'HS256', typ: 'JWT' });
  const payload = keBase64Url({
    sub: String(pengguna.id),
    username: pengguna.username,
    fullName: pengguna.fullName || pengguna.username,
    role: pengguna.role,
    exp: Math.floor(Date.now() / 1000) + MASA_TOKEN
  });
  const ttd = tandaTangan(`${header}.${payload}`);
  return `${header}.${payload}.${ttd}`;
}

function bacaToken(token) {
  const bagian = token.split('.');
  if (bagian.length !== 3 || bagian.some((b) => b === '')) {
    throw buatError(401, 'Format token tidak valid');
  }

  const [header, payload, ttd] = bagian;
  if (!bandingkanAman(ttd, tandaTangan(`${header}.${payload}`))) {
    throw buatError(401, 'Tanda tangan token tidak cocok');
  }

  let isi;
  try {
    isi = JSON.parse(Buffer.from(payload, 'base64url').toString('utf8'));
  } catch (err) {
    throw buatError(401, 'Format payload token tidak valid');
  }

  if (typeof isi.exp !== 'number' || isi.exp < Math.floor(Date.now() / 1000)) {
    throw buatError(401, 'Token sudah kedaluwarsa, silakan login kembali');
  }
  return isi;
}

function bacaPengguna(req) {
  const nilai = req.headers['authorization'];
  if (!nilai) {
    return null;
  }
  if (!nilai.startsWith('Bearer ')) {
    throw buatError(401, 'Format header Authorization harus berupa Bearer <token>');
  }
  const token = nilai.slice(7).trim();
  if (!token) {
    throw buatError(401, 'Token Bearer tidak boleh kosong');
  }
  return bacaToken(token);
}

function wajibLogin(pengguna) {
  if (!pengguna) {
    throw buatError(401, 'Anda belum login. Kirim token melalui header Authorization');
  }
  return pengguna;
}

function wajibPeran(pengguna, daftarPeranDiizinkan) {
  wajibLogin(pengguna);
  if (!daftarPeranDiizinkan.includes(pengguna.role)) {
    throw buatError(403, `Role ${pengguna.role} tidak berhak melakukan tindakan ini`);
  }
  return pengguna;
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
    console.warn(`  [fallback Open Library] Network/timeout error: ${err.message}`);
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
      note: `Fallback aktif: Open Library tidak dapat dihubungi (${err.message}). Menampilkan data katalog lokal Perpusda Sulteng`
    };
  }

  if (!res.ok) {
    console.warn(`  [fallback Open Library] HTTP error status ${res.status}`);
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
      note: `Fallback aktif: Open Library menjawab dengan status ${res.status}. Menampilkan data katalog lokal Perpusda Sulteng`
    };
  }

  let data;
  try {
    data = await res.json();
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
      note: 'Fallback aktif: respons Open Library bukan JSON yang valid'
    };
  }

  const kunci = `ISBN:${isbnBersih}`;
  const info = data && data[kunci] ? data[kunci] : null;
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
      note: 'ISBN belum terdaftar pada katalog publik Open Library (menggunakan metadata lokal Perpusda Sulteng)'
    };
  }

  const daftarPenulis = Array.isArray(info.authors)
    ? info.authors.map((a) => a.name).filter(Boolean)
    : [];
  const penerbit = Array.isArray(info.publishers) && info.publishers.length > 0
    ? info.publishers.map((p) => p.name).filter(Boolean).join(', ')
    : null;

  return {
    source: 'Open Library',
    found: true,
    isbn: isbnBersih,
    title: info.title || null,
    authors: daftarPenulis,
    publisher: penerbit,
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
    console.warn(`  [fallback Nager.Date] Network/timeout error: ${err.message}`);
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: `Nager.Date tidak dapat dihubungi (${err.message})`
    };
  }

  if (!res.ok) {
    console.warn(`  [fallback Nager.Date] HTTP error status ${res.status}`);
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: `Nager.Date menjawab dengan status ${res.status}`
    };
  }

  try {
    const daftarLibur = await res.json();
    return {
      berhasil: true,
      daftarLibur: Array.isArray(daftarLibur) ? daftarLibur : [],
      catatanError: null
    };
  } catch (err) {
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: 'Respons Nager.Date bukan JSON yang valid'
    };
  }
}

async function statusLayananHariIni() {
  const tanggal = tanggalHariIniWita();
  const [tahun, bulan, hari] = tanggal.split('-').map(Number);
  const objekTanggal = new Date(Date.UTC(tahun, bulan - 1, hari));
  const hariMinggu = objekTanggal.getUTCDay() === 0;

  const hasilNager = await cekHariLiburNager(tahun);
  const liburHariIni = hasilNager.daftarLibur.find((h) => h.date === tanggal) || null;
  const hariLiburNasional = Boolean(liburHariIni);
  const buka = !hariMinggu && !hariLiburNasional;

  let catatan;
  if (!hasilNager.berhasil) {
    catatan = hariMinggu
      ? `Tutup layanan rutin hari Minggu (Fallback lokal aktif: ${hasilNager.catatanError})`
      : `Buka layanan berdasarkan jadwal lokal Senin-Sabtu (Fallback aktif: ${hasilNager.catatanError})`;
  } else if (hariLiburNasional) {
    catatan = `Tutup layanan karena Libur Nasional: ${liburHariIni.localName} (${liburHariIni.name})`;
  } else if (hariMinggu) {
    catatan = 'Tutup layanan rutin hari Minggu';
  } else {
    catatan = 'Buka layanan normal Perpusda Sulteng (08.00 - 16.00 WITA)';
  }

  return {
    date: tanggal,
    timezone: 'Asia/Makassar (WITA)',
    isOpen: buka,
    isSunday: hariMinggu,
    isNationalHoliday: hariLiburNasional,
    holidayName: liburHariIni ? liburHariIni.localName : null,
    source: hasilNager.berhasil ? 'Nager.Date Public Holiday API' : 'Fallback Kalender Lokal',
    note: catatan
  };
}

async function hitungJatuhTempoKerja(tanggalPinjam) {
  const [tahunAwal, bulanAwal, hariAwal] = tanggalPinjam.split('-').map(Number);
  const kandidat = new Date(Date.UTC(tahunAwal, bulanAwal - 1, hariAwal));
  kandidat.setUTCDate(kandidat.getUTCDate() + 7);

  const petaLiburTahun = new Map();
  let adaFallbackNager = false;
  let alasanFallback = '';

  async function ambilLiburTahun(thn) {
    if (!petaLiburTahun.has(thn)) {
      const hasil = await cekHariLiburNager(thn);
      if (!hasil.berhasil) {
        adaFallbackNager = true;
        alasanFallback = hasil.catatanError;
      }
      petaLiburTahun.set(thn, hasil.daftarLibur);
    }
    return petaLiburTahun.get(thn);
  }

  const alasanGeser = [];
  let batasIterasi = 30;

  while (batasIterasi > 0) {
    batasIterasi--;
    const tglStr = formatTanggalUtc(kandidat);
    const daftarLibur = await ambilLiburTahun(kandidat.getUTCFullYear());
    const libur = daftarLibur.find((h) => h.date === tglStr);
    const adalahMinggu = kandidat.getUTCDay() === 0;

    if (libur) {
      alasanGeser.push(`${tglStr} (${libur.localName})`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }

    if (adalahMinggu) {
      alasanGeser.push(`${tglStr} (Hari Minggu)`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }

    break;
  }

  const dueDate = formatTanggalUtc(kandidat);
  const holidayAdjusted = alasanGeser.length > 0;

  let holidayNote;
  if (holidayAdjusted && adaFallbackNager) {
    holidayNote = `Jatuh tempo digeser melewati ${alasanGeser.join(', ')} (Fallback lokal aktif: ${alasanFallback})`;
  } else if (holidayAdjusted) {
    holidayNote = `Jatuh tempo digeser otomatis karena melewati: ${alasanGeser.join(', ')}`;
  } else if (adaFallbackNager) {
    holidayNote = `Jatuh tempo dihitung dengan kalender lokal tanpa hari Minggu (Fallback aktif: ${alasanFallback})`;
  } else {
    holidayNote = 'Jatuh tempo jatuh pada hari layanan Perpusda Sulteng';
  }

  return {
    dueDate,
    holidayAdjusted,
    holidayNote
  };
}


// ---------- penerjemah bentuk versi (/v1 vs /v2) ----------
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

async function bentukBukuV2(buku) {
  const externalMetadata = await ambilMetadataOpenLibrary(buku.isbn);
  return {
    id: buku.id,
    isbn: buku.isbn,
    title: buku.title,
    author: buku.author,
    category: buku.category,
    inventory: {
      shelf: buku.shelf,
      totalStock: buku.totalStock,
      availableStock: buku.availableStock
    },
    externalMetadata: externalMetadata
  };
}


// ---------- logika bisnis buku ----------
async function siapkanDataBukuBersih(input, bukuLama = null) {
  if (input === null || typeof input !== 'object' || Array.isArray(input)) {
    throw buatError(400, 'Body data buku harus berupa object JSON');
  }

  const objekInventory = input.inventory && typeof input.inventory === 'object' && !Array.isArray(input.inventory)
    ? input.inventory
    : null;

  const isbnMentah = typeof input.isbn === 'string' ? input.isbn.trim() : '';
  const kategoriMentah = typeof input.category === 'string' ? input.category.trim() : '';
  const rakMentah = objekInventory && typeof objekInventory.shelf === 'string'
    ? objekInventory.shelf.trim()
    : (typeof input.shelf === 'string' ? input.shelf.trim() : '');

  const totalStokMentah = objekInventory && objekInventory.totalStock !== undefined
    ? Number(objekInventory.totalStock)
    : Number(input.totalStock);

  const kurang = [];
  if (!isbnMentah) kurang.push('isbn');
  if (!kategoriMentah) kurang.push('category');
  if (!rakMentah) kurang.push('shelf');
  if (kurang.length > 0) {
    throw buatError(400, `Field wajib belum diisi: ${kurang.join(', ')}`);
  }

  const isbnBersih = normalisasiIsbn(isbnMentah);
  if (!/^[0-9]{9}[0-9X]$|^[0-9]{13}$/.test(isbnBersih)) {
    throw buatError(400, 'Format isbn tidak valid (gunakan ISBN-10 atau ISBN-13)');
  }

  if (!Number.isInteger(totalStokMentah) || totalStokMentah < 1) {
    throw buatError(400, 'totalStock harus berupa bilangan bulat positif minimal 1');
  }

  const judulManual = typeof input.title === 'string' ? input.title.trim() : '';
  const penulisManual = typeof input.author === 'string' ? input.author.trim() : '';

  let judulAkhir = judulManual;
  let penulisAkhir = penulisManual;

  if (!judulAkhir || !penulisAkhir) {
    const metadata = await ambilMetadataOpenLibrary(isbnBersih);
    if (!judulAkhir && metadata.found && metadata.title) {
      judulAkhir = metadata.title.trim();
    }
    if (!penulisAkhir && metadata.found && metadata.authors.length > 0) {
      penulisAkhir = metadata.authors.join(', ');
    }
  }

  if (!judulAkhir) {
    throw buatError(400, 'Judul buku (title) tidak ditemukan di Open Library dan wajib diisi secara manual');
  }
  if (!penulisAkhir) {
    penulisAkhir = bukuLama ? bukuLama.author : 'Penulis Tidak Diketahui';
  }

  const adaAvailableInput = (objekInventory && objekInventory.availableStock !== undefined)
    || input.availableStock !== undefined;

  let availableStockAkhir;
  if (adaAvailableInput) {
    availableStockAkhir = objekInventory && objekInventory.availableStock !== undefined
      ? Number(objekInventory.availableStock)
      : Number(input.availableStock);

    if (!Number.isInteger(availableStockAkhir) || availableStockAkhir < 0 || availableStockAkhir > totalStokMentah) {
      throw buatError(400, 'availableStock harus berupa bilangan bulat antara 0 hingga totalStock');
    }
  } else if (bukuLama) {
    const sedangDipinjam = Math.max(0, bukuLama.totalStock - bukuLama.availableStock);
    if (totalStokMentah < sedangDipinjam) {
      throw buatError(400, `totalStock tidak boleh lebih kecil dari jumlah buku yang sedang dipinjam (${sedangDipinjam})`);
    }
    availableStockAkhir = totalStokMentah - sedangDipinjam;
  } else {
    availableStockAkhir = totalStokMentah;
  }

  return {
    isbn: isbnBersih,
    title: judulAkhir,
    author: penulisAkhir,
    category: kategoriMentah,
    shelf: rakMentah,
    totalStock: totalStokMentah,
    availableStock: availableStockAkhir
  };
}

async function tambahDataBuku(input) {
  const bersih = await siapkanDataBukuBersih(input, null);
  const daftarBuku = await bacaDataBuku();
  const idBaru = daftarBuku.length === 0 ? 1 : Math.max(...daftarBuku.map((b) => b.id)) + 1;
  const bukuBaru = { id: idBaru, ...bersih };

  daftarBuku.push(bukuBaru);
  await simpanDataBuku(daftarBuku);
  return bukuBaru;
}

async function ubahDataBuku(id, input) {
  const daftarBuku = await bacaDataBuku();
  const index = daftarBuku.findIndex((b) => b.id === id);
  if (index === -1) {
    throw buatError(404, `Buku dengan id ${id} tidak ditemukan`);
  }

  const bersih = await siapkanDataBukuBersih(input, daftarBuku[index]);
  daftarBuku[index] = { id: id, ...bersih };
  await simpanDataBuku(daftarBuku);
  return daftarBuku[index];
}

async function hapusDataBuku(id) {
  const daftarBuku = await bacaDataBuku();
  const index = daftarBuku.findIndex((b) => b.id === id);
  if (index === -1) {
    throw buatError(404, `Buku dengan id ${id} tidak ditemukan`);
  }

  const daftarPeminjaman = await bacaDataPeminjaman();
  const masihDipinjam = daftarPeminjaman.some((p) => p.bookId === id && p.status === 'borrowed');
  if (masihDipinjam) {
    throw buatError(400, `Buku dengan id ${id} tidak dapat dihapus karena masih berstatus dipinjam`);
  }

  daftarBuku.splice(index, 1);
  await simpanDataBuku(daftarBuku);
}


// ---------- logika bisnis peminjaman ----------
async function tambahDataPeminjaman(input, pengguna) {
  if (input === null || typeof input !== 'object' || Array.isArray(input)) {
    throw buatError(400, 'Body peminjaman harus berupa object JSON yang memuat bookId');
  }

  const bookId = Number(input.bookId);
  if (!Number.isInteger(bookId) || bookId < 1) {
    throw buatError(400, 'bookId harus berupa bilangan bulat positif');
  }

  const daftarBuku = await bacaDataBuku();
  const indexBuku = daftarBuku.findIndex((b) => b.id === bookId);
  if (indexBuku === -1) {
    throw buatError(404, `Buku dengan id ${bookId} tidak ditemukan`);
  }

  const buku = daftarBuku[indexBuku];
  if (buku.availableStock < 1) {
    throw buatError(400, `Stok buku "${buku.title}" sedang habis (availableStock: 0)`);
  }

  const borrowDate = tanggalHariIniWita();
  const infoJatuhTempo = await hitungJatuhTempoKerja(borrowDate);

  daftarBuku[indexBuku] = {
    ...buku,
    availableStock: buku.availableStock - 1
  };
  await simpanDataBuku(daftarBuku);

  const daftarPeminjaman = await bacaDataPeminjaman();
  const idBaru = daftarPeminjaman.length === 0 ? 1 : Math.max(...daftarPeminjaman.map((p) => p.id)) + 1;

  const peminjamanBaru = {
    id: idBaru,
    bookId: buku.id,
    userId: Number(pengguna.sub),
    borrowerName: pengguna.fullName || pengguna.username,
    borrowDate: borrowDate,
    dueDate: infoJatuhTempo.dueDate,
    holidayAdjusted: infoJatuhTempo.holidayAdjusted,
    holidayNote: infoJatuhTempo.holidayNote,
    status: 'borrowed'
  };

  daftarPeminjaman.push(peminjamanBaru);
  await simpanDataPeminjaman(daftarPeminjaman);
  return peminjamanBaru;
}

async function kembalikanDataPeminjaman(id, bodyOpsional) {
  if (bodyOpsional !== null && (typeof bodyOpsional !== 'object' || Array.isArray(bodyOpsional))) {
    throw buatError(400, 'Body pengembalian harus berupa object JSON');
  }

  const daftarPeminjaman = await bacaDataPeminjaman();
  const indexPinjam = daftarPeminjaman.findIndex((p) => p.id === id);
  if (indexPinjam === -1) {
    throw buatError(404, `Transaksi peminjaman dengan id ${id} tidak ditemukan`);
  }

  const pinjam = daftarPeminjaman[indexPinjam];
  if (pinjam.status === 'returned') {
    throw buatError(400, `Transaksi peminjaman dengan id ${id} sudah berstatus returned`);
  }

  const returnDate = bodyOpsional && typeof bodyOpsional.returnDate === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(bodyOpsional.returnDate)
    ? bodyOpsional.returnDate
    : tanggalHariIniWita();

  const daftarBuku = await bacaDataBuku();
  const indexBuku = daftarBuku.findIndex((b) => b.id === pinjam.bookId);
  if (indexBuku !== -1) {
    const buku = daftarBuku[indexBuku];
    daftarBuku[indexBuku] = {
      ...buku,
      availableStock: Math.min(buku.totalStock, buku.availableStock + 1)
    };
    await simpanDataBuku(daftarBuku);
  }

  daftarPeminjaman[indexPinjam] = {
    ...pinjam,
    returnDate: returnDate,
    status: 'returned'
  };
  await simpanDataPeminjaman(daftarPeminjaman);
  return daftarPeminjaman[indexPinjam];
}

async function hapusDataPeminjaman(id) {
  const daftarPeminjaman = await bacaDataPeminjaman();
  const indexPinjam = daftarPeminjaman.findIndex((p) => p.id === id);
  if (indexPinjam === -1) {
    throw buatError(404, `Transaksi peminjaman dengan id ${id} tidak ditemukan`);
  }

  const pinjam = daftarPeminjaman[indexPinjam];
  if (pinjam.status === 'borrowed') {
    const daftarBuku = await bacaDataBuku();
    const indexBuku = daftarBuku.findIndex((b) => b.id === pinjam.bookId);
    if (indexBuku !== -1) {
      const buku = daftarBuku[indexBuku];
      daftarBuku[indexBuku] = {
        ...buku,
        availableStock: Math.min(buku.totalStock, buku.availableStock + 1)
      };
      await simpanDataBuku(daftarBuku);
    }
  }

  daftarPeminjaman.splice(indexPinjam, 1);
  await simpanDataPeminjaman(daftarPeminjaman);
}

function saringKoleksiBuku(daftarBuku, { title, isbn, category }) {
  let hasil = daftarBuku;
  if (title) {
    const kataKunci = title.trim().toLowerCase();
    hasil = hasil.filter((b) => b.title.toLowerCase().includes(kataKunci));
  }
  if (isbn) {
    const targetIsbn = normalisasiIsbn(isbn);
    hasil = hasil.filter((b) => normalisasiIsbn(b.isbn) === targetIsbn);
  }
  if (category) {
    const targetKategori = category.trim().toLowerCase();
    hasil = hasil.filter((b) => b.category.toLowerCase().includes(targetKategori));
  }
  return hasil;
}


// ---------- handler REST ----------
async function tanganiLogin(req, res) {
  if (req.method !== 'POST') {
    res.setHeader('Allow', 'POST');
    return kirimError(res, 405, 'Endpoint /login hanya menerima method POST');
  }

  const input = await bacaBody(req);
  const lengkap = input !== null
    && typeof input === 'object'
    && !Array.isArray(input)
    && typeof input.username === 'string'
    && input.username.trim() !== ''
    && typeof input.password === 'string'
    && input.password !== '';

  if (!lengkap) {
    return kirimError(res, 400, 'Body harus memuat username dan password');
  }

  const daftarPengguna = await bacaDataPengguna();
  const pengguna = daftarPengguna.find((u) => u.username === input.username.trim());
  if (!pengguna || !passwordCocok(input.password, pengguna)) {
    return kirimError(res, 401, 'Username atau password salah');
  }

  kirimJSON(res, 200, {
    token: buatToken(pengguna),
    tokenType: 'Bearer',
    expiresIn: MASA_TOKEN
  });
}

async function tanganiBukuV1(req, res, url, alamat) {
  if (alamat.length === 1) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /v1/books (versi lama hanya baca)`);
    }

    const daftarBuku = await bacaDataBuku();
    const tersaring = saringKoleksiBuku(daftarBuku, {
      title: url.searchParams.get('title'),
      isbn: url.searchParams.get('isbn'),
      category: url.searchParams.get('category')
    });
    return kirimJSON(res, 200, tersaring.map(bentukBukuV1));
  }

  const id = Number(alamat[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
  }

  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /v1/books/:id`);
  }

  const daftarBuku = await bacaDataBuku();
  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }

  kirimJSON(res, 200, bentukBukuV1(buku));
}

async function daftarBukuV2(req, res, url) {
  const queryTitle = url.searchParams.get('title');
  const queryIsbn = url.searchParams.get('isbn');
  const queryCategory = url.searchParams.get('category');

  const [daftarBuku, serviceStatus] = await Promise.all([
    bacaDataBuku(),
    statusLayananHariIni()
  ]);

  const tersaring = saringKoleksiBuku(daftarBuku, {
    title: queryTitle,
    isbn: queryIsbn,
    category: queryCategory
  });

  const dataV2 = await Promise.all(tersaring.map((buku) => bentukBukuV2(buku)));

  const respons = {
    institution: NAMA_INSTITUSI,
    serviceStatus: serviceStatus,
    total: dataV2.length,
    data: dataV2
  };

  if (queryIsbn && dataV2.length === 0) {
    const referensi = await ambilMetadataOpenLibrary(queryIsbn);
    respons.openLibraryReference = {
      ...referensi,
      note: referensi.found
        ? 'Buku belum tersedia di rak lokal Perpusda Sulteng, menampilkan referensi dari Open Library'
        : referensi.note
    };
  }

  kirimJSON(res, 200, respons);
}

async function detailBukuV2(req, res, id) {
  const daftarBuku = await bacaDataBuku();
  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }
  kirimJSON(res, 200, await bentukBukuV2(buku));
}

async function tambahBukuV2(req, res) {
  const input = await bacaBody(req);
  const bukuBaru = await tambahDataBuku(input);
  res.setHeader('Location', `/v2/books/${bukuBaru.id}`);
  kirimJSON(res, 201, await bentukBukuV2(bukuBaru));
}

async function ubahBukuV2(req, res, id) {
  const input = await bacaBody(req);
  const bukuDiperbarui = await ubahDataBuku(id, input);
  kirimJSON(res, 200, await bentukBukuV2(bukuDiperbarui));
}

async function hapusBukuV2(req, res, id) {
  await hapusDataBuku(id);
  res.writeHead(204);
  res.end();
}

async function daftarPeminjamanV2(req, res, url, pengguna) {
  let daftar = await bacaDataPeminjaman();

  if (pengguna.role !== 'admin') {
    daftar = daftar.filter((p) => p.userId === Number(pengguna.sub));
  }

  const filterStatus = url.searchParams.get('status');
  if (filterStatus) {
    daftar = daftar.filter((p) => p.status === filterStatus);
  }

  kirimJSON(res, 200, daftar);
}

async function detailPeminjamanV2(req, res, id, pengguna) {
  const daftar = await bacaDataPeminjaman();
  const pinjam = daftar.find((p) => p.id === id);
  if (!pinjam) {
    return kirimError(res, 404, `Transaksi peminjaman dengan id ${id} tidak ditemukan`);
  }

  if (pengguna.role !== 'admin' && pinjam.userId !== Number(pengguna.sub)) {
    return kirimError(res, 403, 'Anda tidak berhak mengakses data peminjaman milik anggota lain');
  }

  kirimJSON(res, 200, pinjam);
}

async function tambahPeminjamanV2(req, res, pengguna) {
  const input = await bacaBody(req);
  const pinjamBaru = await tambahDataPeminjaman(input, pengguna);
  res.setHeader('Location', `/v2/loans/${pinjamBaru.id}`);
  kirimJSON(res, 201, pinjamBaru);
}

async function kembalikanPeminjamanV2(req, res, id) {
  const bodyOpsional = await bacaBody(req);
  const pinjamDiperbarui = await kembalikanDataPeminjaman(id, bodyOpsional);
  kirimJSON(res, 200, pinjamDiperbarui);
}

async function hapusPeminjamanV2(req, res, id) {
  await hapusDataPeminjaman(id);
  res.writeHead(204);
  res.end();
}


// ---------- router ----------
async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  const aplikasi = await periksaKunciApi(req);
  console.log(`  aplikasi: ${aplikasi.aplikasi || aplikasi.client}`);

  if (segmen[0] === 'login' && segmen.length === 1) {
    return tanganiLogin(req, res);
  }

  // Seluruh endpoint REST wajib diawali versi /v1 atau /v2
  const versi = segmen[0];
  if (versi !== 'v1' && versi !== 'v2') {
    return kirimError(res, 404, 'Alamat REST harus diawali /v1 atau /v2');
  }

  const alamat = segmen.slice(1);

  if (versi === 'v1') {
    res.setHeader('Sunset', new Date(TANGGAL_V1_BERAKHIR).toUTCString());
    if (alamat[0] === 'books' && alamat.length >= 1 && alamat.length <= 2) {
      return tanganiBukuV1(req, res, url, alamat);
    }
    return kirimError(res, 404, 'Endpoint tidak ditemukan pada versi v1. Gunakan /v2/books atau /v2/loans');
  }

  // Routing /v2/books
  if (alamat[0] === 'books' && alamat.length >= 1 && alamat.length <= 2) {
    if (alamat.length === 1) {
      if (req.method === 'GET') return daftarBukuV2(req, res, url);
      if (req.method === 'POST') {
        wajibPeran(bacaPengguna(req), ['admin']);
        return tambahBukuV2(req, res);
      }
      res.setHeader('Allow', 'GET, POST');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }

    const idBuku = Number(alamat[1]);
    if (!Number.isInteger(idBuku) || idBuku < 1) {
      return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
    }

    if (req.method === 'GET') return detailBukuV2(req, res, idBuku);
    if (req.method === 'PUT') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return ubahBukuV2(req, res, idBuku);
    }
    if (req.method === 'DELETE') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return hapusBukuV2(req, res, idBuku);
    }
    res.setHeader('Allow', 'GET, PUT, DELETE');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }

  // Routing /v2/loans
  if (alamat[0] === 'loans' && alamat.length >= 1 && alamat.length <= 2) {
    if (alamat.length === 1) {
      if (req.method === 'GET') {
        const pengguna = wajibPeran(bacaPengguna(req), ['admin', 'member']);
        return daftarPeminjamanV2(req, res, url, pengguna);
      }
      if (req.method === 'POST') {
        const pengguna = wajibPeran(bacaPengguna(req), ['admin', 'member']);
        return tambahPeminjamanV2(req, res, pengguna);
      }
      res.setHeader('Allow', 'GET, POST');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }

    const idPinjam = Number(alamat[1]);
    if (!Number.isInteger(idPinjam) || idPinjam < 1) {
      return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
    }

    if (req.method === 'GET') {
      const pengguna = wajibPeran(bacaPengguna(req), ['admin', 'member']);
      return detailPeminjamanV2(req, res, idPinjam, pengguna);
    }
    if (req.method === 'PUT') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return kembalikanPeminjamanV2(req, res, idPinjam);
    }
    if (req.method === 'DELETE') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return hapusPeminjamanV2(req, res, idPinjam);
    }
    res.setHeader('Allow', 'GET, PUT, DELETE');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }

  return kirimError(res, 404, 'Endpoint tidak ditemukan');
}


// ---------- server ----------
const server = http.createServer(async (req, res) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
  try {
    await router(req, res);
  } catch (err) {
    if (err.statusCode) {
      return kirimError(res, err.statusCode, err.message);
    }
    console.error(err);
    kirimError(res, 500, 'Terjadi kesalahan pada server');
  }
});

server.listen(PORT, () => {
  console.log(`Server berjalan di http://localhost:${PORT}`);
});
```

### Langkah 3 — Perintah Git Commit & Merge Bagus (Tahap 3)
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

# TAHAP 4 — GraphQL & Client Console (4. Andhin)

**Branch:** `feat/graphql-client-konsol`
Pada tahap ini **Andhin** memasang `graphql@16`, memperbarui `package.json`, menyisipkan endpoint `POST /graphql` ke dalam `server.js`, dan membuat file baru `client-konsol.js`.

### Langkah 1 — Tarik Update `main`, Buat Branch, & Install `graphql@16`
```bash
git clone https://github.com/mohakbarnusantara/project-base-2-api-kelompok-4.git
cd project-base-2-api-kelompok-4
git checkout main
git pull origin main
git switch -c feat/graphql-client-konsol
npm install graphql@16
```

### Langkah 2 — Ganti Seluruh Isi `package.json`
Buka `package.json`, hapus seluruh isinya, lalu gantikan dengan kode berikut:
```json
{
  "name": "projek-api-kelompok-4",
  "version": "2.0.0",
  "description": "API Layanan Katalog & Peminjaman Buku — Dinas Perpustakaan dan Kearsipan Provinsi Sulawesi Tengah (Perpusda Sulteng)",
  "main": "server.js",
  "scripts": {
    "start": "node --env-file=.env server.js",
    "dev": "node --watch --env-file=.env server.js",
    "client": "node client-konsol.js"
  },
  "keywords": [
    "perpusda-sulteng",
    "rest-api",
    "graphql",
    "openapi",
    "nodejs"
  ],
  "author": "Kelompok 4 - Rekayasa API Universitas Tadulako",
  "license": "ISC",
  "dependencies": {
    "graphql": "^16.15.0"
  }
}
```

### Langkah 3 — Perubahan pada `server.js` oleh Andhin (3 Titik Jelas)

#### Titik 1: Tambahkan Pemanggilan Module `graphql` di Baris ke-5 `server.js`
* **Cari** 4 baris paling atas `server.js`:
  ```javascript
  const http = require('http');
  const fs = require('fs/promises');
  const path = require('path');
  const crypto = require('crypto');
  ```
* **Tambahkan** 1 baris baru tepat di bawah `const crypto = require('crypto');` sehingga menjadi:
  ```javascript
  const http = require('http');
  const fs = require('fs/promises');
  const path = require('path');
  const crypto = require('crypto');
  const { buildSchema, graphql } = require('graphql');
  ```

#### Titik 2: Sisipkan Schema, Fungsi Pelengkap, Resolver, & Handler GraphQL
* **Cari** baris komentar `// ---------- router ----------`.
* **Tempelkan** seluruh kode GraphQL berikut **TEPAT DI ATAS** baris `// ---------- router ----------` (yakni tepat di bawah fungsi `hapusPeminjamanV2`):
```javascript
// ---------- graphql: schema ----------
const schema = buildSchema(`
  type Inventory {
    shelf: String!
    totalStock: Int!
    availableStock: Int!
  }

  type ExternalMetadata {
    source: String
    found: Boolean
    isbn: String
    title: String
    authors: [String]
    publisher: String
    publishDate: String
    numberOfPages: Int
    infoUrl: String
    note: String
  }

  type Book {
    id: ID!
    isbn: String!
    title: String!
    author: String!
    category: String!
    shelf: String!
    totalStock: Int!
    availableStock: Int!
    inventory: Inventory!
    loans: [Loan]
    externalMetadata: ExternalMetadata
  }

  type Loan {
    id: ID!
    bookId: Int!
    userId: Int!
    borrowerName: String!
    borrowDate: String!
    dueDate: String!
    returnDate: String
    holidayAdjusted: Boolean!
    holidayNote: String
    status: String!
    book: Book
  }

  type Query {
    books(title: String, isbn: String, category: String): [Book]
    book(id: ID!): Book
    loans: [Loan]
  }

  type Mutation {
    createLoan(bookId: ID!): Loan
    addBook(
      isbn: String!
      title: String
      author: String
      category: String!
      shelf: String!
      totalStock: Int!
    ): Book
  }
`);

// ---------- graphql: fungsi pelengkap (related data) ----------
function saringPeminjamanUntukPengguna(daftarPeminjaman, pengguna) {
  if (pengguna.role === 'admin') {
    return daftarPeminjaman;
  }
  return daftarPeminjaman.filter((p) => p.userId === Number(pengguna.sub));
}

function lengkapiPeminjaman(pinjam) {
  return {
    ...pinjam,
    book: async () => {
      console.log(`  resolver Loan.book dijalankan untuk bookId: ${pinjam.bookId}`);
      const daftarBuku = await bacaDataBuku();
      const buku = daftarBuku.find((b) => b.id === pinjam.bookId);
      return buku ? lengkapiBuku(buku) : null;
    }
  };
}

function lengkapiBuku(buku) {
  return {
    ...buku,
    inventory: {
      shelf: buku.shelf,
      totalStock: buku.totalStock,
      availableStock: buku.availableStock
    },
    loans: async (_args, context) => {
      const pengguna = wajibPeran(context.pengguna, ['admin', 'member']);
      console.log(`  resolver Book.loans dijalankan untuk buku: ${buku.title}`);
      const daftarPeminjaman = await bacaDataPeminjaman();
      const milikBuku = daftarPeminjaman.filter((p) => p.bookId === buku.id);
      return saringPeminjamanUntukPengguna(milikBuku, pengguna).map(lengkapiPeminjaman);
    },
    externalMetadata: async () => {
      console.log(`  resolver Book.externalMetadata dijalankan untuk ISBN: ${buku.isbn}`);
      return ambilMetadataOpenLibrary(buku.isbn);
    }
  };
}

// ---------- graphql: resolver ----------
const resolver = {};

resolver.books = async (args) => {
  const daftarBuku = await bacaDataBuku();
  const tersaring = saringKoleksiBuku(daftarBuku, {
    title: args.title,
    isbn: args.isbn,
    category: args.category
  });
  return tersaring.map(lengkapiBuku);
};

resolver.book = async (args) => {
  const daftarBuku = await bacaDataBuku();
  const buku = daftarBuku.find((b) => b.id === Number(args.id));
  if (!buku) {
    throw new Error(`Buku dengan id ${args.id} tidak ditemukan`);
  }
  return lengkapiBuku(buku);
};

resolver.loans = async (_args, context) => {
  const pengguna = wajibPeran(context.pengguna, ['admin', 'member']);
  const daftarPeminjaman = await bacaDataPeminjaman();
  return saringPeminjamanUntukPengguna(daftarPeminjaman, pengguna).map(lengkapiPeminjaman);
};

resolver.createLoan = async (args, context) => {
  const pengguna = wajibPeran(context.pengguna, ['admin', 'member']);
  const pinjamBaru = await tambahDataPeminjaman({ bookId: Number(args.bookId) }, pengguna);
  return lengkapiPeminjaman(pinjamBaru);
};

resolver.addBook = async (args, context) => {
  wajibPeran(context.pengguna, ['admin']);
  const bukuBaru = await tambahDataBuku(args);
  return lengkapiBuku(bukuBaru);
};

// ---------- graphql: handler ----------
async function tanganiGraphQL(req, res) {
  if (req.method !== 'POST') {
    res.setHeader('Allow', 'POST');
    return kirimError(res, 405, 'Endpoint /graphql hanya menerima method POST');
  }

  const pengguna = bacaPengguna(req);
  const body = await bacaBody(req);
  if (body === null || typeof body !== 'object' || typeof body.query !== 'string') {
    return kirimError(res, 400, 'Body harus berupa JSON yang memiliki field query');
  }

  const hasil = await graphql({
    schema: schema,
    source: body.query,
    rootValue: resolver,
    contextValue: { pengguna: pengguna },
    variableValues: body.variables,
    operationName: body.operationName
  });

  kirimJSON(res, 200, hasil);
}

```

#### Titik 3: Daftarkan Route `/graphql` di dalam Fungsi `router`
* **Cari** bagian awal fungsi `router(req, res)`:
  ```javascript
    if (segmen[0] === 'login' && segmen.length === 1) {
      return tanganiLogin(req, res);
    }

    // Seluruh endpoint REST wajib diawali versi /v1 atau /v2
  ```
* **Sisipkan** 3 baris `if` untuk `graphql` tepat di bawah blok `if (segmen[0] === 'login'...)` sehingga menjadi:
  ```javascript
    if (segmen[0] === 'login' && segmen.length === 1) {
      return tanganiLogin(req, res);
    }

    if (segmen[0] === 'graphql' && segmen.length === 1) {
      return tanganiGraphQL(req, res);
    }

    // Seluruh endpoint REST wajib diawali versi /v1 atau /v2
  ```

### (Alternatif Anti-Bingung Andhin) Kode Utuh `server.js` Hasil Akhir Tahap 4 (Final)
Atau langsung salin dan ganti seluruh isi `server.js` dengan kode utuh final berikut:

```javascript
const http = require('http');
const fs = require('fs/promises');
const path = require('path');
const crypto = require('crypto');
const { buildSchema, graphql } = require('graphql');

// ---------- konfigurasi & konstanta ----------
const PORT = Number(process.env.PORT) || 3000;
const RAHASIA_TOKEN = process.env.RAHASIA_TOKEN;
const MASA_TOKEN = 3600;
const TANGGAL_V1_BERAKHIR = '2027-06-30T00:00:00Z';
const NAMA_INSTITUSI = 'Dinas Perpustakaan dan Kearsipan Provinsi Sulawesi Tengah';

if (!RAHASIA_TOKEN) {
  console.error('RAHASIA_TOKEN belum diatur. Jalankan: node --watch --env-file=.env server.js');
  process.exit(1);
}

const FILE_BUKU = path.join(__dirname, 'data', 'buku.json');
const FILE_PEMINJAMAN = path.join(__dirname, 'data', 'peminjaman.json');
const FILE_PENGGUNA = path.join(__dirname, 'data', 'pengguna.json');
const FILE_KUNCI_API = path.join(__dirname, 'data', 'kunci-api.json');

console.log('==============================================================');
console.log('API Layanan Katalog & Peminjaman Buku — Perpusda Sulteng');
console.log('Kelompok 4 — Mata Kuliah Rekayasa API (F09252013)');
console.log('==============================================================');

// ---------- helper respons ----------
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

// ---------- helper data ----------
async function bacaJsonArrayAman(lokasiFile, namaFileLog) {
  try {
    const isi = (await fs.readFile(lokasiFile, 'utf8')).trim();
    if (isi === '') {
      return [];
    }
    const data = JSON.parse(isi);
    return Array.isArray(data) ? data : [];
  } catch (err) {
    if (err.code === 'ENOENT') {
      console.warn(`  [peringatan] File ${namaFileLog} belum tersedia di folder data/`);
      return [];
    }
    throw err;
  }
}

async function bacaDataBuku() {
  return bacaJsonArrayAman(FILE_BUKU, 'buku.json');
}

async function simpanDataBuku(data) {
  await fs.writeFile(FILE_BUKU, JSON.stringify(data, null, 2));
}

async function bacaDataPeminjaman() {
  return bacaJsonArrayAman(FILE_PEMINJAMAN, 'peminjaman.json');
}

async function simpanDataPeminjaman(data) {
  await fs.writeFile(FILE_PEMINJAMAN, JSON.stringify(data, null, 2));
}

async function bacaDataPengguna() {
  return bacaJsonArrayAman(FILE_PENGGUNA, 'pengguna.json');
}

async function bacaDataKunciApi() {
  return bacaJsonArrayAman(FILE_KUNCI_API, 'kunci-api.json');
}

// ---------- helper request & waktu ----------
function buatError(statusCode, pesan) {
  const err = new Error(pesan);
  err.statusCode = statusCode;
  return err;
}

function bacaBody(req) {
  return new Promise((resolve, reject) => {
    let body = '';
    req.on('data', (chunk) => {
      body += chunk;
    });
    req.on('end', () => {
      if (body.trim() === '') return resolve(null);
      try {
        resolve(JSON.parse(body));
      } catch (err) {
        reject(buatError(400, 'Body request bukan JSON yang valid'));
      }
    });
    req.on('error', reject);
  });
}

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

// ---------- keamanan (Lapis 1: API Key, Lapis 2: JWT, Lapis 3: Role) ----------
async function periksaKunciApi(req) {
  const kunci = req.headers['x-api-key'];
  if (!kunci) {
    throw buatError(401, 'API key tidak disertakan. Kirim melalui header x-api-key');
  }

  const daftarKunci = await bacaDataKunciApi();
  const pemilik = daftarKunci.find((k) => (k.kunci || k.key) === kunci);
  if (!pemilik) {
    throw buatError(401, 'API key tidak dikenal');
  }
  return pemilik;
}

function bandingkanAman(a, b) {
  const x = Buffer.from(String(a));
  const y = Buffer.from(String(b));
  return x.length === y.length && crypto.timingSafeEqual(x, y);
}

function passwordCocok(password, pengguna) {
  const hash = crypto.scryptSync(password, pengguna.salt, 32).toString('hex');
  return bandingkanAman(hash, pengguna.passwordHash);
}

function keBase64Url(data) {
  return Buffer.from(JSON.stringify(data)).toString('base64url');
}

function tandaTangan(teks) {
  return crypto.createHmac('sha256', RAHASIA_TOKEN).update(teks).digest('base64url');
}

function buatToken(pengguna) {
  const header = keBase64Url({ alg: 'HS256', typ: 'JWT' });
  const payload = keBase64Url({
    sub: String(pengguna.id),
    username: pengguna.username,
    fullName: pengguna.fullName || pengguna.username,
    role: pengguna.role,
    exp: Math.floor(Date.now() / 1000) + MASA_TOKEN
  });
  const ttd = tandaTangan(`${header}.${payload}`);
  return `${header}.${payload}.${ttd}`;
}

function bacaToken(token) {
  const bagian = token.split('.');
  if (bagian.length !== 3 || bagian.some((b) => b === '')) {
    throw buatError(401, 'Format token tidak valid');
  }

  const [header, payload, ttd] = bagian;
  if (!bandingkanAman(ttd, tandaTangan(`${header}.${payload}`))) {
    throw buatError(401, 'Tanda tangan token tidak cocok');
  }

  let isi;
  try {
    isi = JSON.parse(Buffer.from(payload, 'base64url').toString('utf8'));
  } catch (err) {
    throw buatError(401, 'Format payload token tidak valid');
  }

  if (typeof isi.exp !== 'number' || isi.exp < Math.floor(Date.now() / 1000)) {
    throw buatError(401, 'Token sudah kedaluwarsa, silakan login kembali');
  }
  return isi;
}

function bacaPengguna(req) {
  const nilai = req.headers['authorization'];
  if (!nilai) {
    return null;
  }
  if (!nilai.startsWith('Bearer ')) {
    throw buatError(401, 'Format header Authorization harus berupa Bearer <token>');
  }
  const token = nilai.slice(7).trim();
  if (!token) {
    throw buatError(401, 'Token Bearer tidak boleh kosong');
  }
  return bacaToken(token);
}

function wajibLogin(pengguna) {
  if (!pengguna) {
    throw buatError(401, 'Anda belum login. Kirim token melalui header Authorization');
  }
  return pengguna;
}

function wajibPeran(pengguna, daftarPeranDiizinkan) {
  wajibLogin(pengguna);
  if (!daftarPeranDiizinkan.includes(pengguna.role)) {
    throw buatError(403, `Role ${pengguna.role} tidak berhak melakukan tindakan ini`);
  }
  return pengguna;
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
    console.warn(`  [fallback Open Library] Network/timeout error: ${err.message}`);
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
      note: `Fallback aktif: Open Library tidak dapat dihubungi (${err.message}). Menampilkan data katalog lokal Perpusda Sulteng`
    };
  }

  if (!res.ok) {
    console.warn(`  [fallback Open Library] HTTP error status ${res.status}`);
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
      note: `Fallback aktif: Open Library menjawab dengan status ${res.status}. Menampilkan data katalog lokal Perpusda Sulteng`
    };
  }

  let data;
  try {
    data = await res.json();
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
      note: 'Fallback aktif: respons Open Library bukan JSON yang valid'
    };
  }

  const kunci = `ISBN:${isbnBersih}`;
  const info = data && data[kunci] ? data[kunci] : null;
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
      note: 'ISBN belum terdaftar pada katalog publik Open Library (menggunakan metadata lokal Perpusda Sulteng)'
    };
  }

  const daftarPenulis = Array.isArray(info.authors)
    ? info.authors.map((a) => a.name).filter(Boolean)
    : [];
  const penerbit = Array.isArray(info.publishers) && info.publishers.length > 0
    ? info.publishers.map((p) => p.name).filter(Boolean).join(', ')
    : null;

  return {
    source: 'Open Library',
    found: true,
    isbn: isbnBersih,
    title: info.title || null,
    authors: daftarPenulis,
    publisher: penerbit,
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
    console.warn(`  [fallback Nager.Date] Network/timeout error: ${err.message}`);
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: `Nager.Date tidak dapat dihubungi (${err.message})`
    };
  }

  if (!res.ok) {
    console.warn(`  [fallback Nager.Date] HTTP error status ${res.status}`);
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: `Nager.Date menjawab dengan status ${res.status}`
    };
  }

  try {
    const daftarLibur = await res.json();
    return {
      berhasil: true,
      daftarLibur: Array.isArray(daftarLibur) ? daftarLibur : [],
      catatanError: null
    };
  } catch (err) {
    return {
      berhasil: false,
      daftarLibur: [],
      catatanError: 'Respons Nager.Date bukan JSON yang valid'
    };
  }
}

async function statusLayananHariIni() {
  const tanggal = tanggalHariIniWita();
  const [tahun, bulan, hari] = tanggal.split('-').map(Number);
  const objekTanggal = new Date(Date.UTC(tahun, bulan - 1, hari));
  const hariMinggu = objekTanggal.getUTCDay() === 0;

  const hasilNager = await cekHariLiburNager(tahun);
  const liburHariIni = hasilNager.daftarLibur.find((h) => h.date === tanggal) || null;
  const hariLiburNasional = Boolean(liburHariIni);
  const buka = !hariMinggu && !hariLiburNasional;

  let catatan;
  if (!hasilNager.berhasil) {
    catatan = hariMinggu
      ? `Tutup layanan rutin hari Minggu (Fallback lokal aktif: ${hasilNager.catatanError})`
      : `Buka layanan berdasarkan jadwal lokal Senin-Sabtu (Fallback aktif: ${hasilNager.catatanError})`;
  } else if (hariLiburNasional) {
    catatan = `Tutup layanan karena Libur Nasional: ${liburHariIni.localName} (${liburHariIni.name})`;
  } else if (hariMinggu) {
    catatan = 'Tutup layanan rutin hari Minggu';
  } else {
    catatan = 'Buka layanan normal Perpusda Sulteng (08.00 - 16.00 WITA)';
  }

  return {
    date: tanggal,
    timezone: 'Asia/Makassar (WITA)',
    isOpen: buka,
    isSunday: hariMinggu,
    isNationalHoliday: hariLiburNasional,
    holidayName: liburHariIni ? liburHariIni.localName : null,
    source: hasilNager.berhasil ? 'Nager.Date Public Holiday API' : 'Fallback Kalender Lokal',
    note: catatan
  };
}

async function hitungJatuhTempoKerja(tanggalPinjam) {
  const [tahunAwal, bulanAwal, hariAwal] = tanggalPinjam.split('-').map(Number);
  const kandidat = new Date(Date.UTC(tahunAwal, bulanAwal - 1, hariAwal));
  kandidat.setUTCDate(kandidat.getUTCDate() + 7);

  const petaLiburTahun = new Map();
  let adaFallbackNager = false;
  let alasanFallback = '';

  async function ambilLiburTahun(thn) {
    if (!petaLiburTahun.has(thn)) {
      const hasil = await cekHariLiburNager(thn);
      if (!hasil.berhasil) {
        adaFallbackNager = true;
        alasanFallback = hasil.catatanError;
      }
      petaLiburTahun.set(thn, hasil.daftarLibur);
    }
    return petaLiburTahun.get(thn);
  }

  const alasanGeser = [];
  let batasIterasi = 30;

  while (batasIterasi > 0) {
    batasIterasi--;
    const tglStr = formatTanggalUtc(kandidat);
    const daftarLibur = await ambilLiburTahun(kandidat.getUTCFullYear());
    const libur = daftarLibur.find((h) => h.date === tglStr);
    const adalahMinggu = kandidat.getUTCDay() === 0;

    if (libur) {
      alasanGeser.push(`${tglStr} (${libur.localName})`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }

    if (adalahMinggu) {
      alasanGeser.push(`${tglStr} (Hari Minggu)`);
      kandidat.setUTCDate(kandidat.getUTCDate() + 1);
      continue;
    }

    break;
  }

  const dueDate = formatTanggalUtc(kandidat);
  const holidayAdjusted = alasanGeser.length > 0;

  let holidayNote;
  if (holidayAdjusted && adaFallbackNager) {
    holidayNote = `Jatuh tempo digeser melewati ${alasanGeser.join(', ')} (Fallback lokal aktif: ${alasanFallback})`;
  } else if (holidayAdjusted) {
    holidayNote = `Jatuh tempo digeser otomatis karena melewati: ${alasanGeser.join(', ')}`;
  } else if (adaFallbackNager) {
    holidayNote = `Jatuh tempo dihitung dengan kalender lokal tanpa hari Minggu (Fallback aktif: ${alasanFallback})`;
  } else {
    holidayNote = 'Jatuh tempo jatuh pada hari layanan Perpusda Sulteng';
  }

  return {
    dueDate,
    holidayAdjusted,
    holidayNote
  };
}

// ---------- penerjemah bentuk versi (/v1 vs /v2) ----------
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

async function bentukBukuV2(buku) {
  const externalMetadata = await ambilMetadataOpenLibrary(buku.isbn);
  return {
    id: buku.id,
    isbn: buku.isbn,
    title: buku.title,
    author: buku.author,
    category: buku.category,
    inventory: {
      shelf: buku.shelf,
      totalStock: buku.totalStock,
      availableStock: buku.availableStock
    },
    externalMetadata: externalMetadata
  };
}

// ---------- logika bisnis buku ----------
async function siapkanDataBukuBersih(input, bukuLama = null) {
  if (input === null || typeof input !== 'object' || Array.isArray(input)) {
    throw buatError(400, 'Body data buku harus berupa object JSON');
  }

  const objekInventory = input.inventory && typeof input.inventory === 'object' && !Array.isArray(input.inventory)
    ? input.inventory
    : null;

  const isbnMentah = typeof input.isbn === 'string' ? input.isbn.trim() : '';
  const kategoriMentah = typeof input.category === 'string' ? input.category.trim() : '';
  const rakMentah = objekInventory && typeof objekInventory.shelf === 'string'
    ? objekInventory.shelf.trim()
    : (typeof input.shelf === 'string' ? input.shelf.trim() : '');

  const totalStokMentah = objekInventory && objekInventory.totalStock !== undefined
    ? Number(objekInventory.totalStock)
    : Number(input.totalStock);

  const kurang = [];
  if (!isbnMentah) kurang.push('isbn');
  if (!kategoriMentah) kurang.push('category');
  if (!rakMentah) kurang.push('shelf');
  if (kurang.length > 0) {
    throw buatError(400, `Field wajib belum diisi: ${kurang.join(', ')}`);
  }

  const isbnBersih = normalisasiIsbn(isbnMentah);
  if (!/^[0-9]{9}[0-9X]$|^[0-9]{13}$/.test(isbnBersih)) {
    throw buatError(400, 'Format isbn tidak valid (gunakan ISBN-10 atau ISBN-13)');
  }

  if (!Number.isInteger(totalStokMentah) || totalStokMentah < 1) {
    throw buatError(400, 'totalStock harus berupa bilangan bulat positif minimal 1');
  }

  const judulManual = typeof input.title === 'string' ? input.title.trim() : '';
  const penulisManual = typeof input.author === 'string' ? input.author.trim() : '';

  let judulAkhir = judulManual;
  let penulisAkhir = penulisManual;

  if (!judulAkhir || !penulisAkhir) {
    const metadata = await ambilMetadataOpenLibrary(isbnBersih);
    if (!judulAkhir && metadata.found && metadata.title) {
      judulAkhir = metadata.title.trim();
    }
    if (!penulisAkhir && metadata.found && metadata.authors.length > 0) {
      penulisAkhir = metadata.authors.join(', ');
    }
  }

  if (!judulAkhir) {
    throw buatError(400, 'Judul buku (title) tidak ditemukan di Open Library dan wajib diisi secara manual');
  }
  if (!penulisAkhir) {
    penulisAkhir = bukuLama ? bukuLama.author : 'Penulis Tidak Diketahui';
  }

  const adaAvailableInput = (objekInventory && objekInventory.availableStock !== undefined)
    || input.availableStock !== undefined;

  let availableStockAkhir;
  if (adaAvailableInput) {
    availableStockAkhir = objekInventory && objekInventory.availableStock !== undefined
      ? Number(objekInventory.availableStock)
      : Number(input.availableStock);

    if (!Number.isInteger(availableStockAkhir) || availableStockAkhir < 0 || availableStockAkhir > totalStokMentah) {
      throw buatError(400, 'availableStock harus berupa bilangan bulat antara 0 hingga totalStock');
    }
  } else if (bukuLama) {
    const sedangDipinjam = Math.max(0, bukuLama.totalStock - bukuLama.availableStock);
    if (totalStokMentah < sedangDipinjam) {
      throw buatError(400, `totalStock tidak boleh lebih kecil dari jumlah buku yang sedang dipinjam (${sedangDipinjam})`);
    }
    availableStockAkhir = totalStokMentah - sedangDipinjam;
  } else {
    availableStockAkhir = totalStokMentah;
  }

  return {
    isbn: isbnBersih,
    title: judulAkhir,
    author: penulisAkhir,
    category: kategoriMentah,
    shelf: rakMentah,
    totalStock: totalStokMentah,
    availableStock: availableStockAkhir
  };
}

async function tambahDataBuku(input) {
  const bersih = await siapkanDataBukuBersih(input, null);
  const daftarBuku = await bacaDataBuku();
  const idBaru = daftarBuku.length === 0 ? 1 : Math.max(...daftarBuku.map((b) => b.id)) + 1;
  const bukuBaru = { id: idBaru, ...bersih };

  daftarBuku.push(bukuBaru);
  await simpanDataBuku(daftarBuku);
  return bukuBaru;
}

async function ubahDataBuku(id, input) {
  const daftarBuku = await bacaDataBuku();
  const index = daftarBuku.findIndex((b) => b.id === id);
  if (index === -1) {
    throw buatError(404, `Buku dengan id ${id} tidak ditemukan`);
  }

  const bersih = await siapkanDataBukuBersih(input, daftarBuku[index]);
  daftarBuku[index] = { id: id, ...bersih };
  await simpanDataBuku(daftarBuku);
  return daftarBuku[index];
}

async function hapusDataBuku(id) {
  const daftarBuku = await bacaDataBuku();
  const index = daftarBuku.findIndex((b) => b.id === id);
  if (index === -1) {
    throw buatError(404, `Buku dengan id ${id} tidak ditemukan`);
  }

  const daftarPeminjaman = await bacaDataPeminjaman();
  const masihDipinjam = daftarPeminjaman.some((p) => p.bookId === id && p.status === 'borrowed');
  if (masihDipinjam) {
    throw buatError(400, `Buku dengan id ${id} tidak dapat dihapus karena masih berstatus dipinjam`);
  }

  daftarBuku.splice(index, 1);
  await simpanDataBuku(daftarBuku);
}

// ---------- logika bisnis peminjaman ----------
async function tambahDataPeminjaman(input, pengguna) {
  if (input === null || typeof input !== 'object' || Array.isArray(input)) {
    throw buatError(400, 'Body peminjaman harus berupa object JSON yang memuat bookId');
  }

  const bookId = Number(input.bookId);
  if (!Number.isInteger(bookId) || bookId < 1) {
    throw buatError(400, 'bookId harus berupa bilangan bulat positif');
  }

  const daftarBuku = await bacaDataBuku();
  const indexBuku = daftarBuku.findIndex((b) => b.id === bookId);
  if (indexBuku === -1) {
    throw buatError(404, `Buku dengan id ${bookId} tidak ditemukan`);
  }

  const buku = daftarBuku[indexBuku];
  if (buku.availableStock < 1) {
    throw buatError(400, `Stok buku "${buku.title}" sedang habis (availableStock: 0)`);
  }

  const borrowDate = tanggalHariIniWita();
  const infoJatuhTempo = await hitungJatuhTempoKerja(borrowDate);

  daftarBuku[indexBuku] = {
    ...buku,
    availableStock: buku.availableStock - 1
  };
  await simpanDataBuku(daftarBuku);

  const daftarPeminjaman = await bacaDataPeminjaman();
  const idBaru = daftarPeminjaman.length === 0 ? 1 : Math.max(...daftarPeminjaman.map((p) => p.id)) + 1;

  const peminjamanBaru = {
    id: idBaru,
    bookId: buku.id,
    userId: Number(pengguna.sub),
    borrowerName: pengguna.fullName || pengguna.username,
    borrowDate: borrowDate,
    dueDate: infoJatuhTempo.dueDate,
    holidayAdjusted: infoJatuhTempo.holidayAdjusted,
    holidayNote: infoJatuhTempo.holidayNote,
    status: 'borrowed'
  };

  daftarPeminjaman.push(peminjamanBaru);
  await simpanDataPeminjaman(daftarPeminjaman);
  return peminjamanBaru;
}

async function kembalikanDataPeminjaman(id, bodyOpsional) {
  if (bodyOpsional !== null && (typeof bodyOpsional !== 'object' || Array.isArray(bodyOpsional))) {
    throw buatError(400, 'Body pengembalian harus berupa object JSON');
  }

  const daftarPeminjaman = await bacaDataPeminjaman();
  const indexPinjam = daftarPeminjaman.findIndex((p) => p.id === id);
  if (indexPinjam === -1) {
    throw buatError(404, `Transaksi peminjaman dengan id ${id} tidak ditemukan`);
  }

  const pinjam = daftarPeminjaman[indexPinjam];
  if (pinjam.status === 'returned') {
    throw buatError(400, `Transaksi peminjaman dengan id ${id} sudah berstatus returned`);
  }

  const returnDate = bodyOpsional && typeof bodyOpsional.returnDate === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(bodyOpsional.returnDate)
    ? bodyOpsional.returnDate
    : tanggalHariIniWita();

  const daftarBuku = await bacaDataBuku();
  const indexBuku = daftarBuku.findIndex((b) => b.id === pinjam.bookId);
  if (indexBuku !== -1) {
    const buku = daftarBuku[indexBuku];
    daftarBuku[indexBuku] = {
      ...buku,
      availableStock: Math.min(buku.totalStock, buku.availableStock + 1)
    };
    await simpanDataBuku(daftarBuku);
  }

  daftarPeminjaman[indexPinjam] = {
    ...pinjam,
    returnDate: returnDate,
    status: 'returned'
  };
  await simpanDataPeminjaman(daftarPeminjaman);
  return daftarPeminjaman[indexPinjam];
}

async function hapusDataPeminjaman(id) {
  const daftarPeminjaman = await bacaDataPeminjaman();
  const indexPinjam = daftarPeminjaman.findIndex((p) => p.id === id);
  if (indexPinjam === -1) {
    throw buatError(404, `Transaksi peminjaman dengan id ${id} tidak ditemukan`);
  }

  const pinjam = daftarPeminjaman[indexPinjam];
  if (pinjam.status === 'borrowed') {
    const daftarBuku = await bacaDataBuku();
    const indexBuku = daftarBuku.findIndex((b) => b.id === pinjam.bookId);
    if (indexBuku !== -1) {
      const buku = daftarBuku[indexBuku];
      daftarBuku[indexBuku] = {
        ...buku,
        availableStock: Math.min(buku.totalStock, buku.availableStock + 1)
      };
      await simpanDataBuku(daftarBuku);
    }
  }

  daftarPeminjaman.splice(indexPinjam, 1);
  await simpanDataPeminjaman(daftarPeminjaman);
}

function saringKoleksiBuku(daftarBuku, { title, isbn, category }) {
  let hasil = daftarBuku;
  if (title) {
    const kataKunci = title.trim().toLowerCase();
    hasil = hasil.filter((b) => b.title.toLowerCase().includes(kataKunci));
  }
  if (isbn) {
    const targetIsbn = normalisasiIsbn(isbn);
    hasil = hasil.filter((b) => normalisasiIsbn(b.isbn) === targetIsbn);
  }
  if (category) {
    const targetKategori = category.trim().toLowerCase();
    hasil = hasil.filter((b) => b.category.toLowerCase().includes(targetKategori));
  }
  return hasil;
}

// ---------- handler REST ----------
async function tanganiLogin(req, res) {
  if (req.method !== 'POST') {
    res.setHeader('Allow', 'POST');
    return kirimError(res, 405, 'Endpoint /login hanya menerima method POST');
  }

  const input = await bacaBody(req);
  const lengkap = input !== null
    && typeof input === 'object'
    && !Array.isArray(input)
    && typeof input.username === 'string'
    && input.username.trim() !== ''
    && typeof input.password === 'string'
    && input.password !== '';

  if (!lengkap) {
    return kirimError(res, 400, 'Body harus memuat username dan password');
  }

  const daftarPengguna = await bacaDataPengguna();
  const pengguna = daftarPengguna.find((u) => u.username === input.username.trim());
  if (!pengguna || !passwordCocok(input.password, pengguna)) {
    return kirimError(res, 401, 'Username atau password salah');
  }

  kirimJSON(res, 200, {
    token: buatToken(pengguna),
    tokenType: 'Bearer',
    expiresIn: MASA_TOKEN
  });
}

async function tanganiBukuV1(req, res, url, alamat) {
  if (alamat.length === 1) {
    if (req.method !== 'GET') {
      res.setHeader('Allow', 'GET');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /v1/books (versi lama hanya baca)`);
    }

    const daftarBuku = await bacaDataBuku();
    const tersaring = saringKoleksiBuku(daftarBuku, {
      title: url.searchParams.get('title'),
      isbn: url.searchParams.get('isbn'),
      category: url.searchParams.get('category')
    });
    return kirimJSON(res, 200, tersaring.map(bentukBukuV1));
  }

  const id = Number(alamat[1]);
  if (!Number.isInteger(id) || id < 1) {
    return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
  }

  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint /v1/books/:id`);
  }

  const daftarBuku = await bacaDataBuku();
  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }

  kirimJSON(res, 200, bentukBukuV1(buku));
}

async function daftarBukuV2(req, res, url) {
  const queryTitle = url.searchParams.get('title');
  const queryIsbn = url.searchParams.get('isbn');
  const queryCategory = url.searchParams.get('category');

  const [daftarBuku, serviceStatus] = await Promise.all([
    bacaDataBuku(),
    statusLayananHariIni()
  ]);

  const tersaring = saringKoleksiBuku(daftarBuku, {
    title: queryTitle,
    isbn: queryIsbn,
    category: queryCategory
  });

  const dataV2 = await Promise.all(tersaring.map((buku) => bentukBukuV2(buku)));

  const respons = {
    institution: NAMA_INSTITUSI,
    serviceStatus: serviceStatus,
    total: dataV2.length,
    data: dataV2
  };

  if (queryIsbn && dataV2.length === 0) {
    const referensi = await ambilMetadataOpenLibrary(queryIsbn);
    respons.openLibraryReference = {
      ...referensi,
      note: referensi.found
        ? 'Buku belum tersedia di rak lokal Perpusda Sulteng, menampilkan referensi dari Open Library'
        : referensi.note
    };
  }

  kirimJSON(res, 200, respons);
}

async function detailBukuV2(req, res, id) {
  const daftarBuku = await bacaDataBuku();
  const buku = daftarBuku.find((b) => b.id === id);
  if (!buku) {
    return kirimError(res, 404, `Buku dengan id ${id} tidak ditemukan`);
  }
  kirimJSON(res, 200, await bentukBukuV2(buku));
}

async function tambahBukuV2(req, res) {
  const input = await bacaBody(req);
  const bukuBaru = await tambahDataBuku(input);
  res.setHeader('Location', `/v2/books/${bukuBaru.id}`);
  kirimJSON(res, 201, await bentukBukuV2(bukuBaru));
}

async function ubahBukuV2(req, res, id) {
  const input = await bacaBody(req);
  const bukuDiperbarui = await ubahDataBuku(id, input);
  kirimJSON(res, 200, await bentukBukuV2(bukuDiperbarui));
}

async function hapusBukuV2(req, res, id) {
  await hapusDataBuku(id);
  res.writeHead(204);
  res.end();
}

async function daftarPeminjamanV2(req, res, url, pengguna) {
  let daftar = await bacaDataPeminjaman();

  if (pengguna.role !== 'admin') {
    daftar = daftar.filter((p) => p.userId === Number(pengguna.sub));
  }

  const filterStatus = url.searchParams.get('status');
  if (filterStatus) {
    daftar = daftar.filter((p) => p.status === filterStatus);
  }

  kirimJSON(res, 200, daftar);
}

async function detailPeminjamanV2(req, res, id, pengguna) {
  const daftar = await bacaDataPeminjaman();
  const pinjam = daftar.find((p) => p.id === id);
  if (!pinjam) {
    return kirimError(res, 404, `Transaksi peminjaman dengan id ${id} tidak ditemukan`);
  }

  if (pengguna.role !== 'admin' && pinjam.userId !== Number(pengguna.sub)) {
    return kirimError(res, 403, 'Anda tidak berhak mengakses data peminjaman milik anggota lain');
  }

  kirimJSON(res, 200, pinjam);
}

async function tambahPeminjamanV2(req, res, pengguna) {
  const input = await bacaBody(req);
  const pinjamBaru = await tambahDataPeminjaman(input, pengguna);
  res.setHeader('Location', `/v2/loans/${pinjamBaru.id}`);
  kirimJSON(res, 201, pinjamBaru);
}

async function kembalikanPeminjamanV2(req, res, id) {
  const bodyOpsional = await bacaBody(req);
  const pinjamDiperbarui = await kembalikanDataPeminjaman(id, bodyOpsional);
  kirimJSON(res, 200, pinjamDiperbarui);
}

async function hapusPeminjamanV2(req, res, id) {
  await hapusDataPeminjaman(id);
  res.writeHead(204);
  res.end();
}

// ---------- graphql: schema ----------
const schema = buildSchema(`
  type Inventory {
    shelf: String!
    totalStock: Int!
    availableStock: Int!
  }

  type ExternalMetadata {
    source: String
    found: Boolean
    isbn: String
    title: String
    authors: [String]
    publisher: String
    publishDate: String
    numberOfPages: Int
    infoUrl: String
    note: String
  }

  type Book {
    id: ID!
    isbn: String!
    title: String!
    author: String!
    category: String!
    shelf: String!
    totalStock: Int!
    availableStock: Int!
    inventory: Inventory!
    loans: [Loan]
    externalMetadata: ExternalMetadata
  }

  type Loan {
    id: ID!
    bookId: Int!
    userId: Int!
    borrowerName: String!
    borrowDate: String!
    dueDate: String!
    returnDate: String
    holidayAdjusted: Boolean!
    holidayNote: String
    status: String!
    book: Book
  }

  type Query {
    books(title: String, isbn: String, category: String): [Book]
    book(id: ID!): Book
    loans: [Loan]
  }

  type Mutation {
    createLoan(bookId: ID!): Loan
    addBook(
      isbn: String!
      title: String
      author: String
      category: String!
      shelf: String!
      totalStock: Int!
    ): Book
  }
`);

// ---------- graphql: fungsi pelengkap (related data) ----------
function saringPeminjamanUntukPengguna(daftarPeminjaman, pengguna) {
  if (pengguna.role === 'admin') {
    return daftarPeminjaman;
  }
  return daftarPeminjaman.filter((p) => p.userId === Number(pengguna.sub));
}

function lengkapiPeminjaman(pinjam) {
  return {
    ...pinjam,
    book: async () => {
      console.log(`  resolver Loan.book dijalankan untuk bookId: ${pinjam.bookId}`);
      const daftarBuku = await bacaDataBuku();
      const buku = daftarBuku.find((b) => b.id === pinjam.bookId);
      return buku ? lengkapiBuku(buku) : null;
    }
  };
}

function lengkapiBuku(buku) {
  return {
    ...buku,
    inventory: {
      shelf: buku.shelf,
      totalStock: buku.totalStock,
      availableStock: buku.availableStock
    },
    loans: async (_args, context) => {
      const pengguna = wajibPeran(context.pengguna, ['admin', 'member']);
      console.log(`  resolver Book.loans dijalankan untuk buku: ${buku.title}`);
      const daftarPeminjaman = await bacaDataPeminjaman();
      const milikBuku = daftarPeminjaman.filter((p) => p.bookId === buku.id);
      return saringPeminjamanUntukPengguna(milikBuku, pengguna).map(lengkapiPeminjaman);
    },
    externalMetadata: async () => {
      console.log(`  resolver Book.externalMetadata dijalankan untuk ISBN: ${buku.isbn}`);
      return ambilMetadataOpenLibrary(buku.isbn);
    }
  };
}

// ---------- graphql: resolver ----------
const resolver = {};

resolver.books = async (args) => {
  const daftarBuku = await bacaDataBuku();
  const tersaring = saringKoleksiBuku(daftarBuku, {
    title: args.title,
    isbn: args.isbn,
    category: args.category
  });
  return tersaring.map(lengkapiBuku);
};

resolver.book = async (args) => {
  const daftarBuku = await bacaDataBuku();
  const buku = daftarBuku.find((b) => b.id === Number(args.id));
  if (!buku) {
    throw new Error(`Buku dengan id ${args.id} tidak ditemukan`);
  }
  return lengkapiBuku(buku);
};

resolver.loans = async (_args, context) => {
  const pengguna = wajibPeran(context.pengguna, ['admin', 'member']);
  const daftarPeminjaman = await bacaDataPeminjaman();
  return saringPeminjamanUntukPengguna(daftarPeminjaman, pengguna).map(lengkapiPeminjaman);
};

resolver.createLoan = async (args, context) => {
  const pengguna = wajibPeran(context.pengguna, ['admin', 'member']);
  const pinjamBaru = await tambahDataPeminjaman({ bookId: Number(args.bookId) }, pengguna);
  return lengkapiPeminjaman(pinjamBaru);
};

resolver.addBook = async (args, context) => {
  wajibPeran(context.pengguna, ['admin']);
  const bukuBaru = await tambahDataBuku(args);
  return lengkapiBuku(bukuBaru);
};

// ---------- graphql: handler ----------
async function tanganiGraphQL(req, res) {
  if (req.method !== 'POST') {
    res.setHeader('Allow', 'POST');
    return kirimError(res, 405, 'Endpoint /graphql hanya menerima method POST');
  }

  const pengguna = bacaPengguna(req);
  const body = await bacaBody(req);
  if (body === null || typeof body !== 'object' || typeof body.query !== 'string') {
    return kirimError(res, 400, 'Body harus berupa JSON yang memiliki field query');
  }

  const hasil = await graphql({
    schema: schema,
    source: body.query,
    rootValue: resolver,
    contextValue: { pengguna: pengguna },
    variableValues: body.variables,
    operationName: body.operationName
  });

  kirimJSON(res, 200, hasil);
}

// ---------- router ----------
async function router(req, res) {
  const url = new URL(req.url, 'http://localhost');
  const segmen = url.pathname.split('/').filter(Boolean);

  const aplikasi = await periksaKunciApi(req);
  console.log(`  aplikasi: ${aplikasi.aplikasi || aplikasi.client}`);

  if (segmen[0] === 'login' && segmen.length === 1) {
    return tanganiLogin(req, res);
  }

  if (segmen[0] === 'graphql' && segmen.length === 1) {
    return tanganiGraphQL(req, res);
  }

  // Seluruh endpoint REST wajib diawali versi /v1 atau /v2
  const versi = segmen[0];
  if (versi !== 'v1' && versi !== 'v2') {
    return kirimError(res, 404, 'Alamat REST harus diawali /v1 atau /v2');
  }

  const alamat = segmen.slice(1);

  if (versi === 'v1') {
    res.setHeader('Sunset', new Date(TANGGAL_V1_BERAKHIR).toUTCString());
    if (alamat[0] === 'books' && alamat.length >= 1 && alamat.length <= 2) {
      return tanganiBukuV1(req, res, url, alamat);
    }
    return kirimError(res, 404, 'Endpoint tidak ditemukan pada versi v1. Gunakan /v2/books atau /v2/loans');
  }

  // Routing /v2/books
  if (alamat[0] === 'books' && alamat.length >= 1 && alamat.length <= 2) {
    if (alamat.length === 1) {
      if (req.method === 'GET') return daftarBukuV2(req, res, url);
      if (req.method === 'POST') {
        wajibPeran(bacaPengguna(req), ['admin']);
        return tambahBukuV2(req, res);
      }
      res.setHeader('Allow', 'GET, POST');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }

    const idBuku = Number(alamat[1]);
    if (!Number.isInteger(idBuku) || idBuku < 1) {
      return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
    }

    if (req.method === 'GET') return detailBukuV2(req, res, idBuku);
    if (req.method === 'PUT') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return ubahBukuV2(req, res, idBuku);
    }
    if (req.method === 'DELETE') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return hapusBukuV2(req, res, idBuku);
    }
    res.setHeader('Allow', 'GET, PUT, DELETE');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }

  // Routing /v2/loans
  if (alamat[0] === 'loans' && alamat.length >= 1 && alamat.length <= 2) {
    if (alamat.length === 1) {
      if (req.method === 'GET') {
        const pengguna = wajibPeran(bacaPengguna(req), ['admin', 'member']);
        return daftarPeminjamanV2(req, res, url, pengguna);
      }
      if (req.method === 'POST') {
        const pengguna = wajibPeran(bacaPengguna(req), ['admin', 'member']);
        return tambahPeminjamanV2(req, res, pengguna);
      }
      res.setHeader('Allow', 'GET, POST');
      return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
    }

    const idPinjam = Number(alamat[1]);
    if (!Number.isInteger(idPinjam) || idPinjam < 1) {
      return kirimError(res, 400, 'id harus berupa bilangan bulat positif');
    }

    if (req.method === 'GET') {
      const pengguna = wajibPeran(bacaPengguna(req), ['admin', 'member']);
      return detailPeminjamanV2(req, res, idPinjam, pengguna);
    }
    if (req.method === 'PUT') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return kembalikanPeminjamanV2(req, res, idPinjam);
    }
    if (req.method === 'DELETE') {
      wajibPeran(bacaPengguna(req), ['admin']);
      return hapusPeminjamanV2(req, res, idPinjam);
    }
    res.setHeader('Allow', 'GET, PUT, DELETE');
    return kirimError(res, 405, `Method ${req.method} tidak didukung pada endpoint ini`);
  }

  return kirimError(res, 404, 'Endpoint tidak ditemukan');
}

// ---------- server ----------
const server = http.createServer(async (req, res) => {
  console.log(`${new Date().toISOString()} ${req.method} ${req.url}`);
  try {
    await router(req, res);
  } catch (err) {
    if (err.statusCode) {
      return kirimError(res, err.statusCode, err.message);
    }
    console.error(err);
    kirimError(res, 500, 'Terjadi kesalahan pada server');
  }
});

server.listen(PORT, () => {
  console.log(`Server berjalan di http://localhost:${PORT}`);
});
```

### Langkah 4 — Buat File Baru `client-konsol.js` (Sejajar dengan `server.js`)
Buat file baru bernama `client-konsol.js` lalu tempelkan seluruh kode berikut:

```javascript
const readline = require('readline/promises');
const { stdin: input, stdout: output } = require('process');

const ALAMAT_SERVER_DEFAULT = process.env.API_URL || 'http://localhost:3000';
const KUNCI_API_DEFAULT = 'perpusda-konsol-7712';

let alamatServer = ALAMAT_SERVER_DEFAULT;
let kunciApiAktif = KUNCI_API_DEFAULT;
let tokenAktif = null;
let payloadPengguna = null;

function uraiPayloadJwt(token) {
  const bagian = token.split('.');
  if (bagian.length !== 3) {
    throw new Error('Format JWT tidak valid');
  }
  const teksJson = Buffer.from(bagian[1], 'base64url').toString('utf8');
  return JSON.parse(teksJson);
}

function sesiMasihBerlaku() {
  if (!tokenAktif || !payloadPengguna) {
    return false;
  }
  const sekarangDetik = Math.floor(Date.now() / 1000);
  if (typeof payloadPengguna.exp === 'number' && payloadPengguna.exp < sekarangDetik) {
    console.log('\n[Info] Masa berlaku token Anda telah habis. Silakan login kembali.');
    tokenAktif = null;
    payloadPengguna = null;
    return false;
  }
  return true;
}

async function kirimPermintaan(method, jalur, bodyObj = null, pakaiToken = false) {
  const headers = {
    'x-api-key': kunciApiAktif
  };

  if (pakaiToken && tokenAktif) {
    headers['Authorization'] = `Bearer ${tokenAktif}`;
  }

  const opsi = {
    method: method,
    headers: headers,
    signal: AbortSignal.timeout(8000)
  };

  if (bodyObj !== null) {
    headers['Content-Type'] = 'application/json';
    opsi.body = JSON.stringify(bodyObj);
  }

  let res;
  try {
    res = await fetch(`${alamatServer}${jalur}`, opsi);
  } catch (err) {
    return {
      gagalJaringan: true,
      pesanError: `Gagal menghubungi server (${err.message}). Pastikan server.js sedang berjalan.`
    };
  }

  if (res.status === 204) {
    return { gagalJaringan: false, status: 204, data: null, headers: res.headers };
  }

  let data = null;
  try {
    data = await res.json();
  } catch (err) {
    data = { error: 'Respons server bukan JSON yang valid' };
  }

  return {
    gagalJaringan: false,
    status: res.status,
    ok: res.ok,
    data: data,
    headers: res.headers
  };
}

function cetakBukuRingkas(buku) {
  const rak = buku.inventory ? buku.inventory.shelf : buku.shelf;
  const tersedia = buku.inventory ? buku.inventory.availableStock : buku.availableStock;
  const total = buku.inventory ? buku.inventory.totalStock : buku.totalStock;

  console.log(`  [${buku.id}] ${buku.title}`);
  console.log(`      Penulis   : ${buku.author}`);
  console.log(`      ISBN      : ${buku.isbn} | Kategori: ${buku.category}`);
  console.log(`      Inventori : ${rak} (Tersedia: ${tersedia}/${total})`);
  if (buku.externalMetadata) {
    const meta = buku.externalMetadata;
    if (meta.found) {
      console.log(`      OpenLib   : Penerbit ${meta.publisher || '-'}, Terbit ${meta.publishDate || '-'}, Halaman ${meta.numberOfPages || '-'}`);
    } else {
      console.log(`      OpenLib   : ${meta.note}`);
    }
  }
}

async function menuLogin(rl) {
  console.log('\n--- [Menu 1] Login Pengguna ---');
  const username = (await rl.question('Username : ')).trim();
  const password = await rl.question('Password : ');

  const hasil = await kirimPermintaan('POST', '/login', { username, password }, false);
  if (hasil.gagalJaringan) {
    console.log(`[Network Error] ${hasil.pesanError}`);
    return;
  }

  if (!hasil.ok) {
    console.log(`[${hasil.status}] Login gagal: ${hasil.data.error}`);
    return;
  }

  tokenAktif = hasil.data.token;
  payloadPengguna = uraiPayloadJwt(tokenAktif);
  const kedaluwarsa = new Date(payloadPengguna.exp * 1000).toLocaleString('id-ID');

  console.log('\n[200 OK] Login berhasil!');
  console.log(`  Nama Pengguna : ${payloadPengguna.fullName || payloadPengguna.username} (${payloadPengguna.username})`);
  console.log(`  Role Aktif    : ${payloadPengguna.role}`);
  console.log(`  Berlaku s/d   : ${kedaluwarsa}`);
}

async function menuCariKatalog(rl) {
  console.log('\n--- [Menu 2] Katalog Buku Perpusda Sulteng ---');
  console.log('1. Lihat seluruh koleksi buku');
  console.log('2. Cari berdasarkan judul buku (?title=)');
  console.log('3. Cari berdasarkan nomor ISBN (?isbn=)');
  console.log('4. Filter berdasarkan kategori (?category=)');
  const subPilihan = (await rl.question('Pilih mode pencarian (1-4): ')).trim();

  let jalur = '/v2/books';
  if (subPilihan === '2') {
    const kata = (await rl.question('Masukkan kata kunci judul: ')).trim();
    const params = new URLSearchParams({ title: kata });
    jalur = `/v2/books?${params}`;
  } else if (subPilihan === '3') {
    const isbn = (await rl.question('Masukkan nomor ISBN: ')).trim();
    const params = new URLSearchParams({ isbn: isbn });
    jalur = `/v2/books?${params}`;
  } else if (subPilihan === '4') {
    const kategori = (await rl.question('Masukkan kategori: ')).trim();
    const params = new URLSearchParams({ category: kategori });
    jalur = `/v2/books?${params}`;
  } else if (subPilihan !== '1') {
    console.log('Pilihan pencarian tidak dikenal.');
    return;
  }

  const hasil = await kirimPermintaan('GET', jalur, null, false);
  if (hasil.gagalJaringan) {
    console.log(`[Network Error] ${hasil.pesanError}`);
    return;
  }
  if (!hasil.ok) {
    console.log(`[${hasil.status}] Gagal memuat katalog: ${hasil.data.error}`);
    return;
  }

  const body = hasil.data;
  console.log(`\nInstitusi      : ${body.institution}`);
  if (body.serviceStatus) {
    const st = body.serviceStatus;
    console.log(`Status Layanan : ${st.isOpen ? 'BUKA' : 'TUTUP'} (${st.date}) — ${st.note}`);
  }
  console.log(`Total Ditemukan: ${body.total} buku\n`);

  if (Array.isArray(body.data) && body.data.length > 0) {
    for (const buku of body.data) {
      cetakBukuRingkas(buku);
      console.log('');
    }
  } else {
    console.log('  Tidak ada buku yang cocok di rak lokal Perpusda Sulteng.');
    if (body.openLibraryReference) {
      const ref = body.openLibraryReference;
      console.log('\n  [Referensi Eksternal Open Library]');
      if (ref.found) {
        console.log(`    Judul    : ${ref.title}`);
        console.log(`    Penulis  : ${(ref.authors || []).join(', ') || '-'}`);
        console.log(`    Penerbit : ${ref.publisher || '-'} (${ref.publishDate || '-'})`);
        console.log(`    Catatan  : ${ref.note}`);
      } else {
        console.log(`    Catatan  : ${ref.note}`);
      }
    }
  }
}

async function menuPinjamBuku(rl) {
  console.log('\n--- [Menu 3] Pengajuan Peminjaman Buku ---');
  if (!sesiMasihBerlaku()) {
    console.log('[401 Unauthorized] Anda belum login. Silakan pilih Menu 1 (Login) terlebih dahulu.');
    return;
  }

  const idTeks = (await rl.question('Masukkan ID Buku yang ingin dipinjam: ')).trim();
  const bookId = Number(idTeks);

  const hasil = await kirimPermintaan('POST', '/v2/loans', { bookId }, true);
  if (hasil.gagalJaringan) {
    console.log(`[Network Error] ${hasil.pesanError}`);
    return;
  }
  if (!hasil.ok) {
    console.log(`[${hasil.status}] Peminjaman gagal: ${hasil.data.error}`);
    return;
  }

  const p = hasil.data;
  console.log('\n[201 Created] Peminjaman berhasil dicatat!');
  console.log(`  ID Transaksi  : ${p.id}`);
  console.log(`  Peminjam      : ${p.borrowerName} (ID Buku: ${p.bookId})`);
  console.log(`  Tgl Pinjam    : ${p.borrowDate}`);
  console.log(`  Jatuh Tempo   : ${p.dueDate}${p.holidayAdjusted ? ' [Digeser Hari Libur/Minggu]' : ''}`);
  console.log(`  Catatan       : ${p.holidayNote}`);
}

async function menuRiwayatPeminjaman() {
  console.log('\n--- [Menu 4] Riwayat Transaksi Peminjaman ---');
  if (!sesiMasihBerlaku()) {
    console.log('[401 Unauthorized] Anda belum login. Silakan pilih Menu 1 (Login) terlebih dahulu.');
    return;
  }

  const hasil = await kirimPermintaan('GET', '/v2/loans', null, true);
  if (hasil.gagalJaringan) {
    console.log(`[Network Error] ${hasil.pesanError}`);
    return;
  }
  if (!hasil.ok) {
    console.log(`[${hasil.status}] Gagal membaca peminjaman: ${hasil.data.error}`);
    return;
  }

  const daftar = hasil.data;
  if (!Array.isArray(daftar) || daftar.length === 0) {
    console.log('  Belum ada transaksi peminjaman.');
    return;
  }

  console.log(`Menampilkan ${daftar.length} transaksi peminjaman:\n`);
  for (const p of daftar) {
    console.log(`  [Loan #${p.id}] Buku ID: ${p.bookId} | Peminjam: ${p.borrowerName}`);
    console.log(`    Pinjam: ${p.borrowDate} -> Jatuh Tempo: ${p.dueDate} | Status: ${p.status.toUpperCase()}${p.returnDate ? ` (Kembali: ${p.returnDate})` : ''}`);
    console.log(`    Info  : ${p.holidayNote}`);
  }
}

async function menuTambahBuku(rl) {
  console.log('\n--- [Menu 5] Tambah Koleksi Buku Baru (Khusus Admin) ---');

  // Aturan UX wajib: tolak langsung di awal tanpa meminta input field buku apabila belum login / bukan admin
  if (!sesiMasihBerlaku()) {
    console.log('[401 Unauthorized] Akses ditolak: Anda belum login. Silakan login terlebih dahulu pada Menu 1.');
    return;
  }

  if (payloadPengguna.role !== 'admin') {
    console.log(`[403 Forbidden] Akses ditolak: Role "${payloadPengguna.role}" tidak berhak menambah buku (khusus admin/Pustakawan).`);
    return;
  }

  // Admin tidak diminta input Penulis (author); penulis & judul otomatis ditarik dari Open Library via ISBN
  const isbn = (await rl.question('ISBN Buku (wajib)                                        : ')).trim();
  const title = (await rl.question('Judul Buku (opsional, Enter untuk otomatis Open Library) : ')).trim();
  const category = (await rl.question('Kategori Koleksi (wajib)                                 : ')).trim();
  const shelf = (await rl.question('Lokasi Rak (wajib)                                       : ')).trim();
  const stokTeks = (await rl.question('Jumlah Stok Total (wajib)                                : ')).trim();

  const payload = {
    isbn: isbn,
    category: category,
    shelf: shelf,
    totalStock: Number(stokTeks)
  };

  if (title !== '') {
    payload.title = title;
  }

  const hasil = await kirimPermintaan('POST', '/v2/books', payload, true);
  if (hasil.gagalJaringan) {
    console.log(`[Network Error] ${hasil.pesanError}`);
    return;
  }
  if (!hasil.ok) {
    console.log(`[${hasil.status}] Gagal menambah buku: ${hasil.data.error}`);
    return;
  }

  const buku = hasil.data;
  console.log('\n[201 Created] Buku baru berhasil ditambahkan ke katalog!');
  console.log(`  Header Location : ${hasil.headers.get('location')}`);
  cetakBukuRingkas(buku);
}

async function menuKembalikanBuku(rl) {
  console.log('\n--- [Menu 6] Verifikasi Pengembalian Buku (Khusus Admin) ---');

  if (!sesiMasihBerlaku()) {
    console.log('[401 Unauthorized] Akses ditolak: Anda belum login. Silakan login terlebih dahulu pada Menu 1.');
    return;
  }

  if (payloadPengguna.role !== 'admin') {
    console.log(`[403 Forbidden] Akses ditolak: Role "${payloadPengguna.role}" tidak berhak memverifikasi pengembalian buku.`);
    return;
  }

  const idTeks = (await rl.question('Masukkan ID Transaksi Peminjaman yang dikembalikan: ')).trim();
  const idPinjam = Number(idTeks);
  if (!Number.isInteger(idPinjam) || idPinjam < 1) {
    console.log('[400] ID peminjaman harus berupa bilangan bulat positif.');
    return;
  }

  const hasil = await kirimPermintaan('PUT', `/v2/loans/${idPinjam}`, {}, true);
  if (hasil.gagalJaringan) {
    console.log(`[Network Error] ${hasil.pesanError}`);
    return;
  }
  if (!hasil.ok) {
    console.log(`[${hasil.status}] Gagal memproses pengembalian: ${hasil.data.error}`);
    return;
  }

  const p = hasil.data;
  console.log(`\n[200 OK] Buku pada transaksi #${p.id} berhasil dikembalikan pada ${p.returnDate} (status: ${p.status}).`);
}

async function main() {
  const rl = readline.createInterface({ input, output });

  console.log('==============================================================');
  console.log('   CLIENT KONSOL — PERPUSTAKAAN PROVINSI SULAWESI TENGAH');
  console.log('==============================================================');

  const inputServer = (await rl.question(`Alamat Server [Enter = ${ALAMAT_SERVER_DEFAULT}]: `)).trim();
  if (inputServer !== '') {
    alamatServer = inputServer.replace(/\/+$/, '');
  }

  const inputKunci = (await rl.question(`Masukkan x-api-key [Enter = ${KUNCI_API_DEFAULT}]: `)).trim();
  if (inputKunci !== '') {
    kunciApiAktif = inputKunci;
  }

  let berjalan = true;
  while (berjalan) {
    const infoSesi = sesiMasihBerlaku()
      ? `${payloadPengguna.username} (role: ${payloadPengguna.role})`
      : 'Belum login (Tamu)';

    console.log('\n--------------------------------------------------------------');
    console.log(`Server : ${alamatServer} | API Key: ${kunciApiAktif}`);
    console.log(`Sesi   : ${infoSesi}`);
    console.log('--------------------------------------------------------------');
    console.log('1. Login Pengguna (POST /login)');
    console.log('2. Cari & Lihat Katalog Buku (GET /v2/books)');
    console.log('3. Pinjam Buku (POST /v2/loans)');
    console.log('4. Lihat Riwayat Peminjaman (GET /v2/loans)');
    console.log('5. Tambah Buku Baru — Khusus Admin (POST /v2/books)');
    console.log('6. Verifikasi Pengembalian Buku — Khusus Admin (PUT /v2/loans/:id)');
    console.log('7. Logout Sesi');
    console.log('0. Keluar');

    const pilihan = (await rl.question('Pilih menu (0-7): ')).trim();

    switch (pilihan) {
      case '1':
        await menuLogin(rl);
        break;
      case '2':
        await menuCariKatalog(rl);
        break;
      case '3':
        await menuPinjamBuku(rl);
        break;
      case '4':
        await menuRiwayatPeminjaman();
        break;
      case '5':
        await menuTambahBuku(rl);
        break;
      case '6':
        await menuKembalikanBuku(rl);
        break;
      case '7':
        tokenAktif = null;
        payloadPengguna = null;
        console.log('\n[Info] Sesi berhasil logout.');
        break;
      case '0':
        berjalan = false;
        console.log('\nTerima kasih telah menggunakan layanan Perpusda Sulteng.');
        break;
      default:
        console.log('\nPilihan tidak valid, silakan masukkan angka 0 sampai 7.');
    }
  }

  rl.close();
}

main().catch((err) => {
  console.error('Kesalahan aplikasi client:', err.message);
  process.exit(1);
});
```

### Langkah 5 — Perintah Git Commit & Merge Andhin (Tahap 4)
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

# TAHAP 5 — Dokumentasi OpenAPI, Pengujian Postman, & Rilis `v2.0.0` (5. Cuti)

**Branch:** `docs/openapi-testing`
Pada tahap terakhir ini **Cuti** tidak mengubah `server.js`, melainkan membuat 3 file baru (`openapi.yaml`, `postman_collection.json`, dan `README.md`), lalu melakukan merge ke `main` dan memberi tag rilis `v2.0.0`.

### Langkah 1 — Tarik Update `main` & Buat Branch `docs/openapi-testing`
```bash
git clone https://github.com/mohakbarnusantara/project-base-2-api-kelompok-4.git
cd project-base-2-api-kelompok-4
git checkout main
git pull origin main
git switch -c docs/openapi-testing
```

### Langkah 2 — Buat File Baru `openapi.yaml` (Sejajar dengan `server.js`)
Buat file baru bernama `openapi.yaml` lalu tempelkan seluruh kode berikut:

```yaml
openapi: 3.0.3
info:
  title: API Layanan Katalog & Peminjaman Buku — Perpusda Sulawesi Tengah
  version: 2.0.0
  description: >-
    Dokumentasi kontrak REST API Dinas Perpustakaan dan Kearsipan Provinsi
    Sulawesi Tengah (Perpusda Sulteng), Jl. Bantilan, Kota Palu. Seluruh
    request wajib menyertakan header x-api-key. Operasi transaksi peminjaman
    dan pengelolaan katalog memerlukan Bearer Token JWT (HS256) dari endpoint
    /login sesuai hak akses role (admin atau member). Versi lama /v1 tetap
    dilayani dalam masa transisi hingga 30 Juni 2027. Disusun oleh Kelompok 4
    — Mata Kuliah Rekayasa API (F09252013), Universitas Tadulako.
servers:
  - url: http://localhost:3000
    description: Server pengembangan lokal Perpusda Sulteng
tags:
  - name: Auth
    description: Autentikasi pengguna dan pembuatan token JWT
  - name: Books v2
    description: Pengelolaan katalog buku versi terbaru beserta metadata Open Library dan status layanan Nager.Date
  - name: Loans v2
    description: Transaksi peminjaman dan pengembalian buku dengan penyesuaian hari libur nasional
  - name: Books v1 (Deprecated)
    description: Katalog buku versi lama (flat JSON), dilayani hingga 30 Juni 2027
security:
  - ApiKeyAuth: []

paths:
  /login:
    post:
      tags: [Auth]
      summary: Login pengguna untuk memperoleh token JWT
      description: Memvalidasi username dan password menggunakan scrypt hash lalu menerbitkan token JWT HS256 yang berlaku 3600 detik.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LoginRequest'
      responses:
        '200':
          description: Login berhasil dan token diterbitkan
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LoginResponse'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'

  /v2/books:
    get:
      tags: [Books v2]
      summary: Membaca daftar katalog buku versi v2
      description: >-
        Mengembalikan daftar buku terbungkus informasi institusi dan status
        hari layanan dari Nager.Date API. Apabila pencarian spesifik parameter
        isbn tidak ditemukan di rak lokal, server menyertakan field
        openLibraryReference dari Open Library API.
      parameters:
        - name: title
          in: query
          required: false
          description: Pencarian parsial (case-insensitive) berdasarkan judul buku
          schema:
            type: string
          example: kaili
        - name: isbn
          in: query
          required: false
          description: Pencarian spesifik berdasarkan nomor ISBN-10 atau ISBN-13
          schema:
            type: string
          example: '9789794613344'
        - name: category
          in: query
          required: false
          description: Penyaringan koleksi berdasarkan nama kategori
          schema:
            type: string
          example: Koleksi Deposit Sulteng
      responses:
        '200':
          description: Daftar koleksi buku beserta status hari layanan perpustakaan
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookListV2Response'
        '401':
          $ref: '#/components/responses/TidakDikenali'
    post:
      tags: [Books v2]
      summary: Menambah koleksi buku baru (khusus admin)
      description: >-
        Menambahkan buku baru ke katalog. Field author dan title (apabila
        dikosongkan) akan diisi otomatis dari Open Library berdasarkan isbn.
        Jika isbn tidak ditemukan di Open Library dan title kosong, server
        menolak dengan status 400.
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BookInput'
      responses:
        '201':
          description: Buku baru berhasil ditambahkan ke katalog
          headers:
            Location:
              description: Alamat URI resource buku yang baru dibuat
              schema:
                type: string
                example: /v2/books/4
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookV2'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '403':
          $ref: '#/components/responses/TidakBerhak'

  /v2/books/{id}:
    parameters:
      - name: id
        in: path
        required: true
        description: Nomor ID unik buku (bilangan bulat positif)
        schema:
          type: integer
          minimum: 1
        example: 1
    get:
      tags: [Books v2]
      summary: Membaca detail satu buku versi v2
      responses:
        '200':
          description: Detail buku diperkaya externalMetadata dari Open Library
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookV2'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '404':
          $ref: '#/components/responses/TidakDitemukan'
    put:
      tags: [Books v2]
      summary: Memperbarui data buku (khusus admin)
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BookInput'
      responses:
        '200':
          description: Data buku berhasil diperbarui
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookV2'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '403':
          $ref: '#/components/responses/TidakBerhak'
        '404':
          $ref: '#/components/responses/TidakDitemukan'
    delete:
      tags: [Books v2]
      summary: Menghapus buku dari katalog (khusus admin)
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      responses:
        '204':
          description: Buku berhasil dihapus tanpa body response
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '403':
          $ref: '#/components/responses/TidakBerhak'
        '404':
          $ref: '#/components/responses/TidakDitemukan'

  /v2/loans:
    get:
      tags: [Loans v2]
      summary: Membaca daftar transaksi peminjaman buku
      description: Pengguna ber-role admin melihat seluruh transaksi peminjaman, sedangkan member hanya melihat transaksi miliknya sendiri.
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      parameters:
        - name: status
          in: query
          required: false
          description: Menyaring transaksi berdasarkan status peminjaman
          schema:
            type: string
            enum: [borrowed, returned]
          example: borrowed
      responses:
        '200':
          description: Daftar transaksi peminjaman buku
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Loan'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '403':
          $ref: '#/components/responses/TidakBerhak'
    post:
      tags: [Loans v2]
      summary: Mengajukan peminjaman buku baru (admin & member)
      description: >-
        Mengurangi availableStock buku sebanyak 1 dan menghitung dueDate (+7
        hari) dengan menggeser otomatis apabila jatuh pada hari Minggu atau
        hari libur nasional Indonesia berdasarkan Nager.Date API.
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LoanCreateInput'
      responses:
        '201':
          description: Transaksi peminjaman berhasil dibuat
          headers:
            Location:
              description: Alamat URI transaksi peminjaman yang baru dibuat
              schema:
                type: string
                example: /v2/loans/2
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Loan'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '403':
          $ref: '#/components/responses/TidakBerhak'
        '404':
          $ref: '#/components/responses/TidakDitemukan'

  /v2/loans/{id}:
    parameters:
      - name: id
        in: path
        required: true
        description: Nomor ID transaksi peminjaman (bilangan bulat positif)
        schema:
          type: integer
          minimum: 1
        example: 1
    get:
      tags: [Loans v2]
      summary: Membaca detail satu transaksi peminjaman
      description: Pengguna member akan ditolak dengan status 403 apabila mencoba membuka transaksi milik pemustaka lain.
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      responses:
        '200':
          description: Detail transaksi peminjaman
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Loan'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '403':
          $ref: '#/components/responses/TidakBerhak'
        '404':
          $ref: '#/components/responses/TidakDitemukan'
    put:
      tags: [Loans v2]
      summary: Verifikasi pengembalian buku (khusus admin)
      description: Mengubah status transaksi menjadi returned, mencatat returnDate, dan mengembalikan availableStock buku sebanyak +1.
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      requestBody:
        required: false
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LoanReturnInput'
      responses:
        '200':
          description: Pengembalian buku berhasil diverifikasi
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Loan'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '403':
          $ref: '#/components/responses/TidakBerhak'
        '404':
          $ref: '#/components/responses/TidakDitemukan'
    delete:
      tags: [Loans v2]
      summary: Menghapus data transaksi peminjaman (khusus admin)
      security:
        - ApiKeyAuth: []
          BearerAuth: []
      responses:
        '204':
          description: Transaksi peminjaman berhasil dihapus tanpa body response
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '403':
          $ref: '#/components/responses/TidakBerhak'
        '404':
          $ref: '#/components/responses/TidakDitemukan'

  /v1/books:
    get:
      tags: [Books v1 (Deprecated)]
      summary: Membaca daftar buku (versi lama — deprecated)
      description: >-
        Versi lama dengan struktur JSON flat (field stock tunggal). Layanan ini
        akan dihentikan pada 30 Juni 2027 (header Sunset disertakan pada setiap
        response). Silakan bermigrasi ke endpoint /v2/books.
      deprecated: true
      parameters:
        - name: title
          in: query
          required: false
          description: Pencarian parsial berdasarkan judul buku
          schema:
            type: string
        - name: isbn
          in: query
          required: false
          description: Pencarian spesifik berdasarkan nomor ISBN
          schema:
            type: string
        - name: category
          in: query
          required: false
          description: Penyaringan berdasarkan kategori buku
          schema:
            type: string
      responses:
        '200':
          description: Daftar buku dengan format flat v1 beserta header Sunset
          headers:
            Sunset:
              description: Tanggal penghentian resmi layanan API versi v1
              schema:
                type: string
                example: 'Wed, 30 Jun 2027 00:00:00 GMT'
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/BookV1'
        '401':
          $ref: '#/components/responses/TidakDikenali'

  /v1/books/{id}:
    parameters:
      - name: id
        in: path
        required: true
        description: Nomor ID unik buku (bilangan bulat positif)
        schema:
          type: integer
          minimum: 1
        example: 1
    get:
      tags: [Books v1 (Deprecated)]
      summary: Membaca detail satu buku (versi lama — deprecated)
      description: >-
        Versi lama dengan struktur JSON flat. Layanan ini akan dihentikan pada
        30 Juni 2027. Silakan bermigrasi ke endpoint /v2/books/{id}.
      deprecated: true
      responses:
        '200':
          description: Detail buku dengan format flat v1 beserta header Sunset
          headers:
            Sunset:
              description: Tanggal penghentian resmi layanan API versi v1
              schema:
                type: string
                example: 'Wed, 30 Jun 2027 00:00:00 GMT'
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookV1'
        '400':
          $ref: '#/components/responses/TidakValid'
        '401':
          $ref: '#/components/responses/TidakDikenali'
        '404':
          $ref: '#/components/responses/TidakDitemukan'

components:
  securitySchemes:
    ApiKeyAuth:
      type: apiKey
      in: header
      name: x-api-key
      description: Kunci identitas aplikasi client yang terdaftar pada data/kunci-api.json
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: Token JWT HS256 yang diperoleh melalui endpoint POST /login

  schemas:
    LoginRequest:
      type: object
      required: [username, password]
      properties:
        username:
          type: string
          example: pustakawan1
        password:
          type: string
          example: sulteng2026

    LoginResponse:
      type: object
      required: [token, tokenType, expiresIn]
      properties:
        token:
          type: string
          example: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxIiwidXNlcm5hbWUiOiJwdXN0YWthd2FuMSIsInJvbGUiOiJhZG1pbiIsImV4cCI6MTc5NjA1NjAwMH0.ttd_hmac_sha256
        tokenType:
          type: string
          example: Bearer
        expiresIn:
          type: integer
          example: 3600

    ServiceStatus:
      type: object
      required: [date, timezone, isOpen, isSunday, isNationalHoliday, source, note]
      properties:
        date:
          type: string
          format: date
          example: '2026-11-30'
        timezone:
          type: string
          example: Asia/Makassar (WITA)
        isOpen:
          type: boolean
          example: true
        isSunday:
          type: boolean
          example: false
        isNationalHoliday:
          type: boolean
          example: false
        holidayName:
          type: string
          nullable: true
          example: null
        source:
          type: string
          example: Nager.Date Public Holiday API
        note:
          type: string
          example: 'Buka layanan normal Perpusda Sulteng (08.00 - 16.00 WITA)'

    Inventory:
      type: object
      required: [shelf, totalStock, availableStock]
      properties:
        shelf:
          type: string
          example: Lt. 2 - Rak Referensi Daerah
        totalStock:
          type: integer
          minimum: 1
          example: 5
        availableStock:
          type: integer
          minimum: 0
          example: 4

    ExternalMetadata:
      type: object
      required: [source, found, isbn, authors, note]
      properties:
        source:
          type: string
          example: Open Library
        found:
          type: boolean
          example: true
        isbn:
          type: string
          example: '9780140328721'
        title:
          type: string
          nullable: true
          example: Fantastic Mr. Fox
        authors:
          type: array
          items:
            type: string
          example: [Roald Dahl]
        publisher:
          type: string
          nullable: true
          example: Puffin
        publishDate:
          type: string
          nullable: true
          example: 'October 1, 1988'
        numberOfPages:
          type: integer
          nullable: true
          example: 96
        infoUrl:
          type: string
          nullable: true
          example: https://openlibrary.org/books/OL7353617M/Fantastic_Mr._Fox
        note:
          type: string
          example: Metadata bibliografi berhasil diperkaya dari Open Library

    BookV2:
      type: object
      required: [id, isbn, title, author, category, inventory, externalMetadata]
      properties:
        id:
          type: integer
          example: 1
        isbn:
          type: string
          example: '9789794613344'
        title:
          type: string
          example: Sejarah dan Kebudayaan Kaili di Lembah Palu
        author:
          type: string
          example: Masyhuddin Masyuda
        category:
          type: string
          example: Koleksi Deposit Sulteng
        inventory:
          $ref: '#/components/schemas/Inventory'
        externalMetadata:
          $ref: '#/components/schemas/ExternalMetadata'

    BookListV2Response:
      type: object
      required: [institution, serviceStatus, total, data]
      properties:
        institution:
          type: string
          example: Dinas Perpustakaan dan Kearsipan Provinsi Sulawesi Tengah
        serviceStatus:
          $ref: '#/components/schemas/ServiceStatus'
        total:
          type: integer
          example: 3
        data:
          type: array
          items:
            $ref: '#/components/schemas/BookV2'
        openLibraryReference:
          allOf:
            - $ref: '#/components/schemas/ExternalMetadata'
          description: Muncul apabila pencarian parameter isbn tidak ditemukan pada koleksi rak lokal

    BookInput:
      type: object
      required: [isbn, category, shelf, totalStock]
      properties:
        isbn:
          type: string
          description: Nomor ISBN-10 atau ISBN-13 untuk penarikan otomatis penulis & judul dari Open Library
          example: '9780140328721'
        title:
          type: string
          description: Judul buku (opsional apabila ISBN terdaftar di Open Library)
          example: Fantastic Mr. Fox
        author:
          type: string
          description: Nama penulis (opsional, otomatis diambil dari Open Library berdasarkan ISBN)
          example: Roald Dahl
        category:
          type: string
          example: Koleksi Sastra Dunia
        shelf:
          type: string
          example: Lt. 1 - Rak Sastra
        totalStock:
          type: integer
          minimum: 1
          example: 3
        availableStock:
          type: integer
          minimum: 0
          description: Opsional saat pembaruan buku (default mengikuti totalStock dikurangi buku yang sedang dipinjam)
          example: 3

    BookV1:
      type: object
      required: [id, isbn, title, author, category, stock]
      properties:
        id:
          type: integer
          example: 1
        isbn:
          type: string
          example: '9789794613344'
        title:
          type: string
          example: Sejarah dan Kebudayaan Kaili di Lembah Palu
        author:
          type: string
          example: Masyhuddin Masyuda
        category:
          type: string
          example: Koleksi Deposit Sulteng
        stock:
          type: integer
          example: 4

    Loan:
      type: object
      required: [id, bookId, userId, borrowerName, borrowDate, dueDate, holidayAdjusted, holidayNote, status]
      properties:
        id:
          type: integer
          example: 1
        bookId:
          type: integer
          example: 1
        userId:
          type: integer
          example: 2
        borrowerName:
          type: string
          example: Moh Akbar Nusantara
        borrowDate:
          type: string
          format: date
          example: '2026-11-28'
        dueDate:
          type: string
          format: date
          example: '2026-12-05'
        returnDate:
          type: string
          format: date
          nullable: true
          example: null
        holidayAdjusted:
          type: boolean
          example: false
        holidayNote:
          type: string
          example: Jatuh tempo jatuh pada hari layanan Perpusda Sulteng
        status:
          type: string
          enum: [borrowed, returned]
          example: borrowed

    LoanCreateInput:
      type: object
      required: [bookId]
      properties:
        bookId:
          type: integer
          minimum: 1
          example: 2

    LoanReturnInput:
      type: object
      properties:
        returnDate:
          type: string
          format: date
          description: Tanggal pengembalian opsional (default otomatis tanggal hari ini WITA)
          example: '2026-12-02'

    Error:
      type: object
      required: [error]
      properties:
        error:
          type: string
          example: Buku dengan id 99 tidak ditemukan

  responses:
    TidakValid:
      description: Permintaan tidak valid (format JSON rusak, id bukan bilangan bulat positif, atau validasi gagal)
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    TidakDikenali:
      description: Autentikasi gagal (header x-api-key atau Bearer token tidak disertakan, salah, atau kedaluwarsa)
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    TidakBerhak:
      description: Otorisasi ditolak (role pengguna tidak berhak atas tindakan atau resource milik pengguna lain)
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    TidakDitemukan:
      description: Resource atau endpoint yang diminta tidak ditemukan
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
```

### Langkah 3 — Buat File Baru `postman_collection.json` (Sejajar dengan `server.js`)
Buat file baru bernama `postman_collection.json` lalu tempelkan seluruh kode berikut:

```json
{
  "info": {
    "name": "Final Project Kelompok 4 — API Perpusda Sulawesi Tengah",
    "description": "Koleksi pengujian otomatis (Collection Runner) lengkap dengan skenario positif, skenario negatif/error (400, 401, 403, 404, 405), dan skenario GraphQL untuk API Layanan Katalog & Peminjaman Buku Dinas Perpustakaan dan Kearsipan Provinsi Sulawesi Tengah.",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "variable": [
    { "key": "local_url", "value": "http://localhost:3000" },
    { "key": "api_key", "value": "perpusda-sulteng-web-2026" },
    { "key": "token_member", "value": "" },
    { "key": "token_admin", "value": "" },
    { "key": "id_buku_baru", "value": "" },
    { "key": "id_pinjam_baru", "value": "" },
    { "key": "id_pinjam_admin", "value": "" }
  ],
  "event": [
    {
      "listen": "prerequest",
      "script": {
        "type": "text/javascript",
        "exec": [
          "pm.request.headers.add({",
          "  key: 'x-api-key',",
          "  value: pm.collectionVariables.get('api_key')",
          "});"
        ]
      }
    }
  ],
  "item": [
    {
      "name": "1. Pengujian Utama (TC1-TC10 Idempotent)",
      "description": "10 skenario utama berurutan dan idempotent sesuai Modul Panduan. Mengisi token_member, token_admin, serta membersihkan data uji di akhir.",
      "item": [
        {
          "name": "TC1 GET /v2/books tanpa x-api-key (Negatif 401)",
          "event": [
            {
              "listen": "prerequest",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.request.headers.remove('x-api-key');"
                ]
              }
            },
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 401 karena x-api-key tidak disertakan', function () {",
                  "  pm.response.to.have.status(401);",
                  "});",
                  "pm.test('Body memuat field error seragam', function () {",
                  "  pm.expect(pm.response.json()).to.have.property('error');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/books",
              "host": ["{{local_url}}"],
              "path": ["v2", "books"]
            }
          }
        },
        {
          "name": "TC2 GET /v2/books?title=kaili (Positif 200 + 2 Public API)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 OK', function () {",
                  "  pm.response.to.have.status(200);",
                  "});",
                  "pm.test('Memuat serviceStatus (Nager.Date) dan externalMetadata (Open Library)', function () {",
                  "  const body = pm.response.json();",
                  "  pm.expect(body).to.have.property('institution');",
                  "  pm.expect(body).to.have.property('serviceStatus');",
                  "  pm.expect(body.serviceStatus).to.have.property('isOpen');",
                  "  pm.expect(body.data).to.be.an('array').that.is.not.empty;",
                  "  pm.expect(body.data[0].title.toLowerCase()).to.include('kaili');",
                  "  pm.expect(body.data[0]).to.have.property('inventory');",
                  "  pm.expect(body.data[0]).to.have.property('externalMetadata');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/books?title=kaili",
              "host": ["{{local_url}}"],
              "path": ["v2", "books"],
              "query": [{ "key": "title", "value": "kaili" }]
            }
          }
        },
        {
          "name": "TC3 GET /v1/books (Positif 200 + Header Sunset)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 dan memiliki header Sunset', function () {",
                  "  pm.response.to.have.status(200);",
                  "  pm.response.to.have.header('Sunset');",
                  "  pm.expect(pm.response.headers.get('Sunset')).to.eql('Wed, 30 Jun 2027 00:00:00 GMT');",
                  "});",
                  "pm.test('Struktur JSON versi v1 bersifat flat dengan field stock', function () {",
                  "  const data = pm.response.json();",
                  "  pm.expect(data).to.be.an('array').that.is.not.empty;",
                  "  pm.expect(data[0]).to.have.all.keys('id', 'isbn', 'title', 'author', 'category', 'stock');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v1/books",
              "host": ["{{local_url}}"],
              "path": ["v1", "books"]
            }
          }
        },
        {
          "name": "TC4 POST /login sebagai member (Positif 200)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 Login member berhasil', function () {",
                  "  pm.response.to.have.status(200);",
                  "});",
                  "pm.test('Baca payload JWT dan simpan ke token_member sesuai role', function () {",
                  "  const data = pm.response.json();",
                  "  pm.expect(data.token).to.be.a('string');",
                  "  const b64 = data.token.split('.')[1].replace(/-/g, '+').replace(/_/g, '/');",
                  "  const payload = JSON.parse(Buffer.from(b64, 'base64').toString('utf8'));",
                  "  pm.expect(payload.role).to.eql('member');",
                  "  pm.collectionVariables.set('token_member', data.token);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"username\": \"F5512520037\",\n  \"password\": \"kaili2026\"\n}"
            },
            "url": {
              "raw": "{{local_url}}/login",
              "host": ["{{local_url}}"],
              "path": ["login"]
            }
          }
        },
        {
          "name": "TC5 POST /v2/books memakai token_member (Negatif 403)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 403 Forbidden karena role member tidak berhak menambah buku', function () {",
                  "  pm.response.to.have.status(403);",
                  "  pm.expect(pm.response.json()).to.have.property('error');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_member}}", "type": "string" }]
            },
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"isbn\": \"9780140328721\",\n  \"category\": \"Koleksi Sastra\",\n  \"shelf\": \"Lt. 1 - Rak Sastra\",\n  \"totalStock\": 2\n}"
            },
            "url": {
              "raw": "{{local_url}}/v2/books",
              "host": ["{{local_url}}"],
              "path": ["v2", "books"]
            }
          }
        },
        {
          "name": "TC6 POST /login sebagai admin (Positif 200)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 Login admin berhasil', function () {",
                  "  pm.response.to.have.status(200);",
                  "});",
                  "pm.test('Baca payload JWT dan simpan ke token_admin sesuai role', function () {",
                  "  const data = pm.response.json();",
                  "  pm.expect(data.token).to.be.a('string');",
                  "  const b64 = data.token.split('.')[1].replace(/-/g, '+').replace(/_/g, '/');",
                  "  const payload = JSON.parse(Buffer.from(b64, 'base64').toString('utf8'));",
                  "  pm.expect(payload.role).to.eql('admin');",
                  "  pm.collectionVariables.set('token_admin', data.token);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"username\": \"pustakawan1\",\n  \"password\": \"sulteng2026\"\n}"
            },
            "url": {
              "raw": "{{local_url}}/login",
              "host": ["{{local_url}}"],
              "path": ["login"]
            }
          }
        },
        {
          "name": "TC7 POST /v2/books oleh admin via ISBN Open Library (Positif 201)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 201 Created dan terdapat header Location', function () {",
                  "  pm.response.to.have.status(201);",
                  "  pm.response.to.have.header('Location');",
                  "});",
                  "pm.test('Buku tersimpan otomatis dari Open Library dan id_buku_baru dicatat', function () {",
                  "  const buku = pm.response.json();",
                  "  pm.expect(buku.isbn).to.eql('9780140328721');",
                  "  pm.expect(buku.title).to.be.a('string').and.not.empty;",
                  "  pm.expect(buku.author).to.be.a('string').and.not.empty;",
                  "  pm.expect(buku.inventory.availableStock).to.eql(2);",
                  "  pm.collectionVariables.set('id_buku_baru', buku.id);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_admin}}", "type": "string" }]
            },
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"isbn\": \"9780140328721\",\n  \"category\": \"Koleksi Sastra Dunia\",\n  \"shelf\": \"Lt. 1 - Rak Sastra\",\n  \"totalStock\": 2\n}"
            },
            "url": {
              "raw": "{{local_url}}/v2/books",
              "host": ["{{local_url}}"],
              "path": ["v2", "books"]
            }
          }
        },
        {
          "name": "TC8 POST /v2/loans oleh member untuk buku baru (Positif 201)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 201 Created dan terdapat header Location', function () {",
                  "  pm.response.to.have.status(201);",
                  "  pm.response.to.have.header('Location');",
                  "});",
                  "pm.test('Memuat dueDate hasil cek Nager.Date dan simpan id_pinjam_baru', function () {",
                  "  const pinjam = pm.response.json();",
                  "  pm.expect(pinjam.bookId).to.eql(Number(pm.collectionVariables.get('id_buku_baru')));",
                  "  pm.expect(pinjam.status).to.eql('borrowed');",
                  "  pm.expect(pinjam).to.have.property('dueDate');",
                  "  pm.expect(pinjam).to.have.property('holidayAdjusted');",
                  "  pm.collectionVariables.set('id_pinjam_baru', pinjam.id);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_member}}", "type": "string" }]
            },
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"bookId\": {{id_buku_baru}}\n}"
            },
            "url": {
              "raw": "{{local_url}}/v2/loans",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans"]
            }
          }
        },
        {
          "name": "TC9a PUT /v2/loans/{{id_pinjam_baru}} verifikasi kembali oleh admin (Positif 200)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 dan status berubah menjadi returned', function () {",
                  "  pm.response.to.have.status(200);",
                  "  const pinjam = pm.response.json();",
                  "  pm.expect(pinjam.status).to.eql('returned');",
                  "  pm.expect(pinjam).to.have.property('returnDate');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_admin}}", "type": "string" }]
            },
            "method": "PUT",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{}"
            },
            "url": {
              "raw": "{{local_url}}/v2/loans/{{id_pinjam_baru}}",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans", "{{id_pinjam_baru}}"]
            }
          }
        },
        {
          "name": "TC9b DELETE /v2/loans/{{id_pinjam_baru}} oleh admin (Positif 204)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 204 No Content dan body kosong', function () {",
                  "  pm.response.to.have.status(204);",
                  "  pm.expect(pm.response.text()).to.eql('');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_admin}}", "type": "string" }]
            },
            "method": "DELETE",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/loans/{{id_pinjam_baru}}",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans", "{{id_pinjam_baru}}"]
            }
          }
        },
        {
          "name": "TC10 DELETE /v2/books/{{id_buku_baru}} oleh admin — Cleanup (Positif 204)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 204 No Content sehingga data kembali bersih (idempotent)', function () {",
                  "  pm.response.to.have.status(204);",
                  "  pm.expect(pm.response.text()).to.eql('');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_admin}}", "type": "string" }]
            },
            "method": "DELETE",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/books/{{id_buku_baru}}",
              "host": ["{{local_url}}"],
              "path": ["v2", "books", "{{id_buku_baru}}"]
            }
          }
        }
      ]
    },
    {
      "name": "2. Skenario Negatif & Error Handling Lengkap",
      "description": "Pengujian skenario salah (400, 401, 403, 404, 405) untuk seluruh lapisan keamanan, validasi, versioning, dan isolasi kepemilikan data.",
      "item": [
        {
          "name": "NEG01 GET /v2/books dengan x-api-key salah (401)",
          "event": [
            {
              "listen": "prerequest",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.request.headers.upsert({ key: 'x-api-key', value: 'kunci-palsu-tidak-terdaftar' });"
                ]
              }
            },
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 401 API key tidak dikenal', function () {",
                  "  pm.response.to.have.status(401);",
                  "  pm.expect(pm.response.json().error).to.include('API key tidak dikenal');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/books",
              "host": ["{{local_url}}"],
              "path": ["v2", "books"]
            }
          }
        },
        {
          "name": "NEG02 GET /books tanpa awalan versi /v1 atau /v2 (404)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 404 dan memberi petunjuk /v1 atau /v2', function () {",
                  "  pm.response.to.have.status(404);",
                  "  pm.expect(pm.response.json().error).to.include('/v1 atau /v2');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/books",
              "host": ["{{local_url}}"],
              "path": ["books"]
            }
          }
        },
        {
          "name": "NEG03 GET /v1/loans tidak tersedia di versi v1 (404 + Sunset)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 404 pada v1 dan tetap menyertakan header Sunset', function () {",
                  "  pm.response.to.have.status(404);",
                  "  pm.response.to.have.header('Sunset');",
                  "  pm.expect(pm.response.json()).to.have.property('error');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v1/loans",
              "host": ["{{local_url}}"],
              "path": ["v1", "loans"]
            }
          }
        },
        {
          "name": "NEG04 POST /v1/books method tidak didukung di v1 (405 + Allow)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 405 Method Not Allowed dengan header Allow: GET', function () {",
                  "  pm.response.to.have.status(405);",
                  "  pm.response.to.have.header('Allow');",
                  "  pm.expect(pm.response.headers.get('Allow')).to.eql('GET');",
                  "  pm.response.to.have.header('Sunset');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": { "mode": "raw", "raw": "{}" },
            "url": {
              "raw": "{{local_url}}/v1/books",
              "host": ["{{local_url}}"],
              "path": ["v1", "books"]
            }
          }
        },
        {
          "name": "NEG05 POST /login password salah (401)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 401 Username atau password salah', function () {",
                  "  pm.response.to.have.status(401);",
                  "  pm.expect(pm.response.json().error).to.eql('Username atau password salah');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"username\": \"pustakawan1\",\n  \"password\": \"password-salah\"\n}"
            },
            "url": {
              "raw": "{{local_url}}/login",
              "host": ["{{local_url}}"],
              "path": ["login"]
            }
          }
        },
        {
          "name": "NEG06 POST /login body tidak lengkap tanpa password (400)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 400 Bad Request', function () {",
                  "  pm.response.to.have.status(400);",
                  "  pm.expect(pm.response.json()).to.have.property('error');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"username\": \"pustakawan1\"\n}"
            },
            "url": {
              "raw": "{{local_url}}/login",
              "host": ["{{local_url}}"],
              "path": ["login"]
            }
          }
        },
        {
          "name": "NEG07 POST /login body JSON rusak (400)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 400 JSON tidak valid', function () {",
                  "  pm.response.to.have.status(400);",
                  "  pm.expect(pm.response.json().error).to.include('JSON yang valid');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{ \"username\": \"pustakawan1\", "
            },
            "url": {
              "raw": "{{local_url}}/login",
              "host": ["{{local_url}}"],
              "path": ["login"]
            }
          }
        },
        {
          "name": "NEG08 GET /login method tidak didukung (405 + Allow)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 405 dengan header Allow: POST', function () {",
                  "  pm.response.to.have.status(405);",
                  "  pm.expect(pm.response.headers.get('Allow')).to.eql('POST');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/login",
              "host": ["{{local_url}}"],
              "path": ["login"]
            }
          }
        },
        {
          "name": "NEG09 POST /v2/books tanpa Bearer token (401)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 401 belum login', function () {",
                  "  pm.response.to.have.status(401);",
                  "  pm.expect(pm.response.json().error).to.include('belum login');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"isbn\": \"9780140328721\",\n  \"category\": \"Sastra\",\n  \"shelf\": \"Rak A\",\n  \"totalStock\": 1\n}"
            },
            "url": {
              "raw": "{{local_url}}/v2/books",
              "host": ["{{local_url}}"],
              "path": ["v2", "books"]
            }
          }
        },
        {
          "name": "NEG10 DELETE /v2/books/1 dengan token JWT dipalsukan (401)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 401 Tanda tangan token tidak cocok', function () {",
                  "  pm.response.to.have.status(401);",
                  "  pm.expect(pm.response.json().error).to.include('Tanda tangan token tidak cocok');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [
                {
                  "key": "token",
                  "value": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxIiwidXNlcm5hbWUiOiJwYWxzdSIsInJvbGUiOiJhZG1pbiIsImV4cCI6MTk5OTk5OTk5OX0.tandaTanganPalsu123",
                  "type": "string"
                }
              ]
            },
            "method": "DELETE",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/books/1",
              "host": ["{{local_url}}"],
              "path": ["v2", "books", "1"]
            }
          }
        },
        {
          "name": "NEG11 GET /v2/books/abc id bukan angka positif (400)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 400 id harus bilangan bulat positif', function () {",
                  "  pm.response.to.have.status(400);",
                  "  pm.expect(pm.response.json().error).to.include('bilangan bulat positif');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/books/abc",
              "host": ["{{local_url}}"],
              "path": ["v2", "books", "abc"]
            }
          }
        },
        {
          "name": "NEG12 GET /v2/books/9999 buku tidak ditemukan (404)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 404 buku tidak ditemukan', function () {",
                  "  pm.response.to.have.status(404);",
                  "  pm.expect(pm.response.json()).to.have.property('error');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/books/9999",
              "host": ["{{local_url}}"],
              "path": ["v2", "books", "9999"]
            }
          }
        },
        {
          "name": "NEG13 POST /v2/books oleh admin tanpa title & ISBN tidak dikenal (400)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 400 ketika title kosong dan ISBN tidak ada di Open Library', function () {",
                  "  pm.response.to.have.status(400);",
                  "  pm.expect(pm.response.json()).to.have.property('error');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_admin}}", "type": "string" }]
            },
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"isbn\": \"9786239998871\",\n  \"category\": \"Uji Validasi\",\n  \"shelf\": \"Rak Uji\",\n  \"totalStock\": 1\n}"
            },
            "url": {
              "raw": "{{local_url}}/v2/books",
              "host": ["{{local_url}}"],
              "path": ["v2", "books"]
            }
          }
        },
        {
          "name": "NEG14 PUT /v2/books/9999 buku tidak ditemukan (404)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 404 saat memperbarui buku yang tidak ada', function () {",
                  "  pm.response.to.have.status(404);",
                  "  pm.expect(pm.response.json()).to.have.property('error');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_admin}}", "type": "string" }]
            },
            "method": "PUT",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"isbn\": \"9789794613344\",\n  \"title\": \"Tidak Ada\",\n  \"category\": \"Uji\",\n  \"shelf\": \"Rak 1\",\n  \"totalStock\": 1\n}"
            },
            "url": {
              "raw": "{{local_url}}/v2/books/9999",
              "host": ["{{local_url}}"],
              "path": ["v2", "books", "9999"]
            }
          }
        },
        {
          "name": "NEG15 DELETE /v2/books/1 buku masih berstatus borrowed (400)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 400 menolak hapus buku yang masih dipinjam', function () {",
                  "  pm.response.to.have.status(400);",
                  "  pm.expect(pm.response.json().error).to.include('berstatus dipinjam');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_admin}}", "type": "string" }]
            },
            "method": "DELETE",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/books/1",
              "host": ["{{local_url}}"],
              "path": ["v2", "books", "1"]
            }
          }
        },
        {
          "name": "NEG16 PATCH /v2/books method tidak didukung (405 + Allow)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 405 dengan header Allow: GET, POST', function () {",
                  "  pm.response.to.have.status(405);",
                  "  pm.expect(pm.response.headers.get('Allow')).to.eql('GET, POST');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "PATCH",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/books",
              "host": ["{{local_url}}"],
              "path": ["v2", "books"]
            }
          }
        },
        {
          "name": "NEG17 GET /v2/loans tanpa Bearer token (401)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 401 belum login', function () {",
                  "  pm.response.to.have.status(401);",
                  "  pm.expect(pm.response.json()).to.have.property('error');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/loans",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans"]
            }
          }
        },
        {
          "name": "NEG18 POST /v2/loans dengan bookId tidak ada (404)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 404 buku tidak ditemukan', function () {",
                  "  pm.response.to.have.status(404);",
                  "  pm.expect(pm.response.json()).to.have.property('error');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_member}}", "type": "string" }]
            },
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"bookId\": 9999\n}"
            },
            "url": {
              "raw": "{{local_url}}/v2/loans",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans"]
            }
          }
        },
        {
          "name": "NEG19 POST /v2/loans dengan bookId negatif (400)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 400 bookId tidak valid', function () {",
                  "  pm.response.to.have.status(400);",
                  "  pm.expect(pm.response.json().error).to.include('bilangan bulat positif');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_member}}", "type": "string" }]
            },
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"bookId\": -5\n}"
            },
            "url": {
              "raw": "{{local_url}}/v2/loans",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans"]
            }
          }
        },
        {
          "name": "NEG20 Setup: Admin pinjam buku 2 untuk uji isolasi (201)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 201 pinjaman milik admin dibuat', function () {",
                  "  pm.response.to.have.status(201);",
                  "  pm.collectionVariables.set('id_pinjam_admin', pm.response.json().id);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_admin}}", "type": "string" }]
            },
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"bookId\": 2\n}"
            },
            "url": {
              "raw": "{{local_url}}/v2/loans",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans"]
            }
          }
        },
        {
          "name": "NEG21 GET /v2/loans/{{id_pinjam_admin}} oleh member (403 Isolasi Pemilik)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 403 member ditolak membuka peminjaman milik pengguna lain', function () {",
                  "  pm.response.to.have.status(403);",
                  "  pm.expect(pm.response.json().error).to.include('tidak berhak');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_member}}", "type": "string" }]
            },
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/loans/{{id_pinjam_admin}}",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans", "{{id_pinjam_admin}}"]
            }
          }
        },
        {
          "name": "NEG22 PUT /v2/loans/{{id_pinjam_admin}} oleh member (403 Role)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 403 member tidak berhak verifikasi pengembalian', function () {",
                  "  pm.response.to.have.status(403);",
                  "  pm.expect(pm.response.json().error).to.include('Role member');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_member}}", "type": "string" }]
            },
            "method": "PUT",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": { "mode": "raw", "raw": "{}" },
            "url": {
              "raw": "{{local_url}}/v2/loans/{{id_pinjam_admin}}",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans", "{{id_pinjam_admin}}"]
            }
          }
        },
        {
          "name": "NEG23 DELETE /v2/loans/{{id_pinjam_admin}} oleh member (403 Role)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 403 member tidak berhak menghapus peminjaman', function () {",
                  "  pm.response.to.have.status(403);",
                  "  pm.expect(pm.response.json().error).to.include('Role member');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_member}}", "type": "string" }]
            },
            "method": "DELETE",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/loans/{{id_pinjam_admin}}",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans", "{{id_pinjam_admin}}"]
            }
          }
        },
        {
          "name": "NEG23b Cleanup: Admin DELETE /v2/loans/{{id_pinjam_admin}} (204)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 204 data uji pinjaman admin dibersihkan', function () {",
                  "  pm.response.to.have.status(204);",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_admin}}", "type": "string" }]
            },
            "method": "DELETE",
            "header": [],
            "url": {
              "raw": "{{local_url}}/v2/loans/{{id_pinjam_admin}}",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans", "{{id_pinjam_admin}}"]
            }
          }
        },
        {
          "name": "NEG24 PUT /v2/loans/9999 transaksi tidak ditemukan (404)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 404 transaksi tidak ditemukan', function () {",
                  "  pm.response.to.have.status(404);",
                  "  pm.expect(pm.response.json()).to.have.property('error');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_admin}}", "type": "string" }]
            },
            "method": "PUT",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": { "mode": "raw", "raw": "{}" },
            "url": {
              "raw": "{{local_url}}/v2/loans/9999",
              "host": ["{{local_url}}"],
              "path": ["v2", "loans", "9999"]
            }
          }
        }
      ]
    },
    {
      "name": "3. Demo & Skenario Salah GraphQL (/graphql)",
      "description": "Skenario positif related data serta skenario gagal (errors) pada GraphQL.",
      "item": [
        {
          "name": "GQL1 Query Buku + Related Loans + ExternalMetadata (Positif)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 tanpa errors', function () {",
                  "  pm.response.to.have.status(200);",
                  "  const body = pm.response.json();",
                  "  pm.expect(body.errors).to.be.undefined;",
                  "  pm.expect(body.data.books).to.be.an('array').that.is.not.empty;",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_member}}", "type": "string" }]
            },
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "graphql",
              "graphql": {
                "query": "query {\n  books(title: \"kaili\") {\n    id\n    isbn\n    title\n    author\n    inventory {\n      shelf\n      availableStock\n    }\n    externalMetadata {\n      source\n      found\n      note\n    }\n    loans {\n      id\n      borrowerName\n      dueDate\n      status\n    }\n  }\n}",
                "variables": ""
              }
            },
            "url": {
              "raw": "{{local_url}}/graphql",
              "host": ["{{local_url}}"],
              "path": ["graphql"]
            }
          }
        },
        {
          "name": "GQL2 Query Loans + Related Book (Positif)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 dan loans berisi relasi book', function () {",
                  "  pm.response.to.have.status(200);",
                  "  const body = pm.response.json();",
                  "  pm.expect(body.errors).to.be.undefined;",
                  "  pm.expect(body.data.loans).to.be.an('array');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_member}}", "type": "string" }]
            },
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "graphql",
              "graphql": {
                "query": "query {\n  loans {\n    id\n    borrowerName\n    borrowDate\n    dueDate\n    status\n    book {\n      id\n      title\n      author\n    }\n  }\n}",
                "variables": ""
              }
            },
            "url": {
              "raw": "{{local_url}}/graphql",
              "host": ["{{local_url}}"],
              "path": ["graphql"]
            }
          }
        },
        {
          "name": "GQL_NEG1 Query field tidak ada di schema (Negatif errors)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 dan field errors menolak field tidak terdaftar', function () {",
                  "  pm.response.to.have.status(200);",
                  "  const body = pm.response.json();",
                  "  pm.expect(body.errors).to.be.an('array').that.is.not.empty;",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "graphql",
              "graphql": {
                "query": "query {\n  books {\n    title\n    hargaBuku\n  }\n}",
                "variables": ""
              }
            },
            "url": {
              "raw": "{{local_url}}/graphql",
              "host": ["{{local_url}}"],
              "path": ["graphql"]
            }
          }
        },
        {
          "name": "GQL_NEG2 Query book(id: 9999) tidak ditemukan (Negatif errors)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200, ada errors, dan data.book bernilai null', function () {",
                  "  pm.response.to.have.status(200);",
                  "  const body = pm.response.json();",
                  "  pm.expect(body.errors).to.be.an('array').that.is.not.empty;",
                  "  pm.expect(body.data.book).to.be.null;",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "graphql",
              "graphql": {
                "query": "query {\n  book(id: 9999) {\n    id\n    title\n  }\n}",
                "variables": ""
              }
            },
            "url": {
              "raw": "{{local_url}}/graphql",
              "host": ["{{local_url}}"],
              "path": ["graphql"]
            }
          }
        },
        {
          "name": "GQL_NEG3 Query loans tanpa token (Negatif errors 401)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 dan field errors menolak query loans tanpa login', function () {",
                  "  pm.response.to.have.status(200);",
                  "  const body = pm.response.json();",
                  "  pm.expect(body.errors).to.be.an('array').that.is.not.empty;",
                  "  pm.expect(body.errors[0].message).to.include('belum login');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "graphql",
              "graphql": {
                "query": "query {\n  loans {\n    id\n    borrowerName\n  }\n}",
                "variables": ""
              }
            },
            "url": {
              "raw": "{{local_url}}/graphql",
              "host": ["{{local_url}}"],
              "path": ["graphql"]
            }
          }
        },
        {
          "name": "GQL_NEG4 Mutation createLoan tanpa token (Negatif errors 401)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 dan field errors menolak mutation tanpa login', function () {",
                  "  pm.response.to.have.status(200);",
                  "  const body = pm.response.json();",
                  "  pm.expect(body.errors).to.be.an('array').that.is.not.empty;",
                  "  pm.expect(body.errors[0].message).to.include('belum login');",
                  "  pm.expect(body.data.createLoan).to.be.null;",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "graphql",
              "graphql": {
                "query": "mutation {\n  createLoan(bookId: 2) {\n    id\n    dueDate\n  }\n}",
                "variables": ""
              }
            },
            "url": {
              "raw": "{{local_url}}/graphql",
              "host": ["{{local_url}}"],
              "path": ["graphql"]
            }
          }
        },
        {
          "name": "GQL_NEG5 Mutation addBook dengan token member (Negatif errors 403)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 200 dan field errors menolak role member', function () {",
                  "  pm.response.to.have.status(200);",
                  "  const body = pm.response.json();",
                  "  pm.expect(body.errors).to.be.an('array').that.is.not.empty;",
                  "  pm.expect(body.errors[0].message).to.include('Role member tidak berhak');",
                  "  pm.expect(body.data.addBook).to.be.null;",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "auth": {
              "type": "bearer",
              "bearer": [{ "key": "token", "value": "{{token_member}}", "type": "string" }]
            },
            "method": "POST",
            "header": [{ "key": "Content-Type", "value": "application/json" }],
            "body": {
              "mode": "graphql",
              "graphql": {
                "query": "mutation {\n  addBook(isbn: \"9780140328721\", title: \"Uji\", category: \"Sastra\", shelf: \"Rak 1\", totalStock: 1) {\n    id\n  }\n}",
                "variables": ""
              }
            },
            "url": {
              "raw": "{{local_url}}/graphql",
              "host": ["{{local_url}}"],
              "path": ["graphql"]
            }
          }
        },
        {
          "name": "GQL_NEG6 GET /graphql method tidak didukung (405 + Allow)",
          "event": [
            {
              "listen": "test",
              "script": {
                "type": "text/javascript",
                "exec": [
                  "pm.test('Status 405 dengan header Allow: POST', function () {",
                  "  pm.response.to.have.status(405);",
                  "  pm.expect(pm.response.headers.get('Allow')).to.eql('POST');",
                  "});"
                ]
              }
            }
          ],
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "{{local_url}}/graphql",
              "host": ["{{local_url}}"],
              "path": ["graphql"]
            }
          }
        }
      ]
    }
  ]
}
```

### Langkah 4 — Buat File Baru `README.md` (Sejajar dengan `server.js`)
Buat file baru bernama `README.md` lalu tempelkan seluruh kode berikut:

````markdown
# API Layanan Katalog & Peminjaman Buku — Perpusda Sulawesi Tengah

Proyek akhir (**Evaluasi Sub-CPMK 5 / Project Based Learning 2**) mata kuliah **Rekayasa API (F09252013)** Program Studi S1 Teknik Informatika, Universitas Tadulako oleh **Kelompok 4**.

Sistem ini menyediakan layanan **RESTful API (`/v1` & `/v2`)** dan **GraphQL (`/graphql`)** untuk pengelolaan koleksi buku umum serta koleksi deposit daerah pada **Dinas Perpustakaan dan Kearsipan Provinsi Sulawesi Tengah (Perpusda Sulteng)**, Jl. Bantilan, Kota Palu.

---

## 1. Spesifikasi Teknologi & Arsitektur

- **Runtime:** Node.js v22+ (minimal v20.6 untuk dukungan `--env-file` dan `--watch`).
- **Tanpa Framework:** Dibangun murni di atas core module `http`, `fs/promises`, `path`, `crypto`, `url`, `readline/promises`, serta global `fetch` dengan `AbortSignal.timeout(4000)`.
- **Dependency Tunggal:** Hanya menggunakan package resmi `graphql@16`.
- **Keamanan Berlapis (From Scratch):**
  1. **Lapis 1 (Identitas Aplikasi):** Validasi header `x-api-key` terhadap `data/kunci-api.json`.
  2. **Lapis 2 (Autentikasi Pengguna):** Password di-hash menggunakan `crypto.randomBytes(16)` (salt) + `crypto.scryptSync`, dibandingkan dengan `crypto.timingSafeEqual`, dan login menghasilkan **JWT `HS256`** (`HMAC-SHA256`) masa berlaku 1 jam (`3600` detik).
  3. **Lapis 3 (Otorisasi Role):** Pembagian hak akses ketat antara `admin` (Pustakawan) dan `member` (Pemustaka).
- **Integrasi 2 Public API dengan Resilience (Timeout & Fallback):**
  1. **Open Library API:** Memperkaya metadata bibliografi (`publisher`, `publishDate`, `numberOfPages`), menampilkan referensi eksternal saat pencarian ISBN belum tersedia di rak lokal (`openLibraryReference`), dan mengisi otomatis `author` serta `title` saat penambahan buku baru.
  2. **Nager.Date Public Holiday API:** Menampilkan status buka/tutup layanan perpustakaan hari ini (`serviceStatus`) dan menggeser otomatis tanggal jatuh tempo (`dueDate`) peminjaman buku apabila jatuh pada hari Minggu atau Libur Nasional Indonesia.

---

## 2. Struktur Direktori

```text
projek-api-kelompok-4/
├── data/
│   ├── buku.json                 # [COMMIT] Data awal koleksi buku Perpusda Sulteng
│   ├── peminjaman.json           # [COMMIT] Data transaksi peminjaman buku
│   ├── pengguna.json             # [IGNORE] Akun pengguna (salt + scrypt hash)
│   └── kunci-api.json            # [IGNORE] Daftar aplikasi client & x-api-key
├── buat-pengguna.js              # [COMMIT] CLI pendaftaran akun pengguna
├── client-konsol.js              # [COMMIT] Aplikasi client terminal interaktif
├── openapi.yaml                  # [COMMIT] Dokumentasi kontrak OpenAPI 3.0.3
├── postman_collection.json       # [COMMIT] Koleksi & Test Script Postman Runner
├── server.js                     # [COMMIT] Server utama REST v1/v2 + GraphQL
├── .env                          # [IGNORE] Konfigurasi PORT dan RAHASIA_TOKEN
├── .gitignore                    # [COMMIT] Pengabaian file rahasia & node_modules
├── package.json                  # [COMMIT] Konfigurasi proyek (hanya graphql@16)
└── README.md                     # [COMMIT] Panduan instalasi & penggunaan proyek
```

---

## 3. Persiapan File Lokal (Setelah `git clone`)

Demi keamanan, file `.env`, `data/kunci-api.json`, dan `data/pengguna.json` **tidak disertakan ke dalam repository Git**. Ikuti langkah berikut sebelum menyalakan server:

### Langkah 1 — Pasang Dependency
```bash
npm install
```

### Langkah 2 — Buat File `.env`
Buat file `.env` sejajar dengan `server.js`:
```env
PORT=3000
RAHASIA_TOKEN=kunci-rahasia-perpusda-sulawesi-tengah-2026-aman
```

### Langkah 3 — Buat File `data/kunci-api.json`
Buat file `data/kunci-api.json`:
```json
[
  { "aplikasi": "Katalog Web Perpusda Sulteng", "kunci": "perpusda-sulteng-web-2026" },
  { "aplikasi": "Client Konsol Pemustaka", "kunci": "perpusda-konsol-7712" }
]
```

### Langkah 4 — Daftarkan Akun Pengguna lewat CLI (`data/pengguna.json`)
Jalankan perintah berikut pada terminal untuk membuat akun `admin` dan `member`:
```bash
node buat-pengguna.js pustakawan1 sulteng2026 admin "Pustakawan Utama Perpusda"
node buat-pengguna.js F5512520037 kaili2026 member "Moh Akbar Nusantara"
```

---

## 4. Menjalankan Server & Client Konsol

### Menjalankan Server Utama (Auto-Reload + `.env` Bawaan Node.js)
```bash
node --watch --env-file=.env server.js
```
Atau melalui npm script:
```bash
npm run dev
```

### Menjalankan Aplikasi Client Konsol
Buka terminal kedua dan jalankan:
```bash
node client-konsol.js
```

---

## 5. Daftar Versi API & Aturan Akses

### Kebijakan Versioning (`/v1` vs `/v2`)
- **Versi `/v1` (`Deprecated`):** Melayani `GET /v1/books` dan `GET /v1/books/:id` dengan struktur JSON *flat* (`stock` tunggal). Setiap response menyertakan header `Sunset: Wed, 30 Jun 2027 00:00:00 GMT` sebagai pemberitahuan bahwa `/v1` akan dihentikan pada **30 Juni 2027**.
- **Versi `/v2` (`Aktif`):** Membungkus daftar buku dengan `{ institution, serviceStatus, total, data }`, mengubah stok menjadi objek bersarang `inventory: { shelf, totalStock, availableStock }`, menyertakan `externalMetadata`, serta melayani transaksi peminjaman `/v2/loans`.
- **Root Endpoint Tanpa Versi:** `POST /login` dan `POST /graphql`.

### Matriks Keamanan Endpoint

| Endpoint / Operasi | `x-api-key` | Bearer Token | Role Diizinkan | Status Gagal |
| :--- | :---: | :---: | :--- | :--- |
| `POST /login` | Wajib | Tidak | Semua | `400`, `401`, `405` |
| `GET /v1/books`, `GET /v1/books/:id` | Wajib | Tidak | Semua | `400`, `401`, `404`, `405` |
| `GET /v2/books`, `GET /v2/books/:id` | Wajib | Tidak | Semua | `400`, `401`, `404`, `405` |
| `POST /v2/books`, `PUT /v2/books/:id`, `DELETE /v2/books/:id` | Wajib | Wajib | `admin` | `400`, `401`, `403`, `404`, `405` |
| `GET /v2/loans`, `POST /v2/loans`, `GET /v2/loans/:id` | Wajib | Wajib | `admin` & `member` (milik sendiri) | `400`, `401`, `403`, `404`, `405` |
| `PUT /v2/loans/:id`, `DELETE /v2/loans/:id` | Wajib | Wajib | `admin` | `400`, `401`, `403`, `404`, `405` |
| `POST /graphql` (Query `books`, `book`) | Wajib | Tidak | Semua | `401` (API Key), `errors` |
| `POST /graphql` (Query `loans`, `Book.loans`) | Wajib | Wajib | `admin` & `member` (milik sendiri) | Field `errors` (`401`) |
| `POST /graphql` (Mutation `createLoan`) | Wajib | Wajib | `admin` & `member` | Field `errors` (`401`) |
| `POST /graphql` (Mutation `addBook`) | Wajib | Wajib | `admin` | Field `errors` (`401`/`403`) |

---

## 6. Dokumentasi OpenAPI & Pengujian Otomatis Postman

1. **Validasi Swagger Editor:** Buka `https://editor.swagger.io`, salin seluruh isi `openapi.yaml` ke panel kiri, dan pastikan spesifikasi tampil bersih tanpa error.
2. **Postman Collection Runner:**
   - Buka Postman $\rightarrow$ klik **Import** $\rightarrow$ pilih file `postman_collection.json`.
   - Pastikan server telah berjalan di `http://localhost:3000` dengan data awal.
   - Buka folder **Pengujian Otomatis (Collection Runner)** $\rightarrow$ klik **Run**.
   - Seluruh skenario `TC1` hingga `TC10` berjalan berurutan dan bersifat *idempotent* (membersihkan kembali data uji pada akhir eksekusi sehingga dapat dijalankan berulang kali dengan hasil 100% lulus).
````

### Langkah 5 — Perintah Git Commit, Merge, & Tag Rilis `v2.0.0` (Cuti)
```bash
git restore data/buku.json data/peminjaman.json
git status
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

## Verifikasi Akhir Riwayat Git (Untuk Screenshot Laporan Bab 7 & Bab 9)

Setelah Tahap 5 selesai, jalankan perintah berikut di terminal:

```bash
git log --oneline --graph --all
git tag
```
