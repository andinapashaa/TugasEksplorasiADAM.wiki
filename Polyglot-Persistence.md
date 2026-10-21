<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Polyglot Persistence</h1>
<p>Polyglot persistence adalah praktik memakai beberapa teknologi penyimpanan dalam satu sistem, masing-masing dipilih sesuai kebutuhan datanya (Fowler, 2011).</p>
<h2>1. Masalah</h2>
<ul>
<li>Satu database untuk semua kebutuhan jarang optimal. Cache butuh kecepatan, katalog butuh skema fleksibel, log butuh tulis besar, rekomendasi butuh penelusuran relasi.</li>
<li>Memaksa satu jenis database menangani semuanya membuat sebagian kebutuhan terpenuhi dengan cara yang tidak efisien.</li>
</ul>
<h2>2. Konsep</h2>
<p>Setiap data disimpan di database yang paling cocok dengan pola aksesnya. Pola yang umum dipakai:</p>
<ul>
<li><strong>Pemisahan menurut pola akses.</strong> Sesi dan cache di key-value, katalog di document, log di column-family, relasi di graph.</li>
<li><strong>Sumber kebenaran tunggal.</strong> Satu database memegang data resmi tiap entitas. Database lain menyimpan salinan turunan.</li>
<li><strong>Cache-aside.</strong> Aplikasi membaca cache lebih dulu. Jika kosong, data diambil dari database utama lalu disimpan ke cache dengan masa berlaku.</li>
</ul>
<h2>3. Contoh: toko online (hipotetis)</h2>
<p>Contoh ini hipotetis dan bukan deskripsi sistem perusahaan tertentu.</p>

Kebutuhan | Database | Alasan
-- | -- | --
Keranjang, cache produk, peringkat | Key-value (Redis) | Akses lewat kunci, cepat, ada TTL
Katalog produk | Document (MongoDB) | Atribut tiap produk berbeda
Riwayat pesanan dan log klik | Column-family (Cassandra) | Tulis besar, query per pengguna atau per produk
Rekomendasi | Graph (Neo4j) | Penelusuran relasi pengguna dan produk


<ul>
<li>Tidak ada transaksi ACID yang menjangkau beberapa database berbeda. Pada sistem produksi, ini ditangani dengan pola Saga atau Outbox.</li>
<li>Jika data kecil, tim kecil, atau kebutuhan utamanya transaksi kuat lintas entitas, satu database relasional biasanya lebih sederhana dan cukup.</li>
</ul>
<h2>6. Referensi</h2>
<ul>
<li>Fowler (2011), Polyglot Persistence. Sadalage dan Fowler (2012), NoSQL Distilled. Lihat <a href="https://claude.ai/chat/Referensi">Referensi</a>.</li>
</ul>
<p><a href="https://claude.ai/chat/Home">Home</a> | <a href="https://claude.ai/chat/Graph">Sebelumnya: Graph</a> | <a href="https://claude.ai/chat/Referensi">Referensi</a></p></body></html><!--EndFragment-->
</body>
</html># Polyglot Persistence

Polyglot persistence adalah praktik memakai beberapa teknologi penyimpanan dalam satu sistem, masing-masing dipilih sesuai kebutuhan datanya (Fowler, 2011).

## 1. Masalah

- Satu database untuk semua kebutuhan jarang optimal. Cache butuh kecepatan, katalog butuh skema fleksibel, log butuh tulis besar, rekomendasi butuh penelusuran relasi.
- Memaksa satu jenis database menangani semuanya membuat sebagian kebutuhan terpenuhi dengan cara yang tidak efisien.

## 2. Konsep

Setiap data disimpan di database yang paling cocok dengan pola aksesnya. Pola yang umum dipakai:

- **Pemisahan menurut pola akses.** Sesi dan cache di key-value, katalog di document, log di column-family, relasi di graph.
- **Sumber kebenaran tunggal.** Satu database memegang data resmi tiap entitas. Database lain menyimpan salinan turunan.
- **Cache-aside.** Aplikasi membaca cache lebih dulu. Jika kosong, data diambil dari database utama lalu disimpan ke cache dengan masa berlaku.

## 3. Contoh: toko online (hipotetis)

Contoh ini hipotetis dan bukan deskripsi sistem perusahaan tertentu.

| Kebutuhan | Database | Alasan |
| --- | --- | --- |
| Keranjang, cache produk, peringkat | Key-value (Redis) | Akses lewat kunci, cepat, ada TTL |
| Katalog produk | Document (MongoDB) | Atribut tiap produk berbeda |
| Riwayat pesanan dan log klik | Column-family (Cassandra) | Tulis besar, query per pengguna atau per produk |
| Rekomendasi | Graph (Neo4j) | Penelusuran relasi pengguna dan produk |

```mermaid
flowchart LR
  U["Pengguna"] --> A["Aplikasi"]
  A -->|"keranjang, cache"| R[("Redis")]
  A -->|"katalog"| M[("MongoDB")]
  A -->|"pesanan, log klik"| C[("Cassandra")]
  A -->|"relasi pembelian"| G[("Neo4j")]
  G -->|"rekomendasi"| A
```

Saat checkout, aplikasi membaca keranjang dari Redis, mengambil harga dari MongoDB, menyimpan pesanan ke Cassandra, membuat relasi pembelian di Neo4j, lalu mengosongkan keranjang. Sumber kebenaran pesanan adalah Cassandra. Neo4j hanya turunan untuk rekomendasi.

## 4. Contoh dari makalah rujukan

- Dynamo dirancang untuk layanan Amazon yang membutuhkan ketersediaan tinggi, salah satunya keranjang belanja (DeCandia dkk., 2007).
- Bigtable dipakai oleh banyak produk Google, antara lain Google Analytics dan Google Earth (Chang dkk., 2006).
- Cassandra awalnya dikembangkan di Facebook untuk fitur pencarian kotak masuk (Lakshman dan Malik, 2010).

## 5. Tantangan dan perbandingan

| Aspek | Satu database | Polyglot persistence |
| --- | --- | --- |
| Kecocokan dengan pola akses | Kompromi | Disesuaikan per kebutuhan |
| Konsistensi | Transaksi ACID dalam satu sistem | Konsistensi akhir antar database |
| Operasional | Satu sistem untuk dipantau dan di-backup | Beberapa sistem, keahlian lebih beragam |

- Tidak ada transaksi ACID yang menjangkau beberapa database berbeda. Pada sistem produksi, ini ditangani dengan pola Saga atau Outbox.
- Jika data kecil, tim kecil, atau kebutuhan utamanya transaksi kuat lintas entitas, satu database relasional biasanya lebih sederhana dan cukup.

## 6. [Referensi](https://claude.ai/chat/Referensi)

- Fowler (2011), Polyglot Persistence. Sadalage dan Fowler (2012), NoSQL Distilled. Lihat [Referensi](Referensi).

[[Home](https://claude.ai/chat/Home)](Home) | [[Sebelumnya: Graph](https://claude.ai/chat/Graph)](Graph) | [[Referensi](https://claude.ai/chat/Referensi)](Referensi)