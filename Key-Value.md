<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Key-Value</h1>
<p>Key-value store menyimpan data sebagai pasangan kunci dan nilai. Satu-satunya cara mengambil data adalah lewat kuncinya, dan karena itulah ia bisa sangat cepat.</p>
<h2>1. Masalah</h2>
<ul>
<li>Keranjang belanja, sesi login, dan cache dibaca berulang kali dalam satu detik.</li>
<li>Query SQL lengkap untuk pencarian sederhana berdasarkan satu ID terlalu berat dan lambat.</li>
</ul>
<h2>2. Konsep</h2>
<ul>
<li>Operasi dasarnya hanya <code>GET</code>, <code>SET</code>, dan <code>DELETE</code> berdasarkan kunci.</li>
<li>Nilai bisa berupa teks biasa, atau struktur data seperti hash, list, dan sorted set (pada Redis).</li>
<li>Data boleh diberi masa berlaku (TTL) sehingga hilang sendiri, cocok untuk cache dan keranjang.</li>
</ul>
<h2>3. Arsitektur</h2>
<p>Dynamo (DeCandia dkk., 2007) menjadi acuan klasik untuk key-value terdistribusi:</p>
<ul>
<li>Data dibagi ke banyak node dengan <strong>consistent hashing</strong>.</li>
<li>Tiap data direplikasi ke N node.</li>
<li>Versi data dilacak dengan <strong>vector clock</strong>.</li>
<li>Pembacaan dan penulisan memakai <strong>quorum</strong> (R dan W), sehingga tingkat konsistensi dapat diatur.</li>
<li>Pilihan desainnya: ketersediaan tinggi dengan <strong>konsistensi akhir</strong> (eventual consistency).</li>
</ul>
<p>Redis menempuh jalur lain: data disimpan di memori sehingga latensinya sangat rendah, dan persistensi ke disk bersifat opsional.</p>
<pre><code class="language-mermaid">flowchart LR
  K["Kunci&lt;br/&gt;cart:andi"] --&gt; H["hash(kunci)"]
  H --&gt; N1["Node 1&lt;br/&gt;salinan utama"]
  N1 --&gt;|"replikasi"| N2["Node 2&lt;br/&gt;replika"]
  N1 --&gt;|"replikasi"| N3["Node 3&lt;br/&gt;replika"]
</code></pre>
<h2>4. Contoh</h2>
<p>Keranjang belanja di Redis:</p>
<pre><code class="language-text">HINCRBY cart:andi LAP-01 1
EXPIRE cart:andi 86400
HGETALL cart:andi
ZINCRBY top:views 1 LAP-01
</code></pre>
<p>Keranjang disimpan sebagai hash, kedaluwarsa dalam 24 jam, dan sorted set <code>top:views</code> menjaga peringkat produk yang sering dilihat.</p>
<h2>5. Perbandingan</h2>

Aspek | Kelebihan | Keterbatasan
-- | -- | --
Kecepatan | Akses lewat kunci sangat cepat | Hanya bisa lewat kunci
Query | Sederhana dan mudah diprediksi | Tidak bisa mencari berdasarkan isi nilai
Skala | Mudah dibagi ke banyak node | Konsistensi biasanya akhir, bukan langsung


<h2>6. Referensi</h2>
<ul>
<li>DeCandia dkk. (2007), Dynamo. Lihat <a href="https://claude.ai/chat/Referensi">Referensi</a>.</li>
</ul>
<p><a href="https://claude.ai/chat/Home">Home</a> | <a href="https://claude.ai/chat/Document">Berikutnya: Document</a> | <a href="https://claude.ai/chat/Referensi">Referensi</a></p></body></html><!--EndFragment-->
</body>
</html># Key-Value

Key-value store menyimpan data sebagai pasangan kunci dan nilai. Satu-satunya cara mengambil data adalah lewat kuncinya, dan karena itulah ia bisa sangat cepat.

## 1. Masalah

- Keranjang belanja, sesi login, dan cache dibaca berulang kali dalam satu detik.
- Query SQL lengkap untuk pencarian sederhana berdasarkan satu ID terlalu berat dan lambat.

## 2. Konsep

- Operasi dasarnya hanya `GET`, `SET`, dan `DELETE` berdasarkan kunci.
- Nilai bisa berupa teks biasa, atau struktur data seperti hash, list, dan sorted set (pada Redis).
- Data boleh diberi masa berlaku (TTL) sehingga hilang sendiri, cocok untuk cache dan keranjang.

## 3. Arsitektur

Dynamo (DeCandia dkk., 2007) menjadi acuan klasik untuk key-value terdistribusi:

- Data dibagi ke banyak node dengan **consistent hashing**.
- Tiap data direplikasi ke N node.
- Versi data dilacak dengan **vector clock**.
- Pembacaan dan penulisan memakai **quorum** (R dan W), sehingga tingkat konsistensi dapat diatur.
- Pilihan desainnya: ketersediaan tinggi dengan **konsistensi akhir** (eventual consistency).

Redis menempuh jalur lain: data disimpan di memori sehingga latensinya sangat rendah, dan persistensi ke disk bersifat opsional.

```mermaid
flowchart LR
  K["Kunci<br/>cart:andi"] --> H["hash(kunci)"]
  H --> N1["Node 1<br/>salinan utama"]
  N1 -->|"replikasi"| N2["Node 2<br/>replika"]
  N1 -->|"replikasi"| N3["Node 3<br/>replika"]
```

## 4. Contoh

Keranjang belanja di Redis:

```text
HINCRBY cart:andi LAP-01 1
EXPIRE cart:andi 86400
HGETALL cart:andi
ZINCRBY top:views 1 LAP-01
```

Keranjang disimpan sebagai hash, kedaluwarsa dalam 24 jam, dan sorted set `top:views` menjaga peringkat produk yang sering dilihat.

## 5. Perbandingan

| Aspek | Kelebihan | Keterbatasan |
| --- | --- | --- |
| Kecepatan | Akses lewat kunci sangat cepat | Hanya bisa lewat kunci |
| Query | Sederhana dan mudah diprediksi | Tidak bisa mencari berdasarkan isi nilai |
| Skala | Mudah dibagi ke banyak node | Konsistensi biasanya akhir, bukan langsung |

## 6. [Referensi](https://claude.ai/chat/Referensi)

- DeCandia dkk. (2007), Dynamo. Lihat [Referensi](Referensi).

[[Home](https://claude.ai/chat/Home)](Home) | [[Berikutnya: Document](https://claude.ai/chat/Document)](Document) | [[Referensi](https://claude.ai/chat/Referensi)](Referensi)