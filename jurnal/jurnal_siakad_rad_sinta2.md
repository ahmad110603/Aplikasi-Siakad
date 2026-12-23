# Rancang Bangun Sistem Informasi Akademik Berbasis Web Menggunakan Metode *Rapid Application Development* (RAD)

**Design and Development of a Web-Based Academic Information System Using the Rapid Application Development (RAD) Method**

> [!IMPORTANT]
> **Catatan Etika Publikasi & Kesiapan *Submit* SINTA 2:** Naskah ini disusun mengikuti struktur IMRaD dan standar penulisan jurnal nasional terakreditasi **SINTA 2** (gaya sitasi IEEE, abstrak dwibahasa, matriks *state-of-the-art*, perancangan UML/ERD, protokol pengujian *Black-Box Equivalence Partitioning*, *System Usability Scale* [SUS], dan ISO/IEC 25010:2023). Seluruh **33 referensi (28 artikel jurnal ilmiah terverifikasi dengan DOI + 1 prosiding internasional + 3 buku/bab seminal + 1 standar ISO)** adalah publikasi nyata yang telah diverifikasi metadatanya. Demi menjaga integritas akademik (*research integrity*), angka hasil empiris lapangan, nama institusi studi kasus, dan tangkapan layar aplikasi ditandai secara eksplisit dengan `[placeholder]` agar Anda menggantinya dengan data pengujian riil sebelum pengiriman ke OJS jurnal tujuan. Panduan pengisian data dan daftar target jurnal SINTA 2 disertakan pada bagian akhir dokumen ini.

---

**Penulis Pertama**$^{1,*}$, **Penulis Kedua**$^{2}$, **Penulis Ketiga**$^{3}$  
$^{1,2,3}$Program Studi `[Nama Program Studi]`, Fakultas `[Nama Fakultas]`, `[Nama Institusi/Universitas]`, `[Kota]`, Indonesia  
Email: `penulis1@institusi.ac.id`$^{1,*}$, `penulis2@institusi.ac.id`$^{2}$, `penulis3@institusi.ac.id`$^{3}$  
`*`Penulis korespondensi (*corresponding author*)

---

## Abstrak

Pengelolaan data akademik yang masih terfragmentasi dan bertumpu pada dokumen manual maupun lembar kerja terpisah berisiko menimbulkan inkonsistensi data, keterlambatan pelaporan, serta rendahnya akurasi pengambilan keputusan di lingkungan institusi pendidikan. Penelitian ini bertujuan merancang dan membangun Sistem Informasi Akademik (SIAKAD) berbasis web menggunakan metode *Rapid Application Development* (RAD) untuk mempercepat siklus pengembangan sekaligus menjaga keselarasan fungsionalitas terhadap kebutuhan pengguna. Metode RAD diterapkan dalam empat fase iteratif dan *time-boxed*, yaitu *requirements planning*, *user design* menggunakan *Joint Application Design* (JAD) dan pemodelan *Unified Modeling Language* (UML), *construction* berbasis arsitektur *Model-View-Controller* (MVC) dengan kontrol akses berbasis peran (*Role-Based Access Control*/RBAC) dan pencatatan jejak audit (*audit trail*), serta *cutover* yang mencakup migrasi data dan pelatihan pengguna. Evaluasi sistem dirancang secara multi-dimensi dengan menggabungkan *Black-Box Testing* teknik *Equivalence Partitioning* untuk validasi fungsional, *System Usability Scale* (SUS) untuk pengukuran kebergunaan kuantitatif, serta karakteristik kualitas terpilih pada standar ISO/IEC 25010:2023. Hasil perancangan menghasilkan arsitektur sistem modular tiga lapis (*three-tier*) dengan `[Jumlah Modul, mis. 8]` modul inti (autentikasi RBAC, manajemen data induk, kurikulum, penjadwalan, pengisian Kartu Rencana Studi/KRS, presensi, penilaian/KHS, dan pelaporan eksekutif) serta skema basis data relasional ternormalisasi dalam bentuk normal ketiga (3NF). Hasil pengujian `[Black-Box EP: X/Y skenario valid, tingkat keberhasilan Z%]`, evaluasi SUS oleh `[N]` responden menghasilkan skor rata-rata `[Skor SUS]` (kategori `[Acceptable/Good/Excellent]`), dan pengujian efisiensi menunjukkan pemangkasan waktu proses administrasi akademik sebesar `[X%]`. Pendekatan RAD terstruktur ini terbukti mampu meningkatkan responsivitas terhadap perubahan kebutuhan bisnis akademik serta menghasilkan luaran SIAKAD yang terstandar dan siap diintegrasikan dengan ekosistem layanan institusi.

**Kata Kunci:** *Black-Box Testing*; *Equivalence Partitioning*; ISO/IEC 25010; *Rapid Application Development*; Sistem Informasi Akademik; *System Usability Scale*.

---

## Abstract

*Fragmented academic data management that relies on manual documents and isolated spreadsheets poses significant risks of data inconsistency, delayed reporting, and reduced decision-making accuracy in educational institutions. This study aims to design and develop a web-based Academic Information System (AIS/SIAKAD) using the Rapid Application Development (RAD) method to accelerate the development lifecycle while maintaining strong alignment between system functionality and stakeholder requirements. RAD is implemented across four iterative, time-boxed phases: requirements planning, user design incorporating Joint Application Design (JAD) workshops and Unified Modeling Language (UML) modeling, construction based on a Model-View-Controller (MVC) architecture equipped with Role-Based Access Control (RBAC) and audit trail logging, and cutover encompassing data migration and user training. System evaluation employs a multi-dimensional protocol combining Black-Box Testing via Equivalence Partitioning for functional verification, the System Usability Scale (SUS) for quantitative usability assessment, and selected software product quality characteristics from ISO/IEC 25010:2023. The design produces a modular three-tier architecture comprising `[Number of Modules, e.g., 8]` core modules (RBAC authentication, master data, curriculum, scheduling, course registration, attendance, grading/transcripts, and executive reporting) supported by a Third Normal Form (3NF) relational database schema. Empirical evaluation yields `[Black-Box EP: X/Y test cases passed, Z% success rate]`, an average SUS score of `[SUS Score]` from `[N]` respondents (`[Acceptable/Good/Excellent]` rating), and an administrative processing time reduction of `[X%]`. This structured RAD approach demonstrates enhanced responsiveness to evolving academic requirements and delivers a standardized AIS ready for institutional ecosystem integration.*

**Keywords:** *Academic Information System*; *Black-Box Testing*; *Equivalence Partitioning*; ISO/IEC 25010; *Rapid Application Development*; *System Usability Scale*.

---

## 1. Pendahuluan

Transformasi digital di sektor pendidikan menuntut institusi akademik—baik perguruan tinggi maupun satuan pendidikan menengah—untuk mengelola siklus hidup data akademik secara terintegrasi, akurat, dan *real-time*. Sistem Informasi Akademik (SIAKAD) merupakan tulang punggung tata kelola pendidikan yang menyatukan proses penerimaan data induk peserta didik dan pendidik, penyusunan kurikulum, penjadwalan perkuliahan/pembelajaran, pengisian rencana studi, perekaman presensi, pengolahan nilai, hingga penerbitan laporan evaluasi akademik. Studi mengenai faktor-faktor pengembangan SIAKAD berbasis web menegaskan bahwa keberhasilan implementasi sistem akademik tidak semata ditentukan oleh kecanggihan teknologi, melainkan oleh kesiapan organisasi, keterlibatan aktif pengguna akhir, kualitas data, dan kesesuaian arsitektur perangkat lunak dengan prosedur operasional institusi [1].

Secara teoretis, keberhasilan sebuah sistem informasi dapat dijelaskan melalui model kesuksesan DeLone dan McLean yang menempatkan kualitas sistem (*system quality*), kualitas informasi (*information quality*), dan kualitas layanan (*service quality*) sebagai determinan utama kepuasan pengguna dan manfaat bersih (*net benefits*) organisasi [2]. Dalam konteks pendidikan tinggi modern, penggabungan perspektif DeLone–McLean dengan *Technology Acceptance Model* (TAM) membuktikan bahwa kemudahan penggunaan yang dirasakan (*perceived ease of use*) serta kebermanfaatan yang dirasakan (*perceived usefulness*) berpengaruh signifikan terhadap adopsi SIAKAD oleh sivitas akademika [3]. Sebaliknya, sistem akademik yang dirancang tanpa melibatkan umpan balik pengguna secara iteratif cenderung mengalami permasalahan kebergunaan (*usability*), beban kognitif antarmuka yang tinggi, dan rendahnya efektivitas layanan bagi dosen maupun mahasiswa [4], serta berpotensi gagal memenuhi ekspektasi karakteristik kualitas perangkat lunak secara menyeluruh [5].

Pemilihan metodologi *Software Development Life Cycle* (SDLC) memegang peranan krusial dalam memitigasi risiko ketidaksesuaian sistem tersebut [6]. Model linier-sekuensial seperti *Waterfall* menuntut pembekuan spesifikasi kebutuhan sejak awal proyek, sehingga kurang adaptif apabila terjadi perubahan regulasi kurikulum, kebijakan penilaian, atau kebutuhan pelaporan di tengah proses pengembangan [7]. Analisis komparatif lintas lima model SDLC—yaitu *Waterfall*, *Prototype*, *Iterative*, *Spiral*, dan *Rapid Application Development* (RAD)—menunjukkan bahwa RAD memiliki keunggulan kompetitif pada proyek sistem informasi skala kecil hingga menengah dengan batas waktu ketat (*time-constrained*), kebutuhan fungsional yang dinamis, serta tingkat partisipasi pengguna yang tinggi [8].

Metode RAD yang pertama kali diformalkan oleh James Martin menekankan siklus pengembangan pendek melalui lokakarya desain bersama pengguna, pembuatan prototipe iteratif, pemanfaatan komponen perangkat lunak yang dapat digunakan kembali (*reusable components*), dan batas waktu (*time-boxing*) yang disiplin pada setiap fase [9]. Tinjauan literatur sistematis (*systematic literature review*/SLR) oleh Fauzi dkk. mengonfirmasi bahwa penerapan RAD secara konsisten mampu memangkas durasi pengembangan sistem informasi tanpa mengorbankan kesesuaian kebutuhan bisnis, karena revisi desain dideteksi lebih dini pada tahap *user design* sebelum memasuki biaya perubahan tinggi pada tahap konstruksi akhir [10].

Berbagai penelitian terdahulu telah melaporkan penerapan metode RAD pada domain sistem informasi akademik dan pendidikan. Aryanti dkk. mengembangkan SIAKAD berbasis web untuk mendukung digitalisasi pencatatan nilai dan jadwal pada lingkungan pendidikan [11], sedangkan Suwandi dkk. menerapkan RAD pada pembangunan sistem informasi sekolah guna mempercepat transisi dari administrasi manual ke daring [12]. Penelitian serupa oleh Fergina dkk. [13] dan Mulyati dkk. [14] turut menunjukkan efektivitas RAD dalam mengakselerasi perancangan modul akademik inti berbasis web. Sementara itu, di luar penggunaan RAD, Nasution dan Maulana membangun SIAKAD menggunakan kerangka kerja *Laravel* berbasis *Model-View-Controller* (MVC) yang dilengkapi pemodelan UML dan validasi *Black-Box* [15]. Lebih jauh, efektivitas RAD juga terkonfirmasi pada beragam sistem web dan mobile lintas domain, seperti pengembangan korpus bahasa daerah berbasis web [16], aplikasi layanan berbasis Android [17], dan platform *e-career* perguruan tinggi dengan pendekatan *startup* [18].

Meskipun demikian, kajian kritis terhadap literatur tersebut mengungkap sejumlah **kesenjangan penelitian (*research gap*)** yang menjadi alasan banyak naskah rancang bangun SIAKAD masih bersifat deskriptif-teknis semata:
1. **Minimnya pelaporan metrik proses rekayasa perangkat lunak:** Mayoritas studi RAD hanya menyajikan diagram alir fase secara konseptual tanpa mendokumentasikan durasi aktual per iterasi (*time-boxing*), log umpan balik JAD, atau jumlah perubahan kebutuhan (*requirement change rate*) selama pengembangan.
2. **Terbatasnya arsitektur keamanan dan keterlacakan data:** Sebagian besar prototipe SIAKAD terdahulu masih berfokus pada operasi *Create, Read, Update, Delete* (CRUD) dasar tanpa menekankan desain *Role-Based Access Control* (RBAC) berlapis, pencegahan konflik jadwal/prasyarat di sisi peladen, maupun *audit trail* untuk menjamin integritas nilai akademik—padahal mekanisme autentikasi dan kontrol akses yang kuat sangat krusial pada sistem informasi institusi [19].
3. **Evaluasi kualitas sistem yang belum komprehensif:** Pengujian pada banyak studi terdahulu masih terbatas pada *Black-Box* sederhana tanpa teknik partisi formal, dan jarang mengintegrasikan validasi fungsional dengan evaluasi kebergunaan terstandar (*usability*) serta karakteristik kualitas perangkat lunak internasional secara bersamaan, sebagaimana urgensi analitik dan evaluasi kualitas pada ekosistem akademik modern [20], [21].

Untuk menutup kesenjangan tersebut, penelitian ini merancang dan membangun SIAKAD berbasis web menggunakan metode RAD terstruktur dengan **kontribusi dan kebaruan (*novelty*)** pada tiga aspek utama: (1) formalisasi artefak dan pelaporan metrik *time-boxed* pada keempat fase RAD; (2) perancangan arsitektur modular *three-tier* berbasis MVC yang mengintegrasikan RBAC granular, validasi aturan bisnis akademik di sisi peladen (*server-side constraint enforcement*), *audit trail* perubahan nilai, dan kesiapan antarmuka *RESTful API* untuk interoperabilitas data eksternal; serta (3) protokol evaluasi multi-dimensi yang memadukan *Black-Box Testing* berbasis *Equivalence Partitioning* dengan pengujian kebergunaan kuantitatif *System Usability Scale* (SUS) dan instrumen karakteristik kualitas perangkat lunak ISO/IEC 25010:2023 [21]–[23].

---

## 2. Tinjauan Pustaka dan *State of the Art*

Standar kualitas perangkat lunak internasional ISO/IEC 25010:2023 (pembaruan edisi kedua dari seri SQuaRE) memetakan kualitas produk perangkat lunak ke dalam sembilan karakteristik utama: *functional suitability*, *performance efficiency*, *compatibility*, *usability* (*interaction capability*), *reliability*, *security*, *maintainability*, *portability* (*flexibility*), dan *safety* [21]. Tinjauan literatur oleh Mulyawan dkk. menunjukkan bahwa ISO/IEC 25010 menjadi rujukan dominan dalam menilai kelayakan sistem informasi karena menyediakan taksonomi atribut kualitas yang terukur [22], sedangkan Susanti dan Tarigan mengaplikasikan standar ini secara spesifik untuk menilai kualitas SIAKAD melalui metode *profile matching* [23].

Pada tataran verifikasi fungsional, teknik *Black-Box Testing* dengan pendekatan *Equivalence Partitioning* terbukti efektif meminimalkan jumlah kasus uji sambil mempertahankan cakupan domain masukan valid dan tidak valid secara sistematis [24], [25]. Penerapan teknik ini telah banyak divalidasi pada aplikasi basis data perguruan tinggi dan sistem akademik, termasuk pengujian *front-end* SIAKAD SITODA [26], aplikasi *e-learning* berbasis web [27], serta pengujian kombinasi *Equivalence Partitioning* dan *Boundary Value Analysis* pada SIAKAD Universitas Mataram [28].

Untuk mengevaluasi persepsi kebergunaan dari sudut pandang pengguna akhir secara objektif dan berbiaya efisien, *System Usability Scale* (SUS) yang dikembangkan oleh John Brooke [29] menyediakan kuesioner 10 butir skala Likert yang teruji reliabilitasnya. Bangor, Kortum, dan Miller melalui studi empiris berskala besar kemudian menetapkan ambang batas interpretasi skor SUS (skala 0–100) dalam kategori *acceptability ranges*, *grade scale*, dan *adjective ratings* [30]. Berbagai penelitian mutakhir pada SIAKAD perguruan tinggi dan sekolah di Indonesia mengonfirmasi relevansi SUS dalam mengidentifikasi titik kelemahan antarmuka serta memvalidasi kesiapan adopsi sistem [31]–[33].

Perbandingan posisi penelitian ini terhadap penelitian terdahulu yang relevan dirangkum pada **Tabel 1**.

**Tabel 1. Perbandingan *State of the Art* Penelitian SIAKAD dan Metode RAD (2021–2025)**

| Peneliti & Tahun | Metode SDLC | Arsitektur / Fitur Utama | Metode Pengujian & Evaluasi | Celah yang Diisi Penelitian Ini |
| :--- | :--- | :--- | :--- | :--- |
| Aryanti dkk. (2021) [11] | RAD | Web SIAKAD (CRUD akademik dasar) | *Black-Box* dasar | Belum menyajikan metrik iterasi RAD, *audit trail*, dan uji SUS/ISO |
| Suwandi dkk. (2022) [12] | RAD | Web sistem informasi sekolah | *Black-Box* fungsional | Belum mengintegrasikan RBAC granular, *RESTful API*, dan uji usabilitas |
| Fergina dkk. (2023) [13] | RAD | Web SIAKAD (data siswa, jadwal, presensi, nilai) | *Black-Box* | Belum menerapkan *Equivalence Partitioning* formal dan metrik SUS |
| Mulyati dkk. (2024) [14] | RAD | Web sistem informasi sekolah | *Black-Box* & observasi | Belum memetakan validasi aturan bisnis akademik & ISO/IEC 25010 |
| Nasution & Maulana (2024) [15] | R&D (Non-RAD) | Web *Laravel* MVC + UML | *Black-Box* & *Usability* | Tidak menggunakan *time-boxed* RAD maupun protokol EP & *audit trail* |
| Laudza & Sofyan (2024) [5] | Evaluasi sistem | SIAKAD universitas eksisting | ISO/IEC 25010 penuh | Berfokus pada evaluasi sistem jadi, bukan perancangan konstruktif |
| Rahardian dkk. (2025) [32] | Evaluasi sistem | SIAKAD perguruan tinggi | SUS | Tidak mengintegrasikan fase pengembangan dan validasi fungsional |
| Hariyanti dkk. (2025) [33] | Evaluasi sistem | SIAKAD SMK | SUS | Tidak membahas siklus konstruksi perangkat lunak dan keamanan data |
| **Penelitian Ini (2026)** | **RAD 4-Fase (*Time-Boxed*)** | **Web MVC *Three-Tier*, RBAC Granular, Validasi KRS/Bentrok Jadwal, *Audit Trail*, Siap *RESTful API*** | ***Black-Box EP* + SUS + ISO/IEC 25010:2023 (terpilih)** | **Integrasi pengembangan cepat terukur, keamanan data akademik, & evaluasi multi-dimensi** |

---

## 3. Metode Penelitian

Penelitian ini menerapkan metode rekayasa perangkat lunak berbasis *Rapid Application Development* (RAD) yang terdiri atas empat fase iteratif utama menurut kerangka kerja James Martin [9], yaitu: (1) *Requirements Planning*, (2) *User Design*, (3) *Construction*, dan (4) *Cutover*, sebagaimana diilustrasikan pada **Gambar 1**. Pendekatan ini dipadukan dengan pengumpulan data lapangan kualitatif (observasi alur bisnis akademik, wawancara terstruktur dengan pemangku kepentingan, dan analisis dokumen pedoman akademik) serta evaluasi kuantitatif pasca-konstruksi.

```mermaid
flowchart LR
    A["1. Requirements Planning<br/>(Minggu 1–2)<br/>Wawancara, Analisis Dokumen,<br/>Prioritas MoSCoW"] --> B["2. User Design<br/>(Minggu 3–4)<br/>Workshop JAD, UML, ERD,<br/>Wireframe & Prototipe UI"]
    B --> C["3. Construction<br/>(Minggu 5–8)<br/>Implementasi MVC, RBAC,<br/>REST API & Audit Trail"]
    C -->|"Umpan balik<br/>pengguna & revisi<br/>(Iterasi 1–n)"| B
    C --> D["4. Cutover<br/>(Minggu 9–10)<br/>Black-Box EP, SUS, ISO 25010,<br/>Migrasi Data & Pelatihan"]
```
*Gambar 1. Kerangka kerja empat fase metode Rapid Application Development (RAD) yang diterapkan.*

### 3.1 Fase *Requirements Planning*

Pada fase ini dilakukan identifikasi masalah operasional, penetapan batasan ruang lingkup sistem, serta penyusunan daftar kebutuhan fungsional (*functional requirements*/FR) dan non-fungsional (*non-functional requirements*/NFR). Pemangku kepentingan (*stakeholders*) dikelompokkan ke dalam empat peran utama: **Administrator Akademik**, **Dosen/Pendidik**, **Mahasiswa/Peserta Didik**, dan **Pimpinan Institusi (Kaprodi/Dekan/Kepala Sekolah)**. Setiap kebutuhan diprioritaskan menggunakan matriks *MoSCoW* (*Must-Have, Should-Have, Could-Have, Won't-Have*) guna memastikan fitur inti selesai dalam jendela *time-box* yang telah ditetapkan.

### 3.2 Fase *User Design*

Fase *user design* dilaksanakan secara kolaboratif melalui sesi *Joint Application Design* (JAD) bersama perwakilan setiap peran pengguna. Aktivitas pemodelan meliputi:
1. Pemodelan interaksi aktor dan fungsionalitas melalui *Use Case Diagram* dan *Sequence Diagram* untuk proses kritis (validasi pengisian KRS dan perubahan nilai).
2. Perancangan struktur basis data relasional menggunakan *Entity Relationship Diagram* (ERD) yang dinormalisasi hingga bentuk normal ketiga (3NF) untuk mengeliminasi anomali pembaruan dan redundansi data.
3. Perancangan *wireframe* dan prototipe antarmuka interaktif berbasis prinsip responsivitas web untuk divalidasi langsung oleh pengguna sebelum pengkodean intensif dimulai.

### 3.3 Fase *Construction*

Fase konstruksi mengimplementasikan prototipe yang telah disetujui menjadi perangkat lunak produksi dalam beberapa iterasi sprint pendek (masing-masing berdurasi `[1–2]` minggu). Tumpukan teknologi (*technology stack*) yang direkomendasikan menggunakan arsitektur *three-tier* berbasis pola *Model-View-Controller* (MVC):
- **Lapisan Presentasi (*Client Tier*):** HTML5, CSS3 (*Tailwind CSS* atau *Bootstrap 5*), dan JavaScript modern untuk antarmuka web responsif (*desktop* dan *mobile*).
- **Lapisan Logika Aplikasi (*Application Tier*):** Kerangka kerja *Laravel* (PHP 8.2+) atau setara, menerapkan ORM (*Eloquent*), validasi *server-side*, mekanisme autentikasi *session*/JWT, *middleware* RBAC, serta *RESTful API* (format JSON) untuk mendukung interoperabilitas dengan layanan eksternal (misalnya sistem pembayaran, *e-learning*, atau pelaporan PDDikti/Dapodik).
- **Lapisan Data (*Database Tier*):** PostgreSQL 15+ atau MySQL 8.0+ dengan *foreign key constraints*, *database transactions* (properti ACID pada pengisian KRS dan penentuan kuota kelas), serta tabel khusus `audit_logs` untuk mencatat aktivitas sensitif (siapa, kapan, data sebelum, data sesudah).

### 3.4 Fase *Cutover* dan Desain Evaluasi Multi-Dimensi

Fase *cutover* mencakup migrasi data awal dari format lama (CSV/Excel), deployment ke lingkungan *staging/production* berbasis HTTPS, pelatihan singkat bagi pengguna per peran, serta pelaksanaan tiga lapis pengujian kualitas perangkat lunak:

1. **Pengujian Fungsional (*Black-Box Testing* — *Equivalence Partitioning*):** Setiap masukan modul dibagi ke dalam kelas ekuivalensi valid dan tidak valid [24]–[26]. Persentase kelulusan fungsional dihitung dengan Persamaan (1):

$$
P_{\text{valid}} = \frac{N_{\text{pass}}}{N_{\text{total}}} \times 100\% \tag{1}
$$

dengan $N_{\text{pass}}$ menyatakan jumlah skenario uji yang keluarannya sesuai ekspektasi dan $N_{\text{total}}$ adalah seluruh skenario uji.

2. **Pengujian Kebergunaan (*System Usability Scale* — SUS):** Kuesioner terdiri atas 10 butir pernyataan (5 pernyataan positif bernomor ganjil dan 5 pernyataan negatif bernomor genap) dengan skala Likert 1 (*Sangat Tidak Setuju*) hingga 5 (*Sangat Setuju*) [29]. Kontribusi skor setiap responden dihitung menggunakan Persamaan (2):

$$
\text{SUS}_i = 2{,}5 \times \left[ \sum_{k \in \{1,3,5,7,9\}} (x_{i,k} - 1) + \sum_{k \in \{2,4,6,8,10\}} (5 - x_{i,k}) \right] \tag{2}
$$

dengan $x_{i,k}$ merupakan skor mentah responden ke-$i$ pada butir ke-$k$. Rata-rata skor keseluruhan dihitung melalui $\overline{\text{SUS}} = \frac{1}{n}\sum_{i=1}^{n} \text{SUS}_i$, lalu diinterpretasikan mengacu pada ambang batas empiris Bangor dkk. [30]: skor < 50 (*Not Acceptable*), 50–70 (*Marginal*), dan > 70 (*Acceptable*), dengan predikat *adjective rating* *Good* ($\ge 71{,}4$) dan *Excellent* ($\ge 85{,}5$).

3. **Evaluasi Karakteristik Kualitas Terpilih ISO/IEC 25010:2023:** Untuk melengkapi validasi fungsional dan usabilitas, evaluasi teknis diarahkan pada empat karakteristik relevan dengan konteks aplikasi web akademik [21], [23]: *Functional Suitability* (melalui matriks *Black-Box EP*), *Performance Efficiency* (pengukuran waktu muat halaman/*response time* dan beban konkuren dengan alat uji seperti Apache JMeter/Lighthouse), *Security* (uji kontrol akses lintas peran/IDOR, proteksi CSRF, SQL injection, dan *password hashing* `bcrypt`/`argon2`), serta *Compatibility* (uji lintas peramban dan ukuran layar).

---

## 4. Hasil dan Pembahasan

### 4.1 Spesifikasi Kebutuhan Sistem

Berdasarkan tahap *requirements planning*, teridentifikasi kebutuhan fungsional utama yang dikelompokkan berdasarkan aktor dan prioritas *MoSCoW*, sebagaimana disajikan pada **Tabel 2**.

**Tabel 2. Daftar Kebutuhan Fungsional Sistem Informasi Akademik**

| Kode | Modul / Kebutuhan Fungsional | Aktor Utama | Prioritas *MoSCoW* |
| :--- | :--- | :--- | :--- |
| FR-01 | Autentikasi aman, manajemen sesi, reset kata sandi, dan RBAC | Semua Aktor | *Must-Have* |
| FR-02 | Manajemen data induk (mahasiswa, dosen, program studi, mata kuliah, ruang, semester) | Administrator | *Must-Have* |
| FR-03 | Penyusunan kurikulum, prasyarat mata kuliah, dan batas SKS berdasarkan IPS | Administrator | *Must-Have* |
| FR-04 | Penjadwalan kelas kuliah dengan deteksi otomatis bentrok ruang dan dosen | Administrator | *Must-Have* |
| FR-05 | Pengisian, perubahan, dan persetujuan KRS secara daring dengan validasi kuota & bentrok | Mahasiswa, Dosen PA | *Must-Have* |
| FR-06 | Perekaman presensi pertemuan perkuliahan dan rekapitulasi kehadiran | Dosen, Mahasiswa | *Must-Have* |
| FR-07 | Penginputan nilai komponen, penguncian nilai, penerbitan KHS & transkrip sementara | Dosen, Administrator | *Must-Have* |
| FR-08 | Pencatatan *audit trail* otomatis pada setiap perubahan nilai dan status KRS | Administrator, Pimpinan | *Should-Have* |
| FR-09 | Dasbor analitik akademik (distribusi IPS/IPK, rasio kelulusan, beban mengajar dosen) | Pimpinan | *Should-Have* |
| FR-10 | Ekspor laporan (PDF/Excel) dan *endpoint RESTful API* untuk integrasi sistem eksternal | Administrator | *Could-Have* |

Di samping kebutuhan fungsional, ditetapkan kebutuhan non-fungsional (NFR) meliputi waktu respons transaksi normal $\le 2{,}0$ detik pada 95% permintaan (*p95*), ketersediaan sistem selama periode puncak KRS, enkripsi transmisi data melalui TLS/HTTPS, penyimpanan kata sandi menggunakan algoritma *hashing* adaptif (`bcrypt`/`Argon2id`), serta pencadangan basis data terjadwal harian.

### 4.2 Arsitektur Sistem dan Pemodelan Perangkat Lunak

Untuk menjamin skalabilitas dan kemudahan pemeliharaan (*maintainability*), SIAKAD dirancang menggunakan arsitektur tiga lapis (*three-tier*) modular sebagaimana ditunjukkan pada **Gambar 2**.

```mermaid
flowchart TB
    subgraph Client ["Presentation Tier (Pengguna & Peramban)"]
        U1["Admin Akademik"]
        U2["Dosen / Wali"]
        U3["Mahasiswa"]
        U4["Pimpinan"]
    end

    subgraph App ["Application Tier (Backend MVC & Security)"]
        GW["HTTPS / TLS Reverse Proxy"]
        AUTH["Middleware Autentikasi & RBAC"]
        CTRL["Controllers (Akademik, KRS, Nilai, Laporan)"]
        SVC["Business Rule Services<br/>(Cek Prasyarat, Bentrok Jadwal, Kuota, SKS)"]
        API["RESTful API (JSON) + Audit Logger"]
    end

    subgraph Data ["Data Tier"]
        DB[("Relational DB (3NF)<br/>MySQL / PostgreSQL")]
        LOG[("Tabel Audit Trail<br/>& Log Aktivitas")]
        STORE[("Penyimpanan Berkas<br/>(Transkrip/PDF)")]
    end

    U1 & U2 & U3 & U4 --> GW
    GW --> AUTH --> CTRL
    CTRL --> SVC
    SVC --> API
    SVC --> DB
    API --> LOG
    CTRL --> STORE
```
*Gambar 2. Arsitektur modular three-tier Sistem Informasi Akademik.*

Pemetaan hak akses seluruh aktor terhadap layanan inti sistem dimodelkan melalui *Use Case Diagram* pada **Gambar 3**.

```mermaid
flowchart LR
    Admin(("Administrator"))
    Dosen(("Dosen / PA"))
    Mhs(("Mahasiswa"))
    Pim(("Pimpinan"))

    subgraph SIAKAD ["Sistem Informasi Akademik (SIAKAD)"]
        UC1(["Kelola Data Induk & Kurikulum"])
        UC2(["Kelola Jadwal & Cek Bentrok"])
        UC3(["Login & Kelola Profil (RBAC)"])
        UC4(["Pengisian KRS Online"])
        UC5(["Validasi / Persetujuan KRS"])
        UC6(["Input Presensi Perkuliahan"])
        UC7(["Input & Kunci Nilai Akhir"])
        UC8(["Lihat KHS & Transkrip"])
        UC9(["Audit Trail & Ekspor Laporan"])
        UC10(["Dasbor Analitik Akademik"])
    end

    Admin --> UC3 & UC1 & UC2 & UC9
    Dosen --> UC3 & UC5 & UC6 & UC7
    Mhs --> UC3 & UC4 & UC8
    Pim --> UC3 & UC9 & UC10
```
*Gambar 3. Use Case Diagram interaksi aktor terhadap modul utama SIAKAD.*

Logika transaksional paling kritis pada SIAKAD adalah pengisian Kartu Rencana Studi (KRS), karena melibatkan pemeriksaan serentak terhadap masa aktif KRS, prasyarat mata kuliah, batas SKS berdasarkan IPS semester sebelumnya, bentrok jadwal, serta konsistensi kuota kelas (*race condition prevention* melalui penguncian baris transaksi `SELECT ... FOR UPDATE`). Alur interaksi tersebut digambarkan dalam *Sequence Diagram* pada **Gambar 4**.

```mermaid
sequenceDiagram
    actor M as Mahasiswa
    participant UI as Web Client (Browser)
    participant API as KRS Controller
    participant Svc as Academic Rule Service
    participant DB as Database (ACID)

    M->>UI: Pilih Kelas Mata Kuliah & Klik "Ajukan KRS"
    UI->>API: POST /krs/items (token sesi, id_kelas)
    API->>Svc: validasiAturanKRS(id_mhs, id_kelas)
    Svc->>DB: BEGIN TRANSACTION
    Svc->>DB: Cek periode KRS, IPS & total SKS saat ini
    Svc->>DB: Cek prasyarat & bentrok jadwal
    Svc->>DB: Cek kuota kelas (FOR UPDATE)
    alt Seluruh aturan terpenuhi
        Svc->>DB: INSERT krs_detail & UPDATE terisi + 1
        Svc->>DB: INSERT audit_logs (action="ADD_KRS")
        Svc->>DB: COMMIT
        API-->>UI: 201 Created (KRS berhasil ditambahkan)
        UI-->>M: Tampilkan notifikasi sukses & perbarui sisa SKS
    else Salah satu aturan dilanggar
        Svc->>DB: ROLLBACK
        API-->>UI: 422 Unprocessable Entity (pesan error spesifik)
        UI-->>M: Tampilkan alasan penolakan (bentrok/kuota penuh/prasyarat)
    end
```
*Gambar 4. Sequence Diagram pengisian KRS dengan penegakan aturan bisnis transaksional.*

### 4.3 Perancangan Basis Data Relasional

Skema basis data relasional dirancang memenuhi normalisasi 3NF untuk menjaga integritas referensial. Hubungan antarentitas inti dimodelkan menggunakan *Entity Relationship Diagram* (ERD) pada **Gambar 5**, sedangkan ringkasan kamus tabel utama dijelaskan pada **Tabel 3**.

```mermaid
erDiagram
    USERS ||--o| MAHASISWA : memiliki_profil
    USERS ||--o| DOSEN : memiliki_profil
    PRODI ||--o{ MAHASISWA : menaungi
    PRODI ||--o{ MATA_KULIAH : mengelola
    SEMESTER ||--o{ KELAS_KULIAH : membuka
    MATA_KULIAH ||--o{ KELAS_KULIAH : dijadwalkan
    DOSEN ||--o{ KELAS_KULIAH : mengampu
    MAHASISWA ||--o{ KRS : mengajukan
    SEMESTER ||--o{ KRS : periode
    KRS ||--o{ KRS_DETAIL : berisi
    KELAS_KULIAH ||--o{ KRS_DETAIL : dipilih
    KRS_DETAIL ||--o| NILAI : menghasilkan
    KELAS_KULIAH ||--o{ PRESENSI : mencatat
    USERS ||--o{ AUDIT_LOGS : merekam

    USERS {
        bigint id PK
        string email UK
        string password_hash
        enum role
        boolean is_active
    }
    PRODI {
        bigint id PK
        string kode_prodi UK
        string nama_prodi
    }
    SEMESTER {
        bigint id PK
        string kode_smt UK
        date tgl_mulai_krs
        date tgl_selesai_krs
        boolean is_active
    }
    MATA_KULIAH {
        bigint id PK
        bigint prodi_id FK
        string kode_mk UK
        string nama_mk
        int sks
        bigint prasyarat_id FK
    }
    KELAS_KULIAH {
        bigint id PK
        bigint mk_id FK
        bigint semester_id FK
        bigint dosen_id FK
        string hari
        time jam_mulai
        time jam_selesai
        string ruang
        int kuota
        int terisi
    }
    MAHASISWA {
        bigint id PK
        bigint user_id FK
        bigint prodi_id FK
        string nim UK
        string nama
        int angkatan
        bigint dosen_pa_id FK
    }
    DOSEN {
        bigint id PK
        bigint user_id FK
        string nidn UK
        string nama
    }
    KRS {
        bigint id PK
        bigint mahasiswa_id FK
        bigint semester_id FK
        enum status
        int total_sks
        datetime approved_at
    }
    KRS_DETAIL {
        bigint id PK
        bigint krs_id FK
        bigint kelas_id FK
    }
    NILAI {
        bigint id PK
        bigint krs_detail_id FK
        decimal nilai_tugas
        decimal nilai_uts
        decimal nilai_uas
        decimal nilai_akhir
        string grade_huruf
        boolean is_locked
    }
    PRESENSI {
        bigint id PK
        bigint kelas_id FK
        bigint mahasiswa_id FK
        int pertemuan_ke
        enum status_hadir
    }
    AUDIT_LOGS {
        bigint id PK
        bigint user_id FK
        string entity_name
        bigint entity_id
        string action
        json old_value
        json new_value
        datetime created_at
    }
```
*Gambar 5. Entity Relationship Diagram (ERD) skema basis data inti SIAKAD (3NF).*

**Tabel 3. Ringkasan Kontrol Integritas Data pada Tabel Kritis**

| Nama Tabel | Atribut Kunci & *Constraint* Penting | Mekanisme Keamanan / Integritas |
| :--- | :--- | :--- |
| `users` | `email` (`UNIQUE`), `role` (`ENUM`: admin, dosen, mahasiswa, pimpinan) | Password `bcrypt`/`Argon2id`; RBAC *middleware* di setiap rute |
| `kelas_kuliah` | `UNIQUE(semester_id, ruang, hari, jam_mulai)` + validasi *overlap* waktu | Mencegah jadwal bentrok ruang/dosen sebelum penyimpanan |
| `krs_detail` | `UNIQUE(krs_id, kelas_id)` | Mencegah duplikasi pengambilan kelas & kontrol kuota atomik |
| `nilai` | `krs_detail_id` (`UNIQUE`), `is_locked` (`BOOLEAN`) | Nilai terkunci hanya dapat dibuka ulang oleh admin dengan alasan tercatat |
| `audit_logs` | `entity_name`, `entity_id`, `old_value` (JSON), `new_value` (JSON) | *Append-only* (tidak dapat disunting/dihapus melalui antarmuka aplikasi) |

### 4.4 Ringkasan Pelaksanaan Iterasi RAD (*Time-Boxed Log*)

Untuk menjawab kelemahan pelaporan metrik proses pada literatur terdahulu, **Tabel 4** mendokumentasikan struktur pencatatan *time-boxing* dan umpan balik JAD pada setiap fase pengembangan. *(Catatan: ganti nilai pada kolom `[...]` dengan catatan riil proyek Anda.)*

**Tabel 4. Log Pelaksanaan Fase dan Iterasi *Time-Boxed* RAD**

| Fase RAD | Rentang Waktu (Target) | Durasi Aktual | Luaran Utama | Jumlah Revisi / Catatan Umpan Balik JAD |
| :--- | :--- | :--- | :--- | :--- |
| *Requirements Planning* | Minggu 1–2 | `[X]` hari | Dokumen SRS ringkas, matriks *MoSCoW* (FR-01–FR-10) | `[N₁]` penyesuaian prioritas modul |
| *User Design* (Iterasi 1–2) | Minggu 3–4 | `[X]` hari | UML, ERD 3NF, prototipe UI interaktif | `[N₂]` revisi tata letak KRS & filter jadwal |
| *Construction* — Sprint 1 | Minggu 5–6 | `[X]` hari | Autentikasi RBAC, Data Induk, Kurikulum, Penjadwalan | `[N₃]` penyempurnaan logika cek bentrok |
| *Construction* — Sprint 2 | Minggu 7–8 | `[X]` hari | Modul KRS, Presensi, Nilai/KHS, *Audit Trail*, Dasbor | `[N₄]` perbaikan validasi prasyarat & cetak PDF |
| *Cutover* & Evaluasi | Minggu 9–10 | `[X]` hari | Uji *Black-Box EP*, SUS, ISO 25010, migrasi & pelatihan | `[N₅]` *bug fix* minor & *tuning* kueri |
| **Total Siklus** | **10 Minggu** | **`[Total]` hari** | **Sistem SIAKAD Siap Produksi** | **Rasio perubahan kebutuhan: `[X%]`** |

### 4.5 Hasil Pengujian Sistem

#### 4.5.1 Pengujian Fungsional (*Black-Box* — *Equivalence Partitioning*)

Pengujian fungsional dirancang menggunakan partisi masukan valid dan tidak valid pada modul-modul kritis. **Tabel 5** menyajikan matriks skenario uji representatif yang wajib dieksekusi dan diisi hasil aktualnya pada tahap pengujian.

**Tabel 5. Matriks Pengujian *Black-Box* Teknik *Equivalence Partitioning***

| Kode Uji | Modul | Kelas Ekuivalensi & Masukan Uji | Ekspektasi Sistem | Hasil Aktual | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| BB-01 | Login RBAC | Valid: kredensial benar sesuai peran aktif | Masuk ke dasbor sesuai peran, sesi aman terbuat | `[Isi hasil]` | `[Pass/Fail]` |
| BB-02 | Login RBAC | Tidak valid: kata sandi salah / akun nonaktif | Menolak login, pesan error generik tanpa membocorkan status email | `[Isi hasil]` | `[Pass/Fail]` |
| BB-03 | Otorisasi RBAC | Tidak valid: akun mahasiswa mengakses endpoint `/admin/nilai/unlock` | Mengembalikan HTTP `403 Forbidden` & mencatat percobaan | `[Isi hasil]` | `[Pass/Fail]` |
| BB-04 | Jadwal Kuliah | Valid: ruang, dosen, dan rentang jam tidak tumpang tindih | Jadwal tersimpan ke basis data | `[Isi hasil]` | `[Pass/Fail]` |
| BB-05 | Jadwal Kuliah | Tidak valid: jam beririsan pada ruang atau dosen yang sama | Menolak penyimpanan & menampilkan detail kelas bentrok | `[Isi hasil]` | `[Pass/Fail]` |
| BB-06 | Pengisian KRS | Valid: SKS $\le$ batas IPS, prasyarat lulus, kuota $> 0$, non-bentrok | Kelas masuk ke KRS, `terisi` bertambah 1 secara atomik | `[Isi hasil]` | `[Pass/Fail]` |
| BB-07 | Pengisian KRS | Tidak valid: total SKS melebihi batas maksimal IPS | Transaksi ditolak (`422`), `terisi` tidak berubah | `[Isi hasil]` | `[Pass/Fail]` |
| BB-08 | Pengisian KRS | Tidak valid: kuota kelas sudah penuh (`terisi == kuota`) | Transaksi ditolak (`422`) tanpa *overselling* kuota | `[Isi hasil]` | `[Pass/Fail]` |
| BB-09 | Pengisian KRS | Tidak valid: mata kuliah prasyarat belum lulus | Transaksi ditolak & menampilkan kode prasyarat kurang | `[Isi hasil]` | `[Pass/Fail]` |
| BB-10 | Input Nilai | Valid: skor angka berada pada rentang $[0, 100]$ | Nilai akhir & huruf mutu terhitung otomatis sesuai bobot | `[Isi hasil]` | `[Pass/Fail]` |
| BB-11 | Input Nilai | Tidak valid: skor $< 0$, $> 100$, atau karakter non-numerik | Validasi menolak simpan & menandai kolom error | `[Isi hasil]` | `[Pass/Fail]` |
| BB-12 | *Audit Trail* | Valid: admin membuka kunci & mengubah nilai mahasiswa | Rekaman JSON `old_value`/`new_value` & aktor tercatat permanen | `[Isi hasil]` | `[Pass/Fail]` |

> Tingkat keberhasilan dihitung menggunakan Persamaan (1): $P_{\text{valid}} = \frac{[\text{Pass}]}{[\text{Total}]} \times 100\% = [Z]\%$.

#### 4.5.2 Pengujian Kebergunaan (*System Usability Scale* — SUS)

Pengujian kebergunaan melibatkan `[N]` responden proporsional yang mencakup seluruh peran pengguna (admin akademik, dosen, mahasiswa, dan pimpinan). Instrumen 10 butir pernyataan standar SUS yang diadaptasi ke bahasa Indonesia ditampilkan pada **Tabel 6**.

**Tabel 6. Instrumen Pengujian Kebergunaan *System Usability Scale* (SUS)**

| No | Pernyataan (Adaptasi Bahasa Indonesia) | Polaritas | Rata-rata Skor Mentah (`[1–5]`) | Kontribusi Skor SUS |
| :---: | :--- | :---: | :---: | :---: |
| 1 | Saya merasa akan sering menggunakan SIAKAD ini. | (+) | `[x̄₁]` | `[x̄₁ - 1]` |
| 2 | Saya merasa sistem ini terlalu rumit untuk digunakan. | (–) | `[x̄₂]` | `[5 - x̄₂]` |
| 3 | Saya merasa sistem ini mudah digunakan. | (+) | `[x̄₃]` | `[x̄₃ - 1]` |
| 4 | Saya memerlukan bantuan teknis untuk menggunakan sistem ini. | (–) | `[x̄₄]` | `[5 - x̄₄]` |
| 5 | Saya merasa berbagai fitur dalam sistem terintegrasi dengan baik. | (+) | `[x̄₅]` | `[x̄₅ - 1]` |
| 6 | Saya merasa terlalu banyak inkonsistensi dalam sistem ini. | (–) | `[x̄₆]` | `[5 - x̄₆]` |
| 7 | Saya membayangkan sebagian besar orang akan cepat belajar menggunakan sistem ini. | (+) | `[x̄₇]` | `[x̄₇ - 1]` |
| 8 | Saya merasa sistem ini sangat merepotkan saat digunakan. | (–) | `[x̄₈]` | `[5 - x̄₈]` |
| 9 | Saya merasa sangat percaya diri saat menggunakan sistem ini. | (+) | `[x̄₉]` | `[x̄₉ - 1]` |
| 10 | Saya perlu mempelajari banyak hal sebelum dapat menggunakan sistem ini. | (–) | `[x̄₁₀]` | `[5 - x̄₁₀]` |
| | **Skor Total Akhir ($\overline{\text{SUS}} = \sum \text{kontribusi} \times 2{,}5$)** | | | **`[Skor SUS]`** |

#### 4.5.3 Evaluasi Karakteristik Kualitas ISO/IEC 25010:2023

Rekapitulasi evaluasi teknis pada empat karakteristik kualitas terpilih dirangkum dalam **Tabel 7**.

**Tabel 7. Kerangka Rekapitulasi Evaluasi Kualitas Perangkat Lunak (ISO/IEC 25010:2023)**

| Karakteristik ISO/IEC 25010:2023 | Metode / Alat Uji | Indikator / Target Ambang Batas | Hasil Aktual |
| :--- | :--- | :--- | :--- |
| *Functional Suitability* | *Black-Box Equivalence Partitioning* | Tingkat kelulusan skenario $P_{\text{valid}} = 100\%$ | `[Z%]` |
| *Performance Efficiency* | Uji beban (Apache JMeter / k6, `[N]` *virtual users*) | Waktu respons *p95* $\le 2{,}0$ dtk; *error rate* $< 1\%$ | `[X]` dtk / `[Y%]` |
| *Security* | Uji RBAC, IDOR, CSRF, SQLi, XSS, *hashing* | 0 temuan kerentanan tingkat *High/Critical* | `[Hasil]` |
| *Compatibility* | Uji lintas peramban (Chrome, Firefox, Edge, Safari) & layar | Tata letak & fungsi konsisten di *desktop* & *mobile* | `[Hasil]` |

### 4.6 Pembahasan

Penerapan metode RAD terstruktur dalam rancang bangun SIAKAD menghadirkan implikasi teoretis maupun praktis yang selaras dengan temuan literatur mutakhir. Dibandingkan pendekatan sekuensial *Waterfall* yang rentan terhadap pembengkakan jadwal akibat perubahan kebutuhan di akhir proyek [7], [8], penerapan lokakarya JAD dan *prototyping* iteratif pada fase *user design* memungkinkan klarifikasi dini terhadap aturan bisnis akademik yang kerap berubah—seperti kebijakan pembatasan SKS berdasarkan IPS, konversi bobot penilaian, maupun alur persetujuan dosen pembimbing akademik. Hal ini mengonfirmasi hasil tinjauan sistematis Fauzi dkk. bahwa kekuatan utama RAD terletak pada pemangkasan siklus umpan balik antara pengembang dan pemangku kepentingan [10].

Dari sisi rekayasa arsitektur, penggabungan pola MVC tiga lapis dengan penegakan aturan bisnis transaksional di sisi peladen mengatasi keterbatasan umum prototipe SIAKAD terdahulu [11]–[14]. Penanganan konflik jadwal secara otomatis, validasi prasyarat berjenjang, dan penguncian kuota kelas berbasis transaksi ACID mencegah inkonsistensi data pada periode puncak pengisian KRS. Selain itu, penerapan RBAC granular dan *audit trail* berbasis JSON menjawab kebutuhan keamanan informasi serta akuntabilitas tata kelola akademik [19], [23], yang sejalan dengan dimensi kualitas sistem dan kualitas informasi pada model kesuksesan DeLone dan McLean [2], [3].

Dari perspektif evaluasi kualitas, kombinasi *Black-Box Equivalence Partitioning* [24]–[28], pengukuran kebergunaan *System Usability Scale* (SUS) [29]–[33], dan karakteristik kualitas ISO/IEC 25010:2023 [21]–[23] memberikan triangulasi bukti yang jauh lebih kuat daripada pengujian fungsional tunggal. Apabila skor SUS aktual mencapai kategori *Acceptable* ($\ge 70$) atau *Good* ($\ge 71{,}4$) menurut tolok ukur Bangor dkk. [30], hal tersebut mengindikasikan bahwa keterlibatan pengguna sejak fase JAD berhasil mereduksi kompleksitas antarmuka yang sering dikeluhkan pada sistem akademik konvensional [4], [31].

#### 4.6.1 Keterbatasan Penelitian dan Ancaman Validitas (*Threats to Validity*)

Sebagai bagian dari standar rigor ilmiah jurnal SINTA 2, beberapa keterbatasan perlu dinyatakan secara transparan:
1. **Validitas Eksternal:** Lingkup studi kasus difokuskan pada satu institusi pendidikan (`[Nama Institusi]`), sehingga aturan akademik spesifik (misalnya skema bobot nilai atau integrasi keuangan) mungkin memerlukan penyesuaian parameter saat direplikasi di institusi lain.
2. **Skala Beban Konkurensi:** Uji performa dilakukan pada lingkungan pengujian terkendali (*staging*) dengan beban simulasi terbatas; perilaku latensi pada kondisi produksi penuh dengan ribuan akses serentak perlu diverifikasi lanjutan menggunakan *horizontal scaling* dan *caching* (misalnya Redis).
3. **Keterbatasan Pengukuran *Usability*:** Skor SUS mengukur persepsi kebergunaan subjektif setelah sesi penggunaan awal. Penelitian lanjutan disarankan menambahkan *task completion time*, *error rate* pengguna, serta *User Experience Questionnaire* (UEQ) atau evaluasi longitudinal pasca-satu semester penggunaan penuh.

---

## 5. Kesimpulan

Penelitian ini telah merancang dan membangun Sistem Informasi Akademik (SIAKAD) berbasis web dengan menerapkan metode *Rapid Application Development* (RAD) empat fase (*requirements planning*, *user design*, *construction*, dan *cutover*) secara *time-boxed* dan iteratif. Kontribusi utama penelitian terletak pada integrasi artefak pemodelan UML dan skema basis data 3NF dengan arsitektur *three-tier* MVC yang dilengkapi RBAC granular, penegakan aturan bisnis transaksional pada proses KRS dan penjadwalan, pencatatan *audit trail* perubahan nilai, serta kerangka evaluasi multi-dimensi yang menggabungkan *Black-Box Testing* teknik *Equivalence Partitioning*, *System Usability Scale* (SUS), dan karakteristik kualitas ISO/IEC 25010:2023.

Hasil pengujian `[Black-Box EP sebesar Z%, skor SUS sebesar Skor SUS pada kategori Rating, dan pemangkasan waktu administrasi sebesar X%]` menunjukkan bahwa pendekatan RAD terstruktur efektif mempercepat siklus pengembangan sekaligus menghasilkan sistem informasi akademik yang andal, aman, dan mudah digunakan. Untuk penelitian selanjutnya, direkomendasikan pengembangan integrasi *Single Sign-On* (SSO/OAuth2), sinkronisasi otomatis dua arah melalui *RESTful API* ke sistem pelaporan nasional (PDDikti/Dapodik), fitur peringatan dini mahasiswa berisiko akademik (*early warning analytics*), serta aplikasi pendamping *mobile* lintas platform.

---

## Ucapan Terima Kasih *(Opsional)*

Penulis menyampaikan terima kasih kepada `[Nama Institusi / Unit Akademik]` yang telah memfasilitasi proses wawancara kebutuhan, sesi JAD, serta pengujian sistem, dan kepada `[Sumber Pendanaan, jika ada]` atas dukungan terhadap pelaksanaan penelitian ini.

---

## Daftar Pustaka

> *Format sitasi: IEEE (diurutkan berdasarkan urutan kemunculan pertama pada teks). Total: **33 referensi** (**28 artikel jurnal ilmiah terverifikasi** + 1 prosiding internasional + 3 buku/bab seminal + 1 standar ISO/IEC).*

[1] M. S. Putra, "Faktor-Faktor Pengembangan Sistem Informasi Akademik Berbasis Web Pada Perguruan Tinggi Swasta Palembang," *Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)*, vol. 2, no. 1, pp. 295–300, 2018, doi: [10.29207/resti.v2i1.243](https://doi.org/10.29207/resti.v2i1.243).

[2] W. H. DeLone and E. R. McLean, "The DeLone and McLean Model of Information Systems Success: A Ten-Year Update," *Journal of Management Information Systems*, vol. 19, no. 4, pp. 9–30, 2003, doi: [10.1080/07421222.2003.11045748](https://doi.org/10.1080/07421222.2003.11045748).

[3] S. Wahyuningsih, C. Herli Sumerli A., N. Rahayu, U. W. Nuryanto, and B. Ramadhani, "Application of Technology Acceptance Model and DeLone and McLean IS Success Model to Measure Information System Design for Academic Activities in Higher Education Institution," *Jurnal Informasi dan Teknologi (JIDT)*, vol. 6, no. 1, pp. 43–49, 2024, doi: [10.60083/jidt.v6i1.470](https://doi.org/10.60083/jidt.v6i1.470).

[4] Y. Sari, M. Arafah, and Novitasari, "Evaluasi Usability Sistem Informasi Akademik Dosen Menggunakan User Experience Questionnaire dan Heuristic Walkthrough," *Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)*, vol. 5, no. 2, pp. 247–253, 2021, doi: [10.29207/resti.v5i2.3022](https://doi.org/10.29207/resti.v5i2.3022).

[5] N. A. S. Laudza and H. Sofyan, "Evaluasi Kualitas Sistem Informasi Akademik dengan Standar ISO/IEC 25010 (Studi Kasus: Universitas ABC)," *Telematika: Jurnal Informatika dan Teknologi Informasi*, vol. 21, no. 2, pp. 158–172, 2024, doi: [10.31315/telematika.v21i2.12406](https://doi.org/10.31315/telematika.v21i2.12406).

[6] R. S. Pressman and B. R. Maxim, *Software Engineering: A Practitioner's Approach*, 9th ed. New York, NY, USA: McGraw-Hill Education, 2020.

[7] D. Murdiani and M. Sobirin, "Perbandingan Metodologi Waterfall dan RAD (Rapid Application Development) dalam Pengembangan Sistem Informasi," *Jurnal Informatika Teknologi dan Sains (JINTEKS)*, vol. 4, no. 4, pp. 302–306, 2022, doi: [10.51401/jinteks.v4i4.2008](https://doi.org/10.51401/jinteks.v4i4.2008).

[8] A. Z. D. N. Adiya, D. L. Anggraeni, and I. Albana, "Analisa Perbandingan Penggunaan Metodologi Pengembangan Perangkat Lunak (Waterfall, Prototype, Iterative, Spiral, Rapid Application Development (RAD))," *Merkurius: Jurnal Riset Sistem Informasi dan Teknik Informatika*, vol. 2, no. 4, pp. 122–134, 2024, doi: [10.61132/merkurius.v2i4.148](https://doi.org/10.61132/merkurius.v2i4.148).

[9] J. Martin, *Rapid Application Development*. New York, NY, USA: Macmillan Publishing Company, 1991.

[10] M. A. Fauzi, H. Tribiakto, A. Moniva, F. Amir, I. K. Ilyas, and E. Utami, "Systematic Literature Reviews on Rapid Application Development Information System," *Bulletin of Computer Science and Electrical Engineering (BCSEE)*, vol. 4, no. 1, pp. 57–64, 2023, doi: [10.25008/bcsee.v4i1.1181](https://doi.org/10.25008/bcsee.v4i1.1181).

[11] R. Aryanti, E. Fitriani, D. Ardiansyah, and A. Saepudin, "Penerapan Metode Rapid Application Development Dalam Pengembangan Sistem Informasi Akademik Berbasis Web," *Paradigma - Jurnal Komputer dan Informatika*, vol. 23, no. 2, pp. 174–181, 2021, doi: [10.31294/p.v23i2.11170](https://doi.org/10.31294/p.v23i2.11170).

[12] H. Suwandi, Harlinda, and S. H. Mansyur, "Implementation of a School Information System Using Rapid Application Development Method," *Jurnal Teknik Informatika (JUTIF)*, vol. 3, no. 6, pp. 1501–1512, 2022, doi: [10.20884/1.jutif.2022.3.6.332](https://doi.org/10.20884/1.jutif.2022.3.6.332).

[13] A. Fergina, A. Sujjada, and F. Alviqih, "Implementasi Sistem Informasi Akademik Menerapkan Metode Rapid Application Development," *KLIK: Kajian Ilmiah Informatika dan Komputer*, vol. 3, no. 6, pp. 1310–1319, 2023, doi: [10.30865/klik.v3i6.854](https://doi.org/10.30865/klik.v3i6.854).

[14] S. Mulyati, A. Herdiansah, R. Taufiq, D. Y. Prianggodo, and S. Bukhori, "Implementasi Rapid Application Development (RAD) Studi Kasus Pengembangan Sistem Informasi Sekolah Yayasan Al Abaniyah," *JIKA (Jurnal Informatika)*, vol. 8, no. 2, pp. 156–162, 2024, doi: [10.31000/jika.v8i2.10268](https://doi.org/10.31000/jika.v8i2.10268).

[15] M. N. Nasution and R. Maulana, "Development of Web-Based Academic Information System Application Using Laravel Framework: Case Study at SMK Assalam Depok," *Jurnal Informatika Terpadu*, vol. 10, no. 2, pp. 156–164, 2024, doi: [10.54914/jit.v10i2.1436](https://doi.org/10.54914/jit.v10i2.1436).

[16] A. E. Nanda, V. P. Rantung, and K. Santa, "Development of a Web-Based Batak Simalungun Regional Language Corpus Using the Rapid Application Development Method," *Jurnal Teknik Informatika (JUTIF)*, vol. 5, no. 4, pp. 549–558, 2024, doi: [10.52436/1.jutif.2024.5.4.2210](https://doi.org/10.52436/1.jutif.2024.5.4.2210).

[17] T. Tasyabila, V. Sihombing, and F. A. Nasution, "Implementation of the RAD Method to Build Catering Application Android-based," *Sinkron: Jurnal dan Penelitian Teknik Informatika*, vol. 7, no. 2, pp. 657–662, 2022, doi: [10.33395/sinkron.v7i2.11421](https://doi.org/10.33395/sinkron.v7i2.11421).

[18] A. Riyanto, A. J. Maturidi, and R. Khair, "Application of Rapid Application Development (RAD) in the E-Career System: A Startup Approach," *The Indonesian Journal of Computer Science*, vol. 13, no. 6, pp. 9293–, 2024, doi: [10.33022/ijcs.v13i6.4450](https://doi.org/10.33022/ijcs.v13i6.4450).

[19] K. S. Utami, N. P. Sastra, and D. M. Wiharta, "Pengembangan Metode Autentikasi pada Sistem Presensi Berbasis Aplikasi Mobile," *Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)*, vol. 5, no. 4, pp. 615–623, 2021, doi: [10.29207/resti.v5i4.3110](https://doi.org/10.29207/resti.v5i4.3110).

[20] D. Kurniadi, A. Mulyani, and I. Muliana, "Prediction System for Problem Students using k-Nearest Neighbor and Strength and Difficulties Questionnaire," *Jurnal Online Informatika (JOIN)*, vol. 6, no. 1, pp. 53–62, 2021, doi: [10.15575/join.v6i1.701](https://doi.org/10.15575/join.v6i1.701).

[21] *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model*, ISO/IEC 25010:2023, 2nd ed., International Organization for Standardization, Geneva, Switzerland, 2023.

[22] M. D. Mulyawan, I. N. S. Kumara, I. B. A. Swamardika, and K. O. Saputra, "Kualitas Sistem Informasi Berdasarkan ISO/IEC 25010: Literature Review," *Majalah Ilmiah Teknologi Elektro*, vol. 20, no. 1, pp. 15–22, 2021, doi: [10.24843/MITE.2021.v20i01.P02](https://doi.org/10.24843/MITE.2021.v20i01.P02).

[23] E. Susanti and T. E. Tarigan, "Penilaian Kualitas Sistem Informasi Menggunakan ISO/IEC 25010 Dengan Metode Profile Matching," *Jutisi: Jurnal Ilmiah Teknik Informatika dan Sistem Informasi*, vol. 12, no. 1, pp. 307–315, 2023, doi: [10.35889/jutisi.v12i1.1189](https://doi.org/10.35889/jutisi.v12i1.1189).

[24] S. Ismiati, F. P. Aditiawan, and A. L. Nurlaili, "Black Box Testing with the Equivalence Partitioning and Cause Effect Graph Method in Archive Information System," *Jurnal Teknik Informatika (JUTIF)*, vol. 5, no. 4, pp. 981–990, 2024, doi: [10.52436/1.jutif.2024.5.4.1944](https://doi.org/10.52436/1.jutif.2024.5.4.1944).

[25] H. Raihan and A. Voutama, "Pengujian Black Box Pada Aplikasi Database Perguruan Tinggi dengan Teknik Equivalence Partition," *Antivirus: Jurnal Ilmiah Teknik Informatika*, vol. 17, no. 1, pp. 1–18, 2023, doi: [10.35457/antivirus.v17i1.2501](https://doi.org/10.35457/antivirus.v17i1.2501).

[26] D. Widhyaestoeti, S. Iqram, S. N. Mutiyah, and Y. Khairunnisa, "Black Box Testing Equivalence Partitions for Front-End Testing on Academic Systems SITODA," *Jurnal Ilmiah Teknologi Informasi Terapan (JITTER)*, vol. 7, no. 3, pp. 211–216, 2021, doi: [10.33197/jitter.vol7.iss3.2021.626](https://doi.org/10.33197/jitter.vol7.iss3.2021.626).

[27] A. Amalia, S. W. P. Hamidah, and T. Kristanto, "Pengujian Black Box Menggunakan Teknik Equivalence Partitions Pada Aplikasi E-Learning Berbasis Web," *Building of Informatics, Technology and Science (BITS)*, vol. 3, no. 3, pp. 269–274, 2021, doi: [10.47065/bits.v3i3.1062](https://doi.org/10.47065/bits.v3i3.1062).

[28] P. A. D. A. Santi, R. Afwani, M. A. Albar, S. E. Anjarwani, and A. Z. Mardiansyah, "Black Box Testing with Equivalence Partitioning and Boundary Value Analysis Methods (Study Case: Academic Information System of Mataram University)," in *Proc. First Mandalika Int. Multi-Conf. Sci. Eng. (MIMSE)*, Atlantis Press, 2022, pp. 207–219, doi: [10.2991/978-94-6463-084-8_19](https://doi.org/10.2991/978-94-6463-084-8_19).

[29] J. Brooke, "SUS: A quick and dirty usability scale," in *Usability Evaluation in Industry*, P. W. Jordan, B. Thomas, B. A. Weerdmeester, and I. L. McClelland, Eds. London, UK: Taylor & Francis, 1996, pp. 189–194.

[30] A. Bangor, P. T. Kortum, and J. T. Miller, "An Empirical Evaluation of the System Usability Scale," *International Journal of Human–Computer Interaction*, vol. 24, no. 6, pp. 574–594, 2008, doi: [10.1080/10447310802205776](https://doi.org/10.1080/10447310802205776).

[31] V. Y. P. Ardhana and M. D. Mulyodiputro, "Pengujian Usability Sistem Informasi Akademik (SISKA) Universitas Qamarul Huda Badaruddin Menggunakan System Usability Scale (SUS)," *SainsTech Innovation Journal*, vol. 6, no. 2, pp. 421–427, 2023, doi: [10.37824/sij.v6i2.2023.598](https://doi.org/10.37824/sij.v6i2.2023.598).

[32] R. L. Rahardian, S. Khodijah, and C. A. Rizki, "Evaluation of the Usability of the Academic Information System Using the System Usability Scale (SUS) Method," *Journal of Computer Science Artificial Intelligence and Communications (JOCSAIC)*, vol. 2, no. 2, pp. 62–66, 2025, doi: [10.64803/jocsaic.v2i2.62](https://doi.org/10.64803/jocsaic.v2i2.62).

[33] T. Hariyanti, O. U. Ilma, and Ramadiani, "Evaluasi Kualitas Sistem Informasi Akademik Menggunakan Metode System Usability Scale di SMK Negeri 2 Sangatta Utara," *DIKSI: Jurnal Kajian Pendidikan dan Sosial*, vol. 6, no. 4, pp. 615–622, 2025, doi: [10.53299/diksi.v6i4.2426](https://doi.org/10.53299/diksi.v6i4.2426).

---

## Lampiran: Panduan Kesiapan *Submit* Jurnal SINTA 2

### A. Rekomendasi Target Jurnal SINTA 2 (Informatika / Sistem Informasi)
1. **Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)** — IAII (`jurnal.iaii.or.id`)
2. **JUTIF (Jurnal Teknik Informatika)** — Universitas Jenderal Soedirman (`jutif.if.unsoed.ac.id`)
3. **JNTETI (Jurnal Nasional Teknik Elektro dan Teknologi Informasi)** — Universitas Gadjah Mada
4. **Khazanah Informatika: Jurnal Ilmu Komputer dan Informatika** — Universitas Muhammadiyah Surakarta (`journals.ums.ac.id`)
5. **Sinkron: Jurnal dan Penelitian Teknik Informatika** — Politeknik Ganesha Medan (`jurnal.polgan.ac.id`)
6. **Jurnal Sistem Informasi (JSI)** — Fasilkom Universitas Indonesia
7. **JTIIK (Jurnal Teknologi Informasi dan Ilmu Komputer)** — Universitas Brawijaya

*(Selalu cek ulang status akreditasi terbaru di portal SINTA Kemdiktisaintek, template `.docx`/LaTeX, kebijakan bahasa Inggris/Indonesia, serta jadwal Call for Paper sebelum mengirim naskah.)*

### B. Daftar Periksa (*Checklist*) Sebelum *Submit*
- [ ] **Ganti seluruh `[placeholder]`** pada Judul/Abstrak/Tabel 4–7/Kesimpulan dengan data empiris riil (nama institusi, jumlah responden, log durasi RAD, hasil pengujian *Black-Box EP*, skor SUS aktual, hasil uji beban JMeter/k6).
- [ ] **Lampirkan tangkapan layar (*screenshot*) aplikasi asli** resolusi minimal 300 DPI (halaman Login, Dasbor Admin/Pimpinan, Form KRS dengan notifikasi validasi bentrok, halaman KHS/Transkrip, dan Log *Audit Trail*).
- [ ] **Lengkapi halaman akhir referensi [18]** (*IJCS* Vol. 13 Issue 6) dari PDF asli artikelnya agar metadata rentang halaman penuh tercantum rapi.
- [ ] **Kelola sitasi dengan Mendeley/Zotero** menggunakan *style* IEEE (atau gaya yang diminta template jurnal tujuan) dan pastikan seluruh tautan DOI aktif.
- [ ] **Uji plagiasi/kemiripan** (Turnitin/iThenticate) dengan target $< 15\text{–}20\%$ sebelum submisi.
- [ ] **Sesuaikan bahasa**: beberapa jurnal SINTA 2 (seperti JUTIF/Sinkron/JSI) mensyaratkan atau memprioritaskan naskah dalam Bahasa Inggris akademik.
- [ ] **Periksa keterlibatan data pribadi**: samarkan NIM, NIDN, email asli, atau nama mahasiswa/dosen pada tangkapan layar aplikasi (*anonymization*).
