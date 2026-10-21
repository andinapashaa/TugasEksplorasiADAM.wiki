<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Document</h1>
<p>Document store menyimpan data sebagai dokumen JSON atau BSON yang bisa bersarang. Skemanya fleksibel, jadi tiap dokumen boleh punya atribut berbeda.</p>
<h2>1. Masalah</h2>
<ul>
<li>Produk punya atribut berbeda: laptop punya RAM, mouse punya DPI, baju punya ukuran.</li>
<li>Pada tabel relasional, semua atribut itu menjadi kolom yang banyak kosong, atau harus dipecah ke banyak tabel dan sering diubah lewat migrasi skema.</li>
</ul>
<h2>2. Konsep</h2>
<ul>
<li>Dokumen disimpan dalam <strong>koleksi</strong>, mirip tabel tetapi tanpa skema yang dipaksakan.</li>
<li>Dokumen boleh bersarang (objek di dalam objek, atau daftar di dalam dokumen).</li>
<li>Query dapat memakai isi dokumen, dan indeks sekunder tersedia.</li>
</ul>
<h2>3. Arsitektur</h2>
<p>MongoDB menjaga ketersediaan lewat <strong>replica set</strong> (satu primary dan beberapa secondary) dan menskalakan data lewat <strong>sharding</strong> berdasarkan shard key.</p>
<pre><code class="language-mermaid">flowchart LR
  APP["Aplikasi"] --&gt;|"tulis dan baca"| P["Primary"]
  P --&gt;|"replikasi"| S1["Secondary 1"]
  P --&gt;|"replikasi"| S2["Secondary 2"]
</code></pre>
<h2>4. Contoh</h2>
<p>Dua produk dengan atribut berbeda dalam satu koleksi, tanpa migrasi skema:</p>
<pre><code class="language-json">{ "sku": "LAP-01", "category": "laptop", "price": 9500000,
  "attrs": { "ram_gb": 16, "storage_gb": 512 } }

{ "sku": "MSE-01", "category": "aksesoris", "price": 150000,
  "attrs": { "dpi": 1600, "warna": "hitam" } }
</code></pre>
<p>Query produk aksesoris dengan harga paling murah, dan rata-rata harga per kategori:</p>
<pre><code class="language-text">db.products.find({ category: "aksesoris", price: { $lte: 200000 } }).sort({ price: 1 })

db.products.aggregate([
  { $group: { _id: "$category", avg_price: { $avg: "$price" } } }
])
</code></pre>
<h2>5. Perbandingan</h2>

Aspek | Tabel relasional | Document store
-- | -- | --
Skema | Kaku, perubahan lewat migrasi | Fleksibel per dokumen
Relasi | Join antar tabel | Ditangani aplikasi atau disematkan dalam dokumen
Duplikasi | Rendah (normalisasi) | Lebih tinggi (data sering disalin)


<p>Keterbatasannya: relasi antar dokumen harus dikelola aplikasi, dan data yang disalin ke banyak dokumen harus dijaga agar tetap konsisten.</p>
<h2>6. Referensi</h2>
<ul>
<li>Cattell (2010) membahas document store sebagai salah satu kelompok utama NoSQL. Lihat <a href="https://claude.ai/chat/Referensi">Referensi</a>.</li>
</ul>
<p><a href="https://claude.ai/chat/Home">Home</a> | <a href="https://claude.ai/chat/Key-Value">Sebelumnya: Key-Value</a> | <a href="https://claude.ai/chat/Column-Family">Berikutnya: Column-Family</a> | <a href="https://claude.ai/chat/Referensi">Referensi</a></p></body></html><!--EndFragment-->
</body>
</html># Document

Document store menyimpan data sebagai dokumen JSON atau BSON yang bisa bersarang. Skemanya fleksibel, jadi tiap dokumen boleh punya atribut berbeda.

## 1. Masalah

- Produk punya atribut berbeda: laptop punya RAM, mouse punya DPI, baju punya ukuran.
- Pada tabel relasional, semua atribut itu menjadi kolom yang banyak kosong, atau harus dipecah ke banyak tabel dan sering diubah lewat migrasi skema.

## 2. Konsep

- Dokumen disimpan dalam **koleksi**, mirip tabel tetapi tanpa skema yang dipaksakan.
- Dokumen boleh bersarang (objek di dalam objek, atau daftar di dalam dokumen).
- Query dapat memakai isi dokumen, dan indeks sekunder tersedia.

## 3. Arsitektur

MongoDB menjaga ketersediaan lewat **replica set** (satu primary dan beberapa secondary) dan menskalakan data lewat **sharding** berdasarkan shard key.

```mermaid
flowchart LR
  APP["Aplikasi"] -->|"tulis dan baca"| P["Primary"]
  P -->|"replikasi"| S1["Secondary 1"]
  P -->|"replikasi"| S2["Secondary 2"]
```

## 4. Contoh

Dua produk dengan atribut berbeda dalam satu koleksi, tanpa migrasi skema:

```json
{ "sku": "LAP-01", "category": "laptop", "price": 9500000,
  "attrs": { "ram_gb": 16, "storage_gb": 512 } }

{ "sku": "MSE-01", "category": "aksesoris", "price": 150000,
  "attrs": { "dpi": 1600, "warna": "hitam" } }
```

Query produk aksesoris dengan harga paling murah, dan rata-rata harga per kategori:

```text
db.products.find({ category: "aksesoris", price: { $lte: 200000 } }).sort({ price: 1 })

db.products.aggregate([
  { $group: { _id: "$category", avg_price: { $avg: "$price" } } }
])
```

## 5. Perbandingan

| Aspek | Tabel relasional | Document store |
| --- | --- | --- |
| Skema | Kaku, perubahan lewat migrasi | Fleksibel per dokumen |
| Relasi | Join antar tabel | Ditangani aplikasi atau disematkan dalam dokumen |
| Duplikasi | Rendah (normalisasi) | Lebih tinggi (data sering disalin) |

Keterbatasannya: relasi antar dokumen harus dikelola aplikasi, dan data yang disalin ke banyak dokumen harus dijaga agar tetap konsisten.

## 6. [Referensi](https://claude.ai/chat/Referensi)

- Cattell (2010) membahas document store sebagai salah satu kelompok utama NoSQL. Lihat [Referensi](Referensi).

[[Home](https://claude.ai/chat/Home)](Home) | [[Sebelumnya: Key-Value](https://claude.ai/chat/Key-Value)](Key-Value) | [[Berikutnya: Column-Family](https://claude.ai/chat/Column-Family)](Column-Family) | [[Referensi](https://claude.ai/chat/Referensi)](Referensi)