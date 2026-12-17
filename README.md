# Sharded E-Commerce
### Aplikasi E-Commerce dengan Basis Data Terdistribusi menggunakan PostgreSQL

**Dokumentasi proyek — Harits Hardiansyah**  
NIM: `2330511104` · Kelas: `7C`

Proyek ini merupakan aplikasi REST API e-commerce yang menerapkan **horizontal sharding pada PostgreSQL 16**. Sistem menjalankan tiga database shard, satu database koordinator untuk pencatatan transaksi, dan satu layanan API berbasis Node.js serta Express. Seluruh layanan dikelola menggunakan Docker Compose.

Fokus implementasi meliputi pembagian data pelanggan dan transaksi, replikasi katalog produk, query lintas shard, agregasi terdistribusi, serta transaksi atomik menggunakan **Two-Phase Commit (2PC)**.

> **Ringkasan pengujian:** 25 skenario pengujian kegagalan dinyatakan lulus. Pada benchmark di satu laptop, query satu shard mencapai sekitar 758 req/s pada konfigurasi tiga shard, sedangkan scatter-gather turun menjadi sekitar 367 req/s. Hasil ini menunjukkan bahwa penambahan shard tidak otomatis meningkatkan kinerja ketika seluruh container masih berbagi sumber daya mesin yang sama.

---

## 1. Gambaran Fitur

| Area | Implementasi |
|---|---|
| Infrastruktur | Tiga shard PostgreSQL 16, satu coordinator, dan satu API dalam Docker Compose |
| Fragmentasi data | `customers`, `orders`, `order_items`, dan `wallet_ledger` dibagi berdasarkan `customer_id` |
| Algoritma routing | Hash FNV-1a dengan operasi modulo jumlah shard |
| Replikasi | Tabel `products` disalin ke seluruh shard |
| Query terarah | Pengambilan data pelanggan dan riwayat pesanan melalui satu shard |
| Query terdistribusi | Scatter-gather dengan penggabungan hasil dan keyset pagination |
| Laporan | Agregasi lintas shard untuk ringkasan, penjualan, kota pelanggan, dan produk teratas |
| Transaksi | Two-Phase Commit untuk transfer saldo, checkout, dan perubahan produk |
| Recovery | Pencatatan keputusan transaksi dan proses pemulihan berkala |
| Evaluasi | Uji kegagalan node serta benchmark konfigurasi 1, 2, dan 3 shard |

## 2. Arsitektur Sistem

Aplikasi terdiri dari lima container. Browser atau klien API hanya berkomunikasi dengan layanan Express. Layanan tersebut menentukan shard tujuan untuk setiap permintaan dan menghubungi database koordinator ketika transaksi 2PC diperlukan.

```text
                         CLIENT
                    Browser / REST API
                            |
                            v
              +-----------------------------+
              |       APP - Node.js         |
              |         Express             |
              |                             |
              |  - Shard router             |
              |  - Scatter-gather           |
              |  - Aggregate merge          |
              |  - 2PC coordinator/recovery |
              +----+---------+---------+----+
                   |         |         |       \
                   v         v         v        v
               +-------+ +-------+ +-------+ +-------------+
               |Shard 1| |Shard 2| |Shard 3| | Coordinator |
               | :5433 | | :5434 | | :5435 | |    :5436    |
               +-------+ +-------+ +-------+ +-------------+
                   \         |         /
                    \        |        /
                 Data fragments and product replicas

                         API :3000
```

| Container | Port host | Fungsi |
|---|---:|---|
| `shard1` | `5433` | Menyimpan bagian data bisnis dan replika produk |
| `shard2` | `5434` | Menyimpan bagian data bisnis dan replika produk |
| `shard3` | `5435` | Menyimpan bagian data bisnis dan replika produk |
| `coordinator` | `5436` | Menyimpan tabel `tx_log` untuk status dan keputusan 2PC |
| `app` | `3000` | REST API, routing shard, agregasi, dan recovery transaksi |

Jumlah shard aktif diatur melalui variabel `SHARD_COUNT` dengan nilai 1, 2, atau 3. Ketiga container database tetap dijalankan, tetapi API hanya menggunakan sejumlah shard sesuai konfigurasi tersebut.

## 3. Strategi Penyimpanan dan Pembagian Data

Empat tabel yang berkaitan dengan aktivitas pelanggan dibagi secara horizontal. Katalog produk direplikasi penuh agar dapat dibaca dari shard mana pun.

| Tabel | Strategi | Dasar penempatan |
|---|---|---|
| `customers` | Fragmentasi horizontal | ID pelanggan (`customer_id`) |
| `orders` | Fragmentasi horizontal turunan | `customer_id` pemilik pesanan |
| `order_items` | Fragmentasi horizontal turunan | Mengikuti shard pesanan |
| `wallet_ledger` | Fragmentasi horizontal turunan | `customer_id` pemilik saldo |
| `products` | Replikasi penuh | Salinan data tersedia pada setiap shard |
| `tx_log` | Penyimpanan terpusat | Database coordinator, bukan shard bisnis |

Penentuan shard menggunakan rumus berikut:

```text
shard = FNV-1a(customer_id) mod jumlah_shard
```

Pendekatan hash dipakai untuk menghindari penumpukan pelanggan baru pada satu shard seperti yang berpotensi terjadi pada pembagian berdasarkan rentang ID. Penempatan pesanan dan item pesanan bersama data pelanggan juga membuat proses join utama dapat dilakukan secara lokal.

Pada data seed yang digunakan dalam laporan, distribusi 10.000 pelanggan adalah sebagai berikut:

| Shard | Pelanggan | Pesanan | Order items | Produk (replika) |
|---|---:|---:|---:|---:|
| `shard1` | 3.341 | 10.126 | 25.417 | 200 |
| `shard2` | 3.315 | 9.779 | 24.560 | 200 |
| `shard3` | 3.344 | 10.095 | 25.215 | 200 |

## 4. Pola Query

### Query satu shard

Jika permintaan membawa ID pelanggan, router menghitung shard tujuan dan mengirim query hanya ke database tersebut. Contohnya:

- `GET /customers/:id`
- `GET /customers/:id/orders`

Riwayat pesanan menggunakan join lokal antara `orders`, `order_items`, dan `products`.

### Scatter-gather

Endpoint `GET /customers` mengirim query secara paralel ke shard aktif. Hasil dari setiap shard kemudian digabungkan, diurutkan berdasarkan ID, dan dipotong sesuai batas data yang diminta.

Paginasi menggunakan parameter `after` sebagai penanda ID terakhir yang telah diterima. Dengan pendekatan keyset pagination, setiap shard mengambil baris dengan ID lebih besar dari penanda tersebut.

Perilaku ketika sebagian shard tidak tersedia:

- `strict=false` (default): data dari shard yang masih aktif tetap dikirim dan respons diberi penanda `partial`.
- `strict=true`: API mengembalikan status `503` jika ada shard yang gagal dihubungi.

### Replikasi produk

Permintaan baca produk diarahkan ke replika secara bergiliran (*round-robin*). Jika replika yang dipilih tidak dapat diakses, API mencoba replika lain yang tersedia. Perubahan data produk menggunakan mekanisme 2PC agar penulisan ke seluruh replika tetap atomik.

### Agregasi lintas shard

Endpoint laporan menjalankan perhitungan parsial pada setiap shard, kemudian menggabungkan hasilnya di API. Operasi yang digunakan antara lain `SUM`, `COUNT`, dan perhitungan rata-rata dari nilai agregat.

## 5. Transaksi Two-Phase Commit

Operasi yang melibatkan lebih dari satu shard menggunakan protokol **Two-Phase Commit (2PC)**. Tujuannya adalah mencegah kondisi ketika hanya sebagian database yang menyelesaikan transaksi.

Alur umumnya:

1. **Prepare:** coordinator meminta setiap participant menyiapkan transaksi menggunakan `PREPARE TRANSACTION`.
2. **Decision:** coordinator mencatat keputusan commit atau abort pada tabel `tx_log`.
3. **Commit/rollback:** keputusan diterapkan ke participant yang terlibat.
4. **Recovery:** proses recovery memeriksa transaksi yang belum selesai dan melanjutkan berdasarkan keputusan yang tersimpan.

Operasi yang menggunakan mekanisme ini:

- `POST /transfers` — pemindahan saldo antar pelanggan.
- `POST /orders` — proses checkout.
- `PUT /products/:id` — pembaruan data produk pada seluruh replika.

Database coordinator menyimpan log keputusan transaksi secara terpisah dari shard bisnis.

## 6. Menjalankan Proyek

### Persyaratan

- Docker Desktop pada Windows/macOS, atau Docker Engine dengan Docker Compose v2 pada Linux.
- Node.js versi 20 atau lebih baru pada komputer host untuk menjalankan skrip benchmark dan pengujian.
- Port `3000` dan `5433`–`5436` tersedia.

### Menyalakan layanan

Jalankan perintah berikut dari direktori utama repositori:

```bash
docker compose up -d --build
```

### Mengisi data contoh

```bash
docker compose exec app node scripts/seed.js
```

Skrip seed secara default menyiapkan data contoh berupa 10.000 pelanggan, 200 produk, dan 30.000 pesanan.

### Memeriksa API

```bash
curl http://localhost:3000/health
curl http://localhost:3000/customers/7
curl http://localhost:3000/customers
curl http://localhost:3000/products
curl http://localhost:3000/reports/summary
```

Antarmuka web tersedia melalui `http://localhost:3000/`. Daftar endpoint API dapat dilihat di `http://localhost:3000/api`.

## 7. Mengatur Jumlah Shard

Pengujian membandingkan konfigurasi satu, dua, dan tiga shard. Contoh berikut menggunakan PowerShell untuk mengaktifkan dua shard:

```powershell
$env:SHARD_COUNT=2
docker compose up -d --no-deps --force-recreate app
docker compose exec app node scripts/seed.js
```

Untuk konfigurasi satu atau tiga shard, ubah nilai `SHARD_COUNT` menjadi `1` atau `3`, lalu jalankan ulang API dan seed data. Data perlu di-seed ulang agar pembagiannya sesuai jumlah shard aktif.

## 8. Benchmark

Benchmark dijalankan menggunakan `autocannon` untuk tiga jenis akses:

1. `GET /customers/7` — query yang diarahkan ke satu shard.
2. `GET /customers` — query scatter-gather.
3. `GET /products` — pembacaan data dari replika.

Pasang dependensi dan jalankan skrip:

```bash
npm install
node scripts/benchmark.js
```

Skrip menjalankan konfigurasi 1, 2, dan 3 shard. Setiap skenario menggunakan 20 koneksi selama 15 detik setelah pemanasan 5 detik.

### Hasil benchmark

Angka berikut merupakan hasil pengujian yang dicantumkan pada laporan proyek.

| Endpoint | Jumlah shard | Throughput (req/s) | Latensi rata-rata (ms) |
|---|---:|---:|---:|
| `GET /customers/7` | 1 | 692,47 | 28,29 |
| `GET /customers/7` | 2 | 759,94 | 25,79 |
| `GET /customers/7` | 3 | 758,27 | 25,87 |
| `GET /customers` | 1 | 541,21 | 36,47 |
| `GET /customers` | 2 | 473,34 | 41,74 |
| `GET /customers` | 3 | 367,20 | 53,99 |
| `GET /products` | 1 | 653,07 | 30,10 |
| `GET /products` | 2 | 631,80 | 31,15 |
| `GET /products` | 3 | 609,47 | 32,32 |

Pengujian memperlihatkan bahwa query satu shard relatif stabil ketika jumlah shard bertambah. Sebaliknya, scatter-gather membutuhkan penggabungan hasil dari lebih banyak database sehingga throughput menurun dan latensi meningkat. Karena semua container berjalan pada satu laptop, penambahan shard juga tidak menambah kapasitas CPU, memori, atau disk secara keseluruhan.

Hasil benchmark disimpan pada direktori `results/`, termasuk ringkasan Markdown, JSON, CSV, dan data mentah autocannon.

## 9. Pengujian Kegagalan Node

Jalankan skrip berikut untuk menguji perilaku sistem saat shard atau coordinator mengalami gangguan:

```bash
node scripts/failure-test.js
```

Pengujian mencakup kondisi shard mati, pembacaan parsial, mode strict, failover replika, kegagalan saat prepare, crash coordinator sebelum maupun sesudah keputusan, restart participant yang masih berstatus prepared, serta pemeriksaan invarian total saldo.

Berdasarkan laporan proyek, **25 skenario pengujian dinyatakan lulus**. Hasil lengkap tersedia pada:

```text
results/failure-test.md
```

Uji manual untuk melihat perilaku ketika salah satu shard dihentikan:

```bash
docker compose stop shard2

curl http://localhost:3000/customers
curl "http://localhost:3000/customers?strict=true"
curl http://localhost:3000/products

docker compose start shard2
```

## 10. Endpoint API

| Method | Endpoint | Kegunaan |
|---|---|---|
| `GET` | `/health` | Status shard dan coordinator |
| `GET` | `/customers/:id` | Mengambil pelanggan dari satu shard |
| `GET` | `/customers/:id/orders` | Riwayat pesanan pelanggan |
| `GET` | `/customers` | Daftar pelanggan dengan scatter-gather |
| `POST` | `/customers` | Membuat data pelanggan |
| `GET` | `/products` | Membaca katalog dari replika |
| `GET` | `/products/:id/replicas` | Membandingkan data produk pada replika |
| `PUT` | `/products/:id` | Memperbarui produk menggunakan 2PC |
| `POST` | `/transfers` | Transfer saldo menggunakan 2PC |
| `POST` | `/orders` | Checkout menggunakan 2PC |
| `GET` | `/reports/summary` | Ringkasan data lintas shard |
| `GET` | `/reports/sales-by-category` | Ringkasan penjualan per kategori |
| `GET` | `/reports/customers-by-city` | Agregasi pelanggan per kota |
| `GET` | `/reports/top-products` | Daftar produk teratas |
| `GET` | `/transactions` | Daftar log transaksi 2PC |
| `GET` | `/transactions/:txid` | Detail transaksi |
| `POST` | `/admin/recover` | Menjalankan recovery 2PC |
| `GET` | `/admin/route/:customerId` | Melihat shard tujuan suatu pelanggan |

Untuk simulasi kegagalan 2PC, endpoint transfer atau checkout mendukung parameter simulasi seperti `crash_after_prepare`, `crash_after_decision`, dan `fail_on_last_shard` sesuai implementasi aplikasi.

## 11. Struktur Direktori

```text
.
├── docker-compose.yml
├── app/
│   ├── Dockerfile
│   ├── sql/
│   │   ├── shard-schema.sql
│   │   └── coordinator-schema.sql
│   ├── src/
│   │   ├── index.js
│   │   ├── config.js
│   │   ├── db.js
│   │   ├── shardRouter.js
│   │   ├── routes/
│   │   │   ├── customers.js
│   │   │   ├── products.js
│   │   │   ├── reports.js
│   │   │   └── transactions.js
│   │   └── tx/
│   │       └── twoPhaseCommit.js
│   └── scripts/
│       └── seed.js
├── scripts/
│   ├── benchmark.js
│   ├── failure-test.js
│   ├── demo.js
│   └── post.js
└── results/
    ├── benchmark-summary.md
    ├── benchmark-summary.json
    ├── benchmark-summary.csv
    ├── failure-test.md
    └── raw/
```

## 12. Catatan Teknis dan Batasan

- Jika port yang digunakan sudah terpakai, sesuaikan pemetaan port pada `docker-compose.yml`.
- Perintah `docker compose down -v` menghapus container beserta volume data database.
- Algoritma hash modulo membuat penambahan shard memerlukan pemindahan data. Pada proyek ini pembagian ulang dilakukan melalui proses seed.
- Coordinator 2PC masih menjadi titik kegagalan tunggal untuk transaksi lintas shard.
- Agregasi lintas shard belum menggunakan snapshot global, sehingga hasil dapat sedikit berbeda apabila transaksi berlangsung bersamaan.
- Benchmark dilakukan pada satu laptop; hasilnya tidak dapat langsung dianggap sebagai gambaran kinerja ketika setiap shard berada pada server terpisah.

---

**Dokumentasi ini mengikuti konfigurasi, endpoint, dan hasil pengujian yang dicantumkan dalam laporan proyek.** Pastikan isi repositori, skrip, serta hasil pengujian yang diunggah memang sesuai dengan implementasi yang dijalankan.
