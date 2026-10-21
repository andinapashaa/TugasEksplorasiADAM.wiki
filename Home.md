<html>
<body>
<!--StartFragment--><html><head></head><body><h1>NoSQL Database Architecture</h1>
<p>Wiki ini membahas empat model database NoSQL (key-value, document, column-family, graph) dan cara memadukannya dalam satu sistem (polyglot persistence). Tiap halaman menjawab satu masalah yang muncul dari halaman sebelumnya, jadi sebaiknya dibaca berurutan.</p>
<h2>Ringkasan topik</h2>

Halaman | Masalah yang dijawab | Contoh produk
-- | -- | --
Key-Value | Data perlu dibaca dan ditulis sangat cepat lewat satu kunci | Redis, DynamoDB
Document | Atribut data berbeda-beda dan skema tabel terlalu kaku | MongoDB, CouchDB
Column-Family | Penulisan volume besar yang harus tersebar di banyak node | Cassandra, HBase
Graph | Relasi antar data adalah inti pertanyaannya | Neo4j
Polyglot Persistence | Satu aplikasi membutuhkan beberapa pola akses sekaligus | Gabungan di atas


<h2>Alur pikir</h2>
<pre><code class="language-mermaid">flowchart LR
  A["Key-Value&lt;br/&gt;akses lewat kunci"] --&gt; B["Document&lt;br/&gt;skema fleksibel"]
  B --&gt; C["Column-Family&lt;br/&gt;tulis volume besar"]
  C --&gt; D["Graph&lt;br/&gt;relasi sebagai inti"]
  D --&gt; E["Polyglot Persistence&lt;br/&gt;memadukan semuanya"]
</code></pre>
<h2>Cara membaca</h2>
<ul>
<li>Mulai dari <a href="https://claude.ai/chat/Key-Value">Key-Value</a> dan lanjut sesuai urutan di tabel.</li>
<li>Setiap halaman berisi masalah, konsep, arsitektur, contoh, dan perbandingan.</li>
<li>Semua sumber ada di halaman <a href="https://claude.ai/chat/Referensi">Referensi</a>.</li>
</ul>
<p><a href="https://claude.ai/chat/Key-Value">Mulai: Key-Value</a> | <a href="https://claude.ai/chat/Referensi">Referensi</a></p></body></html><!--EndFragment-->
</body>
</html># NoSQL Database Architecture

Wiki ini membahas empat model database NoSQL (key-value, document, column-family, graph) dan cara memadukannya dalam satu sistem (polyglot persistence). Tiap halaman menjawab satu masalah yang muncul dari halaman sebelumnya, jadi sebaiknya dibaca berurutan.

## Ringkasan topik

| Halaman | Masalah yang dijawab | Contoh produk |
| --- | --- | --- |
| [[Key-Value](https://claude.ai/chat/Key-Value)](Key-Value) | Data perlu dibaca dan ditulis sangat cepat lewat satu kunci | Redis, DynamoDB |
| [[Document](https://claude.ai/chat/Document)](Document) | Atribut data berbeda-beda dan skema tabel terlalu kaku | MongoDB, CouchDB |
| [[Column-Family](https://claude.ai/chat/Column-Family)](Column-Family) | Penulisan volume besar yang harus tersebar di banyak node | Cassandra, HBase |
| [[Graph](https://claude.ai/chat/Graph)](Graph) | Relasi antar data adalah inti pertanyaannya | Neo4j |
| [[Polyglot Persistence](https://claude.ai/chat/Polyglot-Persistence)](Polyglot-Persistence) | Satu aplikasi membutuhkan beberapa pola akses sekaligus | Gabungan di atas |

## Alur pikir

```mermaid
flowchart LR
  A["Key-Value<br/>akses lewat kunci"] --> B["Document<br/>skema fleksibel"]
  B --> C["Column-Family<br/>tulis volume besar"]
  C --> D["Graph<br/>relasi sebagai inti"]
  D --> E["Polyglot Persistence<br/>memadukan semuanya"]
```

## Cara membaca

- Mulai dari [[Key-Value](https://claude.ai/chat/Key-Value)](Key-Value) dan lanjut sesuai urutan di tabel.
- Setiap halaman berisi masalah, konsep, arsitektur, contoh, dan perbandingan.
- Semua sumber ada di halaman [[Referensi](https://claude.ai/chat/Referensi)](Referensi).

[[Mulai: Key-Value](https://claude.ai/chat/Key-Value)](Key-Value) | [[Referensi](https://claude.ai/chat/Referensi)](Referensi)