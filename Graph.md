<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Graph</h1>
<p>Graph database menyimpan data sebagai node dan relasi. Relasi diperlakukan sebagai data utama, bukan sekadar kunci asing.</p>
<h2>1. Masalah</h2>
<ul>
<li>Fitur "pelanggan yang membeli ini juga membeli" membutuhkan penelusuran pengguna, produk, pengguna lain, lalu produk lain.</li>
<li>Di SQL, pertanyaan itu berarti join berantai antar tabel yang makin berat ketika data bertambah.</li>
</ul>
<h2>2. Konsep</h2>
<ul>
<li>Model <strong>property graph</strong>: node dan relasi sama-sama bisa memiliki properti.</li>
<li>Relasi punya arah dan jenis, misalnya <code>BOUGHT</code>.</li>
<li>Bahasa query Cypher (pada Neo4j) menulis pola graph secara deklaratif.</li>
</ul>
<h2>3. Arsitektur</h2>
<p>Neo4j menyimpan relasi sehingga penelusuran dari satu node ke tetangganya tidak memerlukan pencarian indeks global. Istilahnya <strong>index-free adjacency</strong> (Robinson dkk., 2015). Akibatnya, query dua atau tiga langkah tetap murah.</p>
<pre><code class="language-mermaid">flowchart LR
  Andi["Andi"] --&gt;|"BOUGHT"| Laptop["Laptop"]
  Budi["Budi"] --&gt;|"BOUGHT"| Laptop
  Budi --&gt;|"BOUGHT"| Mouse["Mouse"]
  Dina["Dina"] --&gt;|"BOUGHT"| Laptop
  Dina -.-&gt;|"rekomendasi"| Mouse
</code></pre>
<p>Dina membeli laptop. Budi juga membeli laptop dan mouse, jadi mouse direkomendasikan untuk Dina.</p>
<h2>4. Contoh</h2>
<pre><code class="language-text">MATCH (u:User {id: $uid})-[:BOUGHT]-&gt;(:Product)&lt;-[:BOUGHT]-(other:User)-[:BOUGHT]-&gt;(rec:Product)
WHERE other &lt;&gt; u AND NOT (u)-[:BOUGHT]-&gt;(rec)
RETURN rec.sku AS sku, count(DISTINCT other) AS score
ORDER BY score DESC, sku ASC
LIMIT $k
</code></pre>
<p>Query ini mencari produk yang dibeli pengguna lain yang punya kesamaan belanja, dan belum dibeli oleh pengguna ini, diurutkan menurut jumlah pengguna yang membelinya.</p>
<h2>5. Perbandingan</h2>

Aspek | Kelebihan | Keterbatasan
-- | -- | --
Relasi | Penelusuran beberapa langkah tetap murah | Kurang cocok untuk agregasi massal sederhana
Query | Pola relasi ditulis jelas | Perlu belajar bahasa query khusus
Skala | Cocok untuk data dengan banyak relasi | Membagi graph ke banyak mesin lebih rumit karena relasi melintasi partisi


<p>Contoh penggunaan yang umum: rekomendasi, deteksi fraud, dan jejaring sosial.</p>
<h2>6. Referensi</h2>
<ul>
<li>Robinson dkk. (2015), Graph Databases. Lihat <a href="https://claude.ai/chat/Referensi">Referensi</a>.</li>
</ul>
<p><a href="https://claude.ai/chat/Home">Home</a> | <a href="https://claude.ai/chat/Column-Family">Sebelumnya: Column-Family</a> | <a href="https://claude.ai/chat/Polyglot-Persistence">Berikutnya: Polyglot Persistence</a> | <a href="https://claude.ai/chat/Referensi">Referensi</a></p></body></html><!--EndFragment-->
</body>
</html># Graph

Graph database menyimpan data sebagai node dan relasi. Relasi diperlakukan sebagai data utama, bukan sekadar kunci asing.

## 1. Masalah

- Fitur "pelanggan yang membeli ini juga membeli" membutuhkan penelusuran pengguna, produk, pengguna lain, lalu produk lain.
- Di SQL, pertanyaan itu berarti join berantai antar tabel yang makin berat ketika data bertambah.

## 2. Konsep

- Model **property graph**: node dan relasi sama-sama bisa memiliki properti.
- Relasi punya arah dan jenis, misalnya `BOUGHT`.
- Bahasa query Cypher (pada Neo4j) menulis pola graph secara deklaratif.

## 3. Arsitektur

Neo4j menyimpan relasi sehingga penelusuran dari satu node ke tetangganya tidak memerlukan pencarian indeks global. Istilahnya **index-free adjacency** (Robinson dkk., 2015). Akibatnya, query dua atau tiga langkah tetap murah.

```mermaid
flowchart LR
  Andi["Andi"] -->|"BOUGHT"| Laptop["Laptop"]
  Budi["Budi"] -->|"BOUGHT"| Laptop
  Budi -->|"BOUGHT"| Mouse["Mouse"]
  Dina["Dina"] -->|"BOUGHT"| Laptop
  Dina -.->|"rekomendasi"| Mouse
```

Dina membeli laptop. Budi juga membeli laptop dan mouse, jadi mouse direkomendasikan untuk Dina.

## 4. Contoh

```text
MATCH (u:User {id: $uid})-[:BOUGHT]->(:Product)<-[:BOUGHT]-(other:User)-[:BOUGHT]->(rec:Product)
WHERE other <> u AND NOT (u)-[:BOUGHT]->(rec)
RETURN rec.sku AS sku, count(DISTINCT other) AS score
ORDER BY score DESC, sku ASC
LIMIT $k
```

Query ini mencari produk yang dibeli pengguna lain yang punya kesamaan belanja, dan belum dibeli oleh pengguna ini, diurutkan menurut jumlah pengguna yang membelinya.

## 5. Perbandingan

| Aspek | Kelebihan | Keterbatasan |
| --- | --- | --- |
| Relasi | Penelusuran beberapa langkah tetap murah | Kurang cocok untuk agregasi massal sederhana |
| Query | Pola relasi ditulis jelas | Perlu belajar bahasa query khusus |
| Skala | Cocok untuk data dengan banyak relasi | Membagi graph ke banyak mesin lebih rumit karena relasi melintasi partisi |

Contoh penggunaan yang umum: rekomendasi, deteksi fraud, dan jejaring sosial.

## 6. [Referensi](https://claude.ai/chat/Referensi)

- Robinson dkk. (2015), Graph Databases. Lihat [Referensi](Referensi).

[[Home](https://claude.ai/chat/Home)](Home) | [[Sebelumnya: Column-Family](https://claude.ai/chat/Column-Family)](Column-Family) | [[Berikutnya: Polyglot Persistence](https://claude.ai/chat/Polyglot-Persistence)](Polyglot-Persistence) | [[Referensi](https://claude.ai/chat/Referensi)](Referensi)