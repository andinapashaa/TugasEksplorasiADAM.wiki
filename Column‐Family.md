<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Column-Family</h1>
<p>Column-family store (disebut juga wide-column store) dirancang untuk menulis data dalam jumlah sangat besar yang tersebar di banyak node, seperti log dan riwayat pesanan.</p>
<h2>1. Masalah</h2>
<ul>
<li>Jutaan pesanan dan log klik masuk setiap hari.</li>
<li>Satu server tidak cukup, dan query yang dibutuhkan hampir selalu per pengguna atau per produk pada rentang waktu tertentu.</li>
</ul>
<h2>2. Konsep</h2>
<ul>
<li>Bigtable (Chang dkk., 2006) mendefinisikan tabel sebagai peta terurut multidimensi yang diindeks oleh <strong>row key</strong>, <strong>column key</strong>, dan <strong>timestamp</strong>.</li>
<li>Pada Cassandra, <strong>partition key</strong> menentukan node mana yang menyimpan data, dan <strong>clustering key</strong> menentukan urutan data di dalam partisi.</li>
<li>Tabel dirancang <strong>mengikuti query</strong> (query-first), bukan mengikuti entitas. Tidak ada join.</li>
</ul>
<h2>3. Arsitektur</h2>
<p>Cassandra (Lakshman dan Malik, 2010) menggabungkan model data ala Bigtable dengan distribusi ala Dynamo:</p>
<ul>
<li>Tidak ada node utama. Semua node setara.</li>
<li>Partisi memakai consistent hashing.</li>
<li>Anggota cluster saling mendeteksi lewat protokol <strong>gossip</strong>.</li>
<li>Penulisan masuk ke <strong>commit log</strong> dan <strong>memtable</strong>, lalu dipadatkan ke <strong>SSTable</strong> di disk.</li>
</ul>
<pre><code class="language-mermaid">flowchart LR
  W["Penulisan"] --&gt; CL["Commit log&lt;br/&gt;di disk"]
  W --&gt; MT["Memtable&lt;br/&gt;di memori"]
  MT --&gt;|"flush"| SS["SSTable&lt;br/&gt;di disk"]
</code></pre>
<h2>4. Contoh</h2>
<p>Query yang dibutuhkan: "10 pesanan terbaru milik satu pengguna". Tabelnya dirancang untuk query itu:</p>
<pre><code class="language-text">CREATE TABLE orders_by_user (
  user_id text,
  ordered_at timestamp,
  order_id uuid,
  total int,
  items map&lt;text, int&gt;,
  PRIMARY KEY ((user_id), ordered_at, order_id)
) WITH CLUSTERING ORDER BY (ordered_at DESC, order_id ASC);

SELECT * FROM orders_by_user WHERE user_id = 'andi' LIMIT 10;
</code></pre>
<p>Semua pesanan satu pengguna berada di satu partisi dan sudah terurut dari yang terbaru, sehingga pembacaannya murah.</p>
<h2>5. Perbandingan</h2>

Aspek | Kelebihan | Keterbatasan
-- | -- | --
Penulisan | Sangat besar dan merata ke banyak node | Pola penulisan harus mengikuti partition key
Query | Cepat untuk query yang sudah dirancang | Query baru sering butuh tabel baru
Relasi | Tidak ada join sehingga mudah diskalakan | Data digabung di aplikasi


<h2>6. Referensi</h2>
<ul>
<li>Chang dkk. (2006), Bigtable. Lakshman dan Malik (2010), Cassandra. Lihat <a href="https://claude.ai/chat/Referensi">Referensi</a>.</li>
</ul>
<p><a href="https://claude.ai/chat/Home">Home</a> | <a href="https://claude.ai/chat/Document">Sebelumnya: Document</a> | <a href="https://claude.ai/chat/Graph">Berikutnya: Graph</a> | <a href="https://claude.ai/chat/Referensi">Referensi</a></p></body></html><!--EndFragment-->
</body>
</html># Column-Family

Column-family store (disebut juga wide-column store) dirancang untuk menulis data dalam jumlah sangat besar yang tersebar di banyak node, seperti log dan riwayat pesanan.

## 1. Masalah

- Jutaan pesanan dan log klik masuk setiap hari.
- Satu server tidak cukup, dan query yang dibutuhkan hampir selalu per pengguna atau per produk pada rentang waktu tertentu.

## 2. Konsep

- Bigtable (Chang dkk., 2006) mendefinisikan tabel sebagai peta terurut multidimensi yang diindeks oleh **row key**, **column key**, dan **timestamp**.
- Pada Cassandra, **partition key** menentukan node mana yang menyimpan data, dan **clustering key** menentukan urutan data di dalam partisi.
- Tabel dirancang **mengikuti query** (query-first), bukan mengikuti entitas. Tidak ada join.

## 3. Arsitektur

Cassandra (Lakshman dan Malik, 2010) menggabungkan model data ala Bigtable dengan distribusi ala Dynamo:

- Tidak ada node utama. Semua node setara.
- Partisi memakai consistent hashing.
- Anggota cluster saling mendeteksi lewat protokol **gossip**.
- Penulisan masuk ke **commit log** dan **memtable**, lalu dipadatkan ke **SSTable** di disk.

```mermaid
flowchart LR
  W["Penulisan"] --> CL["Commit log<br/>di disk"]
  W --> MT["Memtable<br/>di memori"]
  MT -->|"flush"| SS["SSTable<br/>di disk"]
```

## 4. Contoh

Query yang dibutuhkan: "10 pesanan terbaru milik satu pengguna". Tabelnya dirancang untuk query itu:

```text
CREATE TABLE orders_by_user (
  user_id text,
  ordered_at timestamp,
  order_id uuid,
  total int,
  items map<text, int>,
  PRIMARY KEY ((user_id), ordered_at, order_id)
) WITH CLUSTERING ORDER BY (ordered_at DESC, order_id ASC);

SELECT * FROM orders_by_user WHERE user_id = 'andi' LIMIT 10;
```

Semua pesanan satu pengguna berada di satu partisi dan sudah terurut dari yang terbaru, sehingga pembacaannya murah.

## 5. Perbandingan

| Aspek | Kelebihan | Keterbatasan |
| --- | --- | --- |
| Penulisan | Sangat besar dan merata ke banyak node | Pola penulisan harus mengikuti partition key |
| Query | Cepat untuk query yang sudah dirancang | Query baru sering butuh tabel baru |
| Relasi | Tidak ada join sehingga mudah diskalakan | Data digabung di aplikasi |

## 6. [Referensi](https://claude.ai/chat/Referensi)

- Chang dkk. (2006), Bigtable. Lakshman dan Malik (2010), Cassandra. Lihat [Referensi](Referensi).

[[Home](https://claude.ai/chat/Home)](Home) | [[Sebelumnya: Document](https://claude.ai/chat/Document)](Document) | [[Berikutnya: Graph](https://claude.ai/chat/Graph)](Graph) | [[Referensi](https://claude.ai/chat/Referensi)](Referensi)