# Today I Learned (TIL)

> Catatan harian ringkas berisi fakta atau trivia programming.

---

## 📚 Daftar Isi

- [2026-11-09: Asal Usul Nama "Git"](#2026-11-09-asal-usul-nama-git)
- [2026-11-10: Efisiensi Forking Workflow & Cross-Repository PR](#2026-11-10-efisiensi-forking-workflow--cross-repository-pr)
- [2026-11-11: Perbedaan `isset()` dan `empty()` dalam PHP](#2026-11-11-perbedaan-isset-dan-empty-dalam-php)
- [2026-11-12: Perbedaan `include` dan `require` dalam PHP](#2026-11-12-perbedaan-include-dan-require-dalam-php)
- [2026-11-13: Perbedaan Operator `==` dan `===` dalam PHP](#2026-11-13-perbedaan-operator--dan--dalam-php)
- [2026-11-14: Mengapa `NULL = NULL` Menghasilkan `UNKNOWN` di SQL](#2026-11-14-mengapa-null--null-menghasilkan-unknown-di-sql)
- [2026-11-15: Jebakan Perilaku `typeof null === "object"` di JavaScript](#2026-11-15-jebakan-perilaku-typeof-null--object-di-javascript)
- [2026-11-16: Mengapa `HttpOnly` Cookie Penting untuk Mencegah Pencurian Sesi XSS](#2026-11-16-mengapa-httponly-cookie-penting-untuk-mencegah-pencurian-sesi-xss)
- [2026-11-17: Jebakan `z-index` dan Stacking Context dalam CSS](#2026-11-17-jebakan-z-index-dan-stacking-context-dalam-css)
- [2026-11-18: Mengapa `chmod 777` Berbahaya dan Cara Membaca Izin File Linux](#2026-11-18-mengapa-chmod-777-berbahaya-dan-cara-membaca-izin-file-linux)
- [2026-11-19: Mengenal N+1 Query Problem dan Cara Menghindarinya](#2026-11-19-mengenal-n1-query-problem-dan-cara-menghindarinya)
- [2026-11-20: Perbedaan HTTP Status Code `401 Unauthorized` dan `403 Forbidden`](#2026-11-20-perbedaan-http-status-code-401-unauthorized-dan-403-forbidden)
- [2026-11-21: Mengapa `git revert` Lebih Aman daripada `git reset` di Branch Publik](#2026-11-21-mengapa-git-revert-lebih-aman-daripada-git-reset-di-branch-publik)
- [2026-11-22: Perbedaan Debouncing dan Throttling dalam JavaScript](#2026-11-22-perbedaan-debouncing-dan-throttling-dalam-javascript)
- [2026-11-23: Mengapa `SELECT *` Menghambat Optimasi Covering Index di SQL](#2026-11-23-mengapa-select--menghambat-optimasi-covering-index-di-sql)
- [2026-11-24: Risiko Keamanan `target="_blank"` Tanpa `rel="noopener"`](#2026-11-24-risiko-keamanan-target_blank-tanpa-relnoopener)
- [2026-11-25: Bagaimana Atribut `SameSite` pada Cookie Mencegah Serangan CSRF](#2026-11-25-bagaimana-atribut-samesite-pada-cookie-mencegah-serangan-csrf)
- [2026-11-26: Perbedaan Operator `&&`, `||`, dan `;` saat Menggabungkan Perintah di Terminal](#2026-11-26-perbedaan-operator--dan--saat-menggabungkan-perintah-di-terminal)
- [2026-11-27: Perbedaan `Promise.all()` dan `Promise.allSettled()` dalam JavaScript](#2026-11-27-perbedaan-promiseall-dan-promiseallsettled-dalam-javascript)
- [2026-11-28: Mengapa `utf8mb4` Wajib Digunakan di MySQL/MariaDB untuk Dukungan Emoji](#2026-11-28-mengapa-utf8mb4-wajib-digunakan-di-mysqlmariadb-untuk-dukungan-emoji)
- [2026-11-29: Cara Kerja `ETag` dalam Menghemat Bandwidth HTTP Caching](#2026-11-29-cara-kerja-etag-dalam-menghemat-bandwidth-http-caching)
- [2026-11-30: Mengapa `0.1 + 0.2 !== 0.3` dan Larangan Memakai `FLOAT` untuk Data Uang](#2026-11-30-mengapa-01--02--03-dan-larangan-memakai-float-untuk-data-uang)
- [2026-12-01: Mengapa File Biner Besar Membuat Repositori Git Membengkak dan Cara Kerja Git LFS](#2026-12-01-mengapa-file-biner-besar-membuat-repositori-git-membengkak-dan-cara-kerja-git-lfs)
- [2026-12-02: Mengapa `padding-top` dan `padding-bottom` Persentase di CSS Dihitung dari Lebar Elemen](#2026-12-02-mengapa-padding-top-dan-padding-bottom-persentase-di-css-dihitung-dari-lebar-elemen)
- [2026-12-03: Aturan Leftmost Prefix pada Composite Index SQL](#2026-12-03-aturan-leftmost-prefix-pada-composite-index-sql)
- [2026-12-04: Mengapa `Promise.then()` Selalu Dieksekusi Sebelum `setTimeout(..., 0)` di Event Loop](#2026-12-04-mengapa-promisethen-selalu-dieksekusi-sebelum-settimeout-0-di-event-loop)
- [2026-12-05: Bagaimana Preflight Request (`OPTIONS`) Bekerja pada mekanisme CORS](#2026-12-05-bagaimana-preflight-request-options-bekerja-pada-mekanisme-cors)
- [2026-12-06: Pentingnya Konsep Idempotency dalam Desain REST API](#2026-12-06-pentingnya-konsep-idempotency-dalam-desain-rest-api)
- [2026-12-07: Optimistic Locking vs Pessimistic Locking untuk Mencegah Race Condition di Database](#2026-12-07-optimistic-locking-vs-pessimistic-locking-untuk-mencegah-race-condition-di-database)
- [2026-12-08: Mengapa Algoritma Hash Cepat (MD5/SHA-256) Berbahaya untuk Menyimpan Password](#2026-12-08-mengapa-algoritma-hash-cepat-md5sha-256-berbahaya-untuk-menyimpan-password)
- [2026-12-09: Perbedaan Atribut `defer` dan `async` saat Memuat File JavaScript di HTML](#2026-12-09-perbedaan-atribut-defer-dan-async-saat-memuat-file-javascript-di-html)
- [2026-12-10: Mengapa Dua String yang Terlihat Identik Bisa Bernilai `false` Saat Dibandingkan (Unicode Normalization)](#2026-12-10-mengapa-dua-string-yang-terlihat-identik-bisa-bernilai-false-saat-dibandingkan-unicode-normalization)
- [2026-12-11: Perbedaan `git merge` dan `git rebase` serta Aturan Emas Rebase](#2026-12-11-perbedaan-git-merge-dan-git-rebase-serta-aturan-emas-rebase)
- [2026-12-12: Payload JWT Bukanlah Terenkripsi Melainkan Hanya Di-encode Base64Url](#2026-12-12-payload-jwt-bukanlah-terenkripsi-melainkan-hanya-di-encode-base64url)
- [2026-12-13: Dilema Soft Delete vs Hard Delete dalam Perancangan Database](#2026-12-13-dilema-soft-delete-vs-hard-delete-dalam-perancangan-database)
- [2026-12-14: Bagaimana JavaScript Closure Bisa Memicu Memory Leak Jika Tidak Hati-hati](#2026-12-14-bagaimana-javascript-closure-bisa-memicu-memory-leak-jika-tidak-hati-hati)
- [2026-12-15: Mengapa Perubahan Record DNS Tidak Langsung Aktif dan Peran TTL](#2026-12-15-mengapa-perubahan-record-dns-tidak-langsung-aktif-dan-peran-ttl)
- [2026-12-16: Mengapa ID Angka Raksasa di JSON Bisa Berubah Nilai di JavaScript (`MAX_SAFE_INTEGER`)](#2026-12-16-mengapa-id-angka-raksasa-di-json-bisa-berubah-nilai-di-javascript-max_safe_integer)
- [2026-12-17: Perbedaan `stdout` dan `stderr` saat Mengarahkan Output di Terminal](#2026-12-17-perbedaan-stdout-dan-stderr-saat-mengarahkan-output-di-terminal)
- [2026-12-18: Mengapa `box-sizing: border-box` Menjadi Standar Wajib di CSS Modern](#2026-12-18-mengapa-box-sizing-border-box-menjadi-standar-wajib-di-css-modern)
- [2026-12-19: Mengapa Operasi Multi-Tabel Wajib Dibungkus Database Transaction (ACID)](#2026-12-19-mengapa-operasi-multi-tabel-wajib-dibungkus-database-transaction-acid)
- [2026-12-20: Mengapa Rate Limiting Penting dan Cara Kerja Kode Status HTTP `429`](#2026-12-20-mengapa-rate-limiting-penting-dan-cara-kerja-kode-status-http-429)
- [2026-12-21: Menyelamatkan Perubahan Belum Selesai dengan `git stash` Tanpa Mengotori Riwayat Commit](#2026-12-21-menyelamatkan-perubahan-belum-selesai-dengan-git-stash-tanpa-mengotori-riwayat-commit)
- [2026-12-22: Perbedaan `localStorage` dan `sessionStorage` serta Batasannya](#2026-12-22-perbedaan-localstorage-dan-sessionstorage-serta-batasannya)
- [2026-12-23: Mengapa Pola Post-Redirect-Get (PRG) Mencegah Duplikasi Data Form Saat Refresh](#2026-12-23-mengapa-pola-post-redirect-get-prg-mencegah-duplikasi-data-form-saat-refresh)
- [2026-12-24: Perbedaan `COUNT(*)` dan `COUNT(kolom)` Saat Ada Nilai `NULL` di SQL](#2026-12-24-perbedaan-count-dan-countkolom-saat-ada-nilai-null-di-sql)
- [2026-12-25: Perbedaan `display: none`, `visibility: hidden`, dan `opacity: 0` di CSS](#2026-12-25-perbedaan-display-none-visibility-hidden-dan-opacity-0-di-css)
- [2026-12-26: Perbedaan `event.preventDefault()` dan `event.stopPropagation()` di JavaScript](#2026-12-26-perbedaan-eventpreventdefault-dan-eventstoppropagation-di-javascript)
- [2026-12-27: Perbedaan Metode HTTP `PUT` dan `PATCH` untuk Memperbarui Data](#2026-12-27-perbedaan-metode-http-put-dan-patch-untuk-memperbarui-data)
- [2026-12-28: Mengambil Satu Commit Spesifik dari Branch Lain dengan `git cherry-pick`](#2026-12-28-mengambil-satu-commit-spesifik-dari-branch-lain-dengan-git-cherry-pick)
- [2026-12-29: Perbedaan `UNION` dan `UNION ALL` dalam Menggabungkan Hasil Query SQL](#2026-12-29-perbedaan-union-dan-union-all-dalam-menggabungkan-hasil-query-sql)
- [2026-12-30: Perbedaan Operator `??` (Nullish Coalescing) dan `||` (Logical OR) di JavaScript](#2026-12-30-perbedaan-operator--nullish-coalescing-dan--logical-or-di-javascript)
- [2026-12-31: Jebakan Format Tanggal `YYYY` vs `yyyy` yang Sering Memicu Bug di Akhir Tahun](#2026-12-31-jebakan-format-tanggal-yyyy-vs-yyyy-yang-sering-memicu-bug-di-akhir-tahun)
- [2027-01-01: Mencari Commit Penyebab Bug Secara Cepat dengan `git bisect`](#2027-01-01-mencari-commit-penyebab-bug-secara-cepat-dengan-git-bisect)
- [2027-01-02: Mengapa Prepared Statements Kebal Terhadap SQL Injection](#2027-01-02-mengapa-prepared-statements-kebal-terhadap-sql-injection)

---

### 2026-11-09: Asal Usul Nama "Git"

Linus Torvalds menamai _software_ buatan ini secara humoris dan ironis. Dalam bahasa gaul Inggris (_British slang_), kata **"git"** adalah sebutan kasar yang berarti "orang yang tidak menyenangkan, bodoh, atau menyebalkan". Linus berseloroh, _"Saya orang yang egois, jadi saya menamai semua proyek saya sesuai nama saya sendiri: pertama Linux, dan sekarang Git."_

Secara teknis, Linus menyebut Git sebagai singkatan fleksibel tergantung _mood_ pengembangnya: jika kinerjanya bagus maka berarti _Global Information Tracker_, namun jika terjadi _error_ atau masalah pada sistem, maka Git berarti _Global Information Trash_.

---

### 2026-11-10: Efisiensi Forking Workflow & Cross-Repository PR

Pull Request (PR) pada repositori hasil _fork_ dapat dilakukan secara langsung lintas repositori (_cross-repository_) dari branch fitur milik kita ke branch utama (_main_) repositori pemilik asli (_upstream_).

Kita tidak perlu memindahkan atau me-merge perubahan tersebut ke branch _main_ di akun kita sendiri terlebih dahulu. Setelah PR diterima oleh pemilik repositori asli, kita cukup mengeksekusi fitur **Sync Fork** di GitHub untuk menyelaraskan branch _main_ kita secara instan.

---

### 2026-11-11: Perbedaan isset() dan empty() dalam PHP

Dalam PHP, isset() dan empty() sama-sama digunakan untuk memeriksa suatu variabel, tetapi memiliki fungsi yang berbeda. isset() memeriksa apakah variabel sudah didefinisikan dan nilainya bukan null, sedangkan empty() memeriksa apakah variabel tidak memiliki nilai atau dianggap kosong. Nilai seperti 0, "0", false, null, dan string kosong ("") dianggap kosong oleh empty(). Hal yang perlu diperhatikan adalah variabel yang belum didefinisikan akan menghasilkan false ketika diperiksa menggunakan kedua fungsi tersebut. Oleh karena itu, gunakan isset() ketika ingin memastikan variabel tersedia dan tidak bernilai null, sedangkan empty() ketika ingin memastikan variabel memiliki nilai yang tidak kosong.

---

### 2026-11-12: Perbedaan include dan require dalam PHP

PHP menyediakan include dan require untuk menyisipkan isi file PHP lain ke dalam file yang sedang dijalankan. Keduanya berguna untuk menghindari penulisan kode berulang, misalnya ketika memisahkan bagian header, footer, atau konfigurasi database ke dalam file tersendiri. Perbedaan utamanya terletak pada penanganan kesalahan ketika file yang dipanggil tidak ditemukan. include akan menghasilkan peringatan (warning), tetapi eksekusi program tetap dilanjutkan. Sebaliknya, require akan menghasilkan kesalahan fatal (Error) sehingga eksekusi program dihentikan. Oleh karena itu, require lebih tepat digunakan untuk file yang wajib tersedia agar aplikasi dapat berjalan, seperti konfigurasi database, sedangkan include dapat digunakan untuk bagian tambahan yang tidak selalu wajib ditampilkan.

---

### 2026-11-13: Perbedaan Operator == dan === dalam PHP

Dalam PHP, operator == dan === sama-sama digunakan untuk membandingkan dua nilai, tetapi memiliki aturan perbandingan yang berbeda. Operator == (loose comparison) hanya membandingkan nilai tanpa mengharuskan tipe datanya sama, sehingga PHP dapat melakukan konversi tipe data secara otomatis (type juggling). Sebaliknya, operator === (strict comparison) membandingkan nilai sekaligus tipe datanya. Sebagai contoh, 5 == "5" menghasilkan true karena nilainya dianggap sama setelah konversi tipe data, sedangkan 5 === "5" menghasilkan false karena satu nilai bertipe integer dan yang lainnya string. Oleh karena itu, operator === lebih disarankan ketika ingin memastikan nilai dan tipe data benar-benar sama sehingga menghindari hasil perbandingan yang tidak terduga.

---

### 2026-11-14: Mengapa `NULL = NULL` Menghasilkan `UNKNOWN` di SQL

Dalam SQL, `NULL` bukanlah sebuah nilai kosong atau nol, melainkan penanda bahwa suatu data **tidak diketahui** (_unknown_) atau belum ada. Karena sifatnya yang tidak diketahui, membandingkan dua nilai `NULL` menggunakan operator `=` (seperti `WHERE deleted_at = NULL`) tidak akan menghasilkan `TRUE`, melainkan `UNKNOWN`—yang pada klausa `WHERE` diperlakukan sama seperti `FALSE`.

Itulah sebabnya _query_ `SELECT * FROM users WHERE deleted_at = NULL` selalu mengembalikan nol baris meskipun kolom tersebut banyak yang kosong. Untuk memeriksa keberadaan `NULL` secara akurat di SQL, wajib gunakan operator khusus **`IS NULL`** atau **`IS NOT NULL`**.

---

### 2026-11-15: Jebakan Perilaku `typeof null === "object"` di JavaScript

Jika kamu menjalankan `typeof null` di JavaScript, hasilnya adalah `"object"`, bukan `"null"`. Perilaku ini sebenarnya adalah _bug_ historis sejak versi pertama JavaScript pada tahun 1995 yang tidak pernah diperbaiki demi menjaga kompatibilitas dengan jutaan situs web lama (_backward compatibility_).

Pada implementasi awal mesin JavaScript, tipe data direpresentasikan menggunakan _type tag_ 32-bit, di mana tag `000` menandakan sebuah objek. Sementara itu, nilai `null` direpresentasikan sebagai _NULL pointer_ (`0x00` yang seluruh bitnya nol), sehingga mesin keliru membacanya sebagai `"object"`. Oleh karena itu, jangan pernah mengandalkan `typeof x === "object"` saja untuk mengecek objek; pastikan juga menambahkan kondisi `x !== null`.

---

### 2026-11-16: Mengapa `HttpOnly` Cookie Penting untuk Mencegah Pencurian Sesi XSS

Secara _default_, _cookie_ yang disimpan di _browser_ dapat dibaca dan dimodifikasi oleh JavaScript melalui properti `document.cookie`. Jika aplikasi web memiliki celah _Cross-Site Scripting_ (XSS), skrip berbahaya dari pihak ketiga bisa mencuri _session ID_ atau token autentikasi pengguna hanya dengan mengakses `document.cookie` lalu mengirimkannya ke server penyerang.

Dengan menambahkan atribut **`HttpOnly`** pada header `Set-Cookie` dari sisi _server_, _browser_ akan melarang akses JavaScript terhadap _cookie_ tersebut dan hanya mengirimkannya secara otomatis melalui permintaan HTTP/HTTPS. Meskipun tidak mencegah serangan XSS itu sendiri, `HttpOnly` membatasi dampak serangan sehingga _session hijacking_ jauh lebih sulit dilakukan.

---

### 2026-11-17: Jebakan `z-index` dan Stacking Context dalam CSS

Memberikan nilai `z-index: 9999` tidak selalu menjamin sebuah elemen akan tampil di lapisan paling depan. Dalam CSS, urutan tumpukan elemen (_layering_) tidak dihitung secara global, melainkan dibatasi oleh **`stacking context`** milik elemen induknya (_parent_).

Sebuah elemen induk akan menciptakan _stacking context_ baru apabila memiliki properti tertentu seperti `position` (selain `static`) dengan nilai `z-index` spesifik, `opacity` kurang dari `1`, `transform`, atau `filter`. Jika induk A memiliki `z-index: 1` dan induk B memiliki `z-index: 2`, maka elemen anak di dalam induk A tidak akan pernah bisa menutupi induk B meskipun diberi `z-index: 99999`. Memahami struktur _stacking context_ mencegah penumpukan angka `z-index` yang tidak perlu saat menata komponen seperti _navbar_, _dropdown_, dan _modal_.

---

### 2026-11-18: Mengapa `chmod 777` Berbahaya dan Cara Membaca Izin File Linux

Saat mengalami kendala _permission denied_ di Linux, menjalankan `chmod 777` sering dijadikan jalan pintas agar aplikasi langsung berjalan. Padahal, perintah ini memberikan hak akses penuh untuk membaca (`read` = 4), menulis (`write` = 2), dan mengeksekusi (`execute` = 1) file kepada tiga pihak sekaligus: pemilik file (_owner_), grup (_group_), dan semua pengguna lain di sistem (_others_).

Jika sebuah direktori publik web diberi izin `777`, siapa pun atau skrip berbahaya yang berhasil masuk ke _server_ dapat mengubah kode sumber maupun menyisipkan _malware_ dengan bebas. Sebagai standar keamanan produksi, gunakan **`755`** untuk direktori (pemilik memiliki akses penuh, sementara yang lain hanya bisa membaca dan masuk ke direktori) dan **`644`** untuk file biasa agar hanya pemilik yang dapat memodifikasi isinya.

---

### 2026-11-19: Mengenal N+1 Query Problem dan Cara Menghindarinya

_N+1 Query Problem_ terjadi ketika sebuah aplikasi mengeksekusi **1 _query_** utama untuk mengambil daftar data induk (misalnya 20 artikel blog), lalu menjalankan **N _query_** tambahan secara berulang di dalam _loop_ untuk mengambil data relasinya (misalnya nama penulis untuk masing-masing dari 20 artikel tersebut). Akibatnya, sistem melakukan 21 kali _round-trip_ ke _database_ hanya untuk memuat satu halaman.

Masalah performa ini sering tersembunyi di balik fitur _lazy loading_ bawaan ORM (seperti Eloquent di Laravel) saat data sampel masih sedikit, namun akan melambatkan aplikasi secara drastis ketika jumlah baris membengkak. Solusinya adalah menggunakan teknik **_eager loading_** (seperti `Article::with('author')->get()`), sehingga seluruh data relasi diambil sekaligus hanya dalam **2 _query_** terlepas dari berapa banyak baris data yang dimuat.

---

### 2026-11-20: Perbedaan HTTP Status Code `401 Unauthorized` dan `403 Forbidden`

Meskipun namanya mengandung kata _Unauthorized_, status kode **`401 Unauthorized`** sebenarnya merujuk pada kegagalan **autentikasi** (_unauthenticated_). Kode ini muncul ketika pengguna belum _login_, tidak menyertakan kredensial, atau token aksesnya sudah kedaluwarsa, sehingga server belum mengenali siapa yang mengirim permintaan tersebut.

Sebaliknya, **`403 Forbidden`** berkaitan dengan **otorisasi** (_authorization_). Pada kondisi ini, server sudah mengetahui dan memverifikasi identitas pengguna, tetapi akun tersebut memang tidak memiliki hak akses (_permission_) untuk membuka sumber daya yang diminta—misalnya pengguna biasa mencoba mengakses halaman dasbor admin. Singkatnya: `401` berarti _"kamu siapa?"_, sedangkan `403` berarti _"aku tahu kamu siapa, tapi kamu tidak boleh masuk"_.

---

### 2026-11-21: Mengapa `git revert` Lebih Aman daripada `git reset` di Branch Publik

Ketika sebuah _commit_ yang sudah di-_push_ ke _remote repository_ (seperti GitHub) ternyata mengandung _bug_, menggunakan `git reset --hard` untuk menghapusnya dapat merusak riwayat _commit_ rekan tim lain. Hal ini terjadi karena `git reset` menulis ulang sejarah (_history rewriting_) dan memaksa pengembang melakukan `git push --force`, yang berisiko memicu konflik parah pada salinan lokal anggota tim lainnya.

Sebagai solusi yang aman untuk _branch_ publik atau bersama (`main`/`develop`), gunakan **`git revert <commit-hash>`**. Perintah ini tidak menghapus _commit_ lama, melainkan membuat **satu _commit_ baru** yang secara otomatis membalikkan seluruh perubahan dari _commit_ bermasalah tersebut. Dengan begitu, _bug_ teratasi tanpa mengubah sejarah Git yang sudah ada dan tetap bisa di-_push_ secara normal.

---

### 2026-11-22: Perbedaan Debouncing dan Throttling dalam JavaScript

_Event_ seperti `input` pada kolom pencarian, `scroll`, atau `resize` dapat terpicu puluhan kali dalam satu detik. Jika setiap pemicu langsung menjalankan fungsi berat atau permintaan API (_API request_), performa _browser_ akan melambat dan _server_ terbebani. Untuk mengendalikannya, digunakan teknik _debouncing_ dan _throttling_.

**Debouncing** menunda eksekusi fungsi hingga pengguna **berhenti memicu _event_** selama jeda waktu tertentu (misalnya 300ms)—sangat ideal untuk fitur _live search_ agar _request_ baru dikirim setelah pengguna selesai mengetik. Sebaliknya, **throttling** membatasi eksekusi fungsi agar hanya berjalan **maksimal satu kali dalam setiap interval waktu tertentu** meskipun _event_ terus berlangsung, sehingga lebih cocok untuk memantau posisi _scroll_ halaman atau pergerakan kursor.

---

### 2026-11-23: Mengapa `SELECT *` Menghambat Optimasi Covering Index di SQL

Menggunakan `SELECT *` di lingkungan produksi tidak hanya memboroskan _bandwidth_ jaringan dan memori karena menarik kolom besar yang tidak terpakai (seperti kolom `TEXT` atau `BLOB`), tetapi juga menggagalkan optimasi **_covering index_** (_Index-Only Scan_) pada mesin _database_.

Ketika kamu hanya memilih kolom spesifik yang kebetulan sudah tercakup di dalam sebuah _index_ (misalnya `SELECT id, email FROM users WHERE email = '...'`), _database_ dapat langsung mengembalikan hasil hanya dari struktur _index_ tanpa perlu membaca baris data aslinya di disk (_table lookup_). Sebaliknya, `SELECT *` memaksa _database_ mengambil seluruh kolom yang tidak ada di dalam _index_, sehingga operasi I/O disk meningkat drastis saat jumlah baris mencapai ratusan ribu.

---

### 2026-11-24: Risiko Keamanan `target="_blank"` Tanpa `rel="noopener"`

Membuka tautan eksternal di tab baru menggunakan `target="_blank"` memiliki celah keamanan klasik yang disebut **_reverse tabnabbing_**. Secara bawaan pada _browser_ versi lama, tab baru yang terbuka mendapatkan akses parsial ke objek `window.opener` milik halaman asal, sehingga situs eksternal tersebut dapat memanipulasi URL tab asal (misalnya mengarahkannya ke halaman _phishing_ palsu tanpa disadari pengguna).

Selain risiko keamanan, tab baru tersebut juga berbagi _process_ yang sama dengan tab asal, sehingga skrip berat di halaman tujuan dapat memperlambat kinerja halaman kita. Meskipun _browser_ modern kini otomatis menerapkan perilaku `noopener` pada `target="_blank"`, menambahkan atribut **`rel="noopener noreferrer"`** secara eksplisit tetap menjadi praktik terbaik (_best practice_) untuk kompatibilitas lintas _browser_ serta menjaga privasi header `Referer`.

---

### 2026-11-25: Bagaimana Atribut `SameSite` pada Cookie Mencegah Serangan CSRF

_Cross-Site Request Forgery_ (CSRF) terjadi ketika situs berbahaya memaksa _browser_ pengguna mengirimkan permintaan (_request_) ke situs lain tempat pengguna sedang _login_. Karena _browser_ secara otomatis menyertakan _session cookie_ pada setiap permintaan ke domain tujuan, server mengira permintaan palsu tersebut sah dari pengguna.

Selain menggunakan _CSRF token_ di dalam _form_, _browser_ modern menyediakan perlindungan bawaan melalui atribut **`SameSite`** pada _cookie_ dengan tiga opsi utama: `Strict` (_cookie_ tidak pernah dikirim pada permintaan lintas situs), `Lax` (nilai _default_ _browser_ modern—_cookie_ hanya dikirim pada navigasi aman tingkat atas seperti klik tautan `GET`, bukan pada pengiriman _form_ `POST` atau `fetch` lintas domain), dan `None` (_cookie_ selalu dikirim, tetapi wajib disertai atribut `Secure` / HTTPS).

---

### 2026-11-26: Perbedaan Operator `&&`, `||`, dan `;` saat Menggabungkan Perintah di Terminal

Saat menjalankan beberapa perintah sekaligus dalam satu baris di terminal (seperti Git Bash atau Linux Shell), pemilihan operator pemisah menentukan apakah perintah berikutnya tetap berjalan ketika perintah sebelumnya gagal (_exit code_ bukan `0`).

- **`;` (Titik Koma)**: Menjalankan perintah secara berurutan tanpa peduli apakah perintah sebelumnya berhasil atau gagal.
- **`&&` (Logika AND)**: Hanya menjalankan perintah kedua apabila perintah pertama **berhasil** (`exit code 0`). Sangat krusial untuk alur krusial seperti `git add . && git commit -m "update" && git push` agar tidak mendorong perubahan yang gagal di-_commit_.
- **`||` (Logika OR)**: Kebalikan dari `&&`, hanya menjalankan perintah kedua apabila perintah pertama **gagal**—berguna sebagai mekanisme cadangan (_fallback_), misalnya `ping -c 1 google.com || echo "Koneksi terputus"`.

---

### 2026-11-27: Perbedaan `Promise.all()` dan `Promise.allSettled()` dalam JavaScript

Saat menjalankan beberapa permintaan _asynchronous_ secara bersamaan (misalnya memanggil tiga _endpoint_ API berbeda), developer sering menggunakan `Promise.all()`. Namun, `Promise.all()` memiliki perilaku **_fail-fast_**: jika satu saja _promise_ mengalami _reject_ (gagal), seluruh proses langsung berhenti dan melempar _error_ tanpa menunggu hasil dari _promise_ lainnya yang sebenarnya berhasil.

Untuk skenario di mana setiap tugas independen dan kita tetap membutuhkan laporan hasil dari semua operasi, gunakan **`Promise.allSettled()`**. Metode ini selalu menunggu hingga seluruh _promise_ selesai—baik berhasil maupun gagal—lalu mengembalikan array objek berisi status masing-masing (`{ status: "fulfilled", value }` atau `{ status: "rejected", reason }`), sehingga kegagalan satu layanan tidak meruntuhkan data dari layanan lainnya.

---

### 2026-11-28: Mengapa `utf8mb4` Wajib Digunakan di MySQL/MariaDB untuk Dukungan Emoji

Di dalam MySQL dan MariaDB, pengkodean karakter bernama `utf8` (kini menjadi alias dari `utf8mb3`) sebenarnya **bukanlah UTF-8 yang utuh**. Implementasi lama ini hanya mengalokasikan maksimal **3 _byte_** per karakter, sehingga hanya mampu menyimpan karakter dari _Basic Multilingual Plane_ (BMP) seperti huruf Latin, Arab, atau Kanji dasar.

Akibatnya, karakter modern yang membutuhkan **4 _byte_**—termasuk emoji (seperti 🚀 atau 📚), simbol matematika khusus, dan aksara langka—akan gagal disimpan atau terpotong jika kolom menggunakan `utf8`. Untuk mendukung seluruh standar karakter Unicode secara penuh, _database_ dan koneksi aplikasi wajib menggunakan **`utf8mb4`** (_UTF-8 Multi-Byte 4_) beserta _collation_ modern seperti `utf8mb4_unicode_ci` atau `utf8mb4_0900_ai_ci`.

---

### 2026-11-29: Cara Kerja `ETag` dalam Menghemat Bandwidth HTTP Caching

Saat _browser_ meminta sumber daya yang sama berulang kali (seperti respons JSON dari API atau file aset), server dapat menyematkan header **`ETag`** (_Entity Tag_) berisi kode _hash_ unik yang merepresentasikan versi terkini dari konten tersebut. _Browser_ kemudian menyimpan file beserta nilai `ETag` itu di dalam _cache_ lokal.

Pada permintaan berikutnya, _browser_ akan menyertakan nilai _hash_ tersebut melalui header `If-None-Match`. Jika data di server belum berubah, server tidak perlu mengirim ulang seluruh isi respons, melainkan cukup membalas dengan kode status **`304 Not Modified`** tanpa _body_ (_payload_ kosong). Mekanisme validasi ini memangkas penggunaan _bandwidth_ dan mempercepat waktu muat aplikasi secara signifikan.

---

### 2026-11-30: Mengapa `0.1 + 0.2 !== 0.3` dan Larangan Memakai `FLOAT` untuk Data Uang

Di hampir semua bahasa pemrograman modern (seperti JavaScript, PHP, dan Python), menjalankan ekspresi `0.1 + 0.2` menghasilkan `0.30000000000000004`, bukan `0.3`. Fenomena ini terjadi karena komputer menyimpan angka desimal pecahan menggunakan standar biner **_IEEE 754 floating-point_**. Sebagaimana pecahan `1/3` tidak bisa ditulis secara presisi dalam basis 10 (`0.3333...`), angka `0.1` dan `0.2` juga menjadi pecahan biner tak berujung dalam basis 2 sehingga harus dibulatkan di memori.

Akibat pembulatan biner tersebut, tipe data `FLOAT` atau `DOUBLE` dilarang keras untuk menyimpan nominal uang, saldo, atau harga di aplikasi maupun _database_ karena selisih sekecil apa pun akan merusak rekonsiliasi akuntansi. Sebagai gantinya, simpan nilai mata uang dalam satuan terkecil menggunakan tipe **`INTEGER`** (misalnya menyimpan Rp15.500 dalam satuan sen `1550000`) atau gunakan tipe **`DECIMAL(15, 2)`** di SQL yang menyimpan angka secara eksak dalam basis 10.

---

### 2026-12-01: Mengapa File Biner Besar Membuat Repositori Git Membengkak dan Cara Kerja Git LFS

Git dirancang sangat efisien untuk mengelola _source code_ berbasis teks karena mampu menyimpan selisih perubahan baris demi baris (_delta compression_). Namun, ketika file biner berukuran besar (seperti desain PSD, video, dataset, atau aset game) di-_commit_ ke repositori, Git menyimpan salinan utuh setiap versi file tersebut di dalam riwayat folder `.git`. Akibatnya, ukuran repositori membengkak drastis dan proses `git clone` menjadi sangat lambat bahkan jika file tersebut sudah dihapus pada _commit_ terbaru.

Untuk mengatasi hal ini, gunakan ekstensi **Git LFS (_Large File Storage_)**. Alih-alih memasukkan isi file biner langsung ke riwayat Git, Git LFS hanya menyimpan **file penunjuk (_pointer file_)** berbentuk teks ringan (berisi _hash_ SHA-256 dan ukuran file), sementara file aslinya diunggah ke server penyimpanan terpisah. Dengan begitu, ukuran repositori lokal tetap ramping dan hanya versi file biner yang sedang di-_checkout_ saja yang diunduh.

---

### 2026-12-02: Mengapa `padding-top` dan `padding-bottom` Persentase di CSS Dihitung dari Lebar Elemen

Dalam spesifikasi _CSS Box Model_, nilai persentase pada `padding-top`, `padding-bottom`, `margin-top`, maupun `margin-bottom` **tidak dihitung berdasarkan tinggi (`height`) elemen induknya**, melainkan berdasarkan **lebar (`width`)** dari _containing block_ tersebut. Jadi, aturan `padding-top: 50%` pada kotak selebar `400px` akan menghasilkan ruang atas sebesar `200px`, berapa pun tinggi kontainernya.

Perilaku ini sengaja dirancang untuk mencegah siklus ketergantungan tak berujung (_infinite layout loop_), karena tinggi elemen induk secara alami bergantung pada tinggi dan _padding_ vertikal anak-anaknya. Sebelum properti modern `aspect-ratio: 16 / 9` didukung penuh oleh seluruh _browser_, para developer memanfaatkan aturan unik ini—dikenal sebagai **_Padding-Top Hack_** (`padding-top: 56.25%` karena $9 / 16 = 0.5625$)—untuk membuat kontainer video responsif yang rasionya selalu terkunci saat layar diubah ukurannya.

---

### 2026-12-03: Aturan Leftmost Prefix pada Composite Index SQL

Saat membuat _composite index_ (indeks pada beberapa kolom sekaligus, misalnya `INDEX (status, category_id, created_at)`), _database_ menyusun data terurut secara hierarkis dari kolom paling kiri ke kanan—mirip seperti buku telepon yang diurutkan berdasarkan nama belakang lebih dulu, baru nama depan. Akibatnya, indeks ini mematuhi aturan **_Leftmost Prefix_**: indeks hanya efektif digunakan jika kondisi `WHERE` menyertakan awalan kolom dari paling kiri secara berurutan.

Query yang memfilter `status` saja, `status` + `category_id`, atau ketiganya sekaligus akan memanfaatkan indeks tersebut dengan sangat cepat. Sebaliknya, jika query hanya memfilter kolom tengah atau kanan tanpa menyertakan kolom paling kiri (misalnya langsung `WHERE category_id = 5` tanpa `status`), _database_ tidak bisa melompat langsung di dalam struktur B-Tree dan terpaksa melakukan _full table scan_. Karena itu, letakkan kolom dengan tingkat selektivitas tinggi atau yang paling sering muncul di klausa `WHERE` pada urutan paling kiri saat merancang _composite index_.

---

### 2026-12-04: Mengapa `Promise.then()` Selalu Dieksekusi Sebelum `setTimeout(..., 0)` di Event Loop

Meskipun `setTimeout(fn, 0)` diberi jeda `0` milidetik, _callback_ di dalamnya akan selalu dieksekusi **setelah** seluruh _callback_ milik `Promise.then()` selesai dijalankan. Hal ini terjadi karena _JavaScript Event Loop_ membagi tugas _asynchronous_ ke dalam dua antrean dengan prioritas berbeda: **_Microtask Queue_** (untuk `Promise.then/catch/finally`, `queueMicrotask`, dan `MutationObserver`) serta **_Macrotask / Task Queue_** (untuk `setTimeout`, `setInterval`, dan event I/O).

Setiap kali _Call Stack_ kosong setelah menjalankan kode sinkron, _Event Loop_ wajib menguras **seluruh** antrean di dalam _Microtask Queue_ sampai benar-benar habis sebelum mengambil satu tugas pun dari _Macrotask Queue_ dan melakukan _rendering_ UI. Karena itu, berhati-hatilah membuat _Promise_ rekursif tanpa batas karena _microtask_ yang terus bertambah akan memblokir _browser_ dari memperbarui tampilan layar (_UI starvation_).

---

### 2026-12-05: Bagaimana Preflight Request (`OPTIONS`) Bekerja pada mekanisme CORS

_Cross-Origin Resource Sharing_ (CORS) adalah mekanisme keamanan _browser_ yang membatasi aplikasi web dari satu _origin_ (kombinasi protokol, domain, dan _port_) agar tidak sembarangan membaca data dari _origin_ lain. Ketika _frontend_ mengirim permintaan lintas domain yang dianggap "tidak sederhana"—seperti metode `PUT`/`DELETE`, menyertakan _header_ `Authorization`, atau memakai `Content-Type: application/json`—_browser_ tidak langsung mengirim _request_ utamanya.

Sebagai gantinya, _browser_ terlebih dahulu mengirim permintaan pengecekan otomatis bernama **_Preflight Request_** menggunakan metode HTTP **`OPTIONS`**. Server tujuan harus membalas dengan _header_ izin yang sesuai seperti `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, dan `Access-Control-Allow-Headers`. Jika salah satu _header_ tersebut tidak diizinkan server, _browser_ akan langsung memblokir _request_ utama demi mencegah modifikasi data tanpa izin di server pihak ketiga.

---

### 2026-12-06: Pentingnya Konsep Idempotency dalam Desain REST API

Dalam desain sistem terdistribusi dan REST API, sebuah operasi bersifat **_idempotent_** apabila pemanggilan berulang kali dengan parameter yang sama menghasilkan status akhir di server yang identik dengan memanggilnya satu kali. Secara spesifikasi HTTP, metode `GET`, `PUT`, dan `DELETE` dirancang bersifat _idempotent_, sedangkan `POST` tidak—artinya mengirim permintaan `POST` dua kali secara alami akan membuat dua baris data baru.

Masalah muncul ketika koneksi jaringan terputus tepat setelah server memproses transaksi pembayaran, lalu aplikasi klien melakukan _retry_ otomatis. Untuk mencegah pengguna tertagih dua kali, API modern mewajibkan klien menyertakan header unik **`Idempotency-Key`** (misalnya UUID v4) pada permintaan `POST`. Server menyimpan kunci tersebut bersama hasil respons pertamanya di _cache_ (seperti Redis), sehingga jika _request_ dengan kunci yang sama masuk kembali, server langsung mengembalikan respons sebelumnya tanpa mengeksekusi ulang transaksi.

---

### 2026-12-07: Optimistic Locking vs Pessimistic Locking untuk Mencegah Race Condition di Database

Ketika dua pengguna membeli barang dengan sisa stok `1` pada milidetik yang sama, keduanya bisa sama-sama membaca `stock = 1` dan melakukan pengurangan hingga stok menjadi minus (_race condition_). Untuk menjaga konsistensi data, _database_ menyediakan dua strategi penguncian (_locking_):

- **_Pessimistic Locking_** (`SELECT ... FOR UPDATE`): Mengunci baris data sejak pertama kali dibaca di dalam transaksi hingga `COMMIT` selesai. Transaksi lain yang mencoba mengakses baris tersebut dipaksa mengantre. Strategi ini aman untuk sistem dengan tingkat tabrakan data sangat tinggi (_high contention_), tetapi berisiko memperlambat performa atau memicu _deadlock_.
- **_Optimistic Locking_**: Tidak mengunci baris saat dibaca, melainkan menambahkan kolom penanda seperti `version` (atau `updated_at`). Saat menyimpan perubahan, query menyertakan syarat versi awal (`UPDATE products SET stock = 0, version = 2 WHERE id = 10 AND version = 1`). Jika baris yang terpengaruh bernilai `0`, artinya data sudah diubah transaksi lain sehingga aplikasi dapat membatalkan atau mengulang proses (_retry_) tanpa menahan koneksi _database_.

---

### 2026-12-08: Mengapa Algoritma Hash Cepat (MD5/SHA-256) Berbahaya untuk Menyimpan Password

Algoritma _cryptographic hash_ standar seperti MD5, SHA-1, maupun SHA-256 dirancang untuk **kecepatan eksekusi setinggi mungkin** agar verifikasi integritas file berukuran besar berlangsung instan. Namun, kecepatan tinggi ini justru menjadi kelemahan fatal ketika digunakan untuk menyimpan _password_ pengguna: GPU modern mampu menghitung puluhan miliar _hash_ SHA-256 per detik, sehingga penyerang yang berhasil membocorkan isi _database_ dapat memecahkan _password_ dengan teknik _brute-force_ dalam hitungan menit.

Untuk mengamankan _password_, aplikasi wajib menggunakan algoritma **_Password Hashing_ yang sengaja dibuat lambat dan boros memori (_memory-hard_)** seperti **Argon2id** (rekomendasi utama OWASP dan _default_ di Laravel modern) atau **bcrypt**. Algoritma ini menyematkan **_salt_ acak** secara otomatis untuk menggagalkan serangan _Rainbow Table_, sekaligus menyediakan parameter _cost factor_ (iterasi dan konsumsi RAM) yang memaksa proses verifikasi memakan waktu beberapa ratus milidetik—tidak terasa bagi pengguna yang _login_, tetapi melumpuhkan upaya tebakan miliaran kombinasi oleh peretas.

---

### 2026-12-09: Perbedaan Atribut `defer` dan `async` saat Memuat File JavaScript di HTML

Secara bawaan, ketika _browser_ menemukan tag `<script src="app.js"></script>` tanpa atribut tambahan di dalam `<head>`, proses penguraian HTML (_HTML parsing_) langsung dihentikan sementara hingga _script_ selesai diunduh dan dieksekusi—fenomena yang dikenal sebagai _render-blocking_. Untuk mencegah halaman tampak kosong terlalu lama, HTML5 menyediakan dua atribut non-pemblokir:

- **`async`**: _Script_ diunduh secara paralel di latar belakang sambil HTML terus diurai, lalu **langsung dieksekusi begitu selesai diunduh** (menjeda _parsing_ HTML sejenak). Urutan eksekusi antarfile `async` tidak dijamin karena yang selesai diunduh lebih dulu akan berjalan lebih dulu—cocok untuk skrip independen seperti _analytics_.
- **`defer`**: _Script_ juga diunduh secara paralel di latar belakang, tetapi eksekusinya **ditunda hingga seluruh dokumen HTML selesai diurai** (tepat sebelum _event_ `DOMContentLoaded`). Keunggulannya, `defer` menjaga urutan eksekusi sesuai susunan tag di HTML dan memastikan seluruh elemen DOM sudah siap diakses.

---

### 2026-12-10: Mengapa Dua String yang Terlihat Identik Bisa Bernilai `false` Saat Dibandingkan (Unicode Normalization)

Dalam standar Unicode, satu karakter beraksen seperti `é` dapat direpresentasikan dengan dua urutan biner yang berbeda: bentuk **Composed (NFC)** sebagai satu _code point_ tunggal (`U+00E9`), atau bentuk **Decomposed (NFD)** sebagai kombinasi huruf dasar `e` (`U+0065`) diikuti tanda aksen terpisah `´` (`U+0301`). Meskipun kedua teks tampil identik di layar, perbandingan string biasa (`"é" === "e\u0301"`) akan menghasilkan **`false`** karena panjang _byte_ dan susunan kodenya berbeda.

Perbedaan ini sering memicu _bug_ pada fitur pencarian, validasi _slug_, maupun sinkronisasi nama file (macOS secara _default_ menggunakan varian NFD pada sistem filenya, sementara Windows dan Linux umumnya memakai NFC). Sebelum membandingkan atau menyimpan input teks dari pengguna ke _database_, lakukan normalisasi terlebih dahulu menggunakan metode bawaan bahasa pemrograman seperti `str.normalize('NFC')` di JavaScript atau kelas `Normalizer::normalize($str, Normalizer::FORM_C)` di PHP.

---

### 2026-12-11: Perbedaan `git merge` dan `git rebase` serta Aturan Emas Rebase

Baik `git merge` maupun `git rebase` bertujuan mengintegrasikan perubahan dari satu _branch_ ke _branch_ lain, tetapi keduanya membentuk riwayat _commit_ yang berbeda. **`git merge`** menggabungkan dua cabang dengan membuat satu **_merge commit_** baru sehingga riwayat percabangan tetap terlihat apa adanya. Sebaliknya, **`git rebase`** memindahkan pangkal _branch_ fitur ke ujung _commit_ terbaru di _branch_ target dengan menulis ulang (_rewrite_) setiap _commit_ menjadi _hash_ baru, menghasilkan riwayat proyek yang lurus dan linear.

Karena `git rebase` mengubah _hash_ _commit_ yang sudah ada, selalu terapkan **Aturan Emas Rebase (_Golden Rule of Rebasing_)**: **jangan pernah melakukan _rebase_ pada _branch_ publik yang digunakan bersama developer lain** (seperti `main` atau `develop`). Gunakan `git rebase` hanya untuk merapikan _commit_ di _branch_ fitur lokal pribadi sebelum diajukan lewat _Pull Request_.

---

### 2026-12-12: Payload JWT Bukanlah Terenkripsi Melainkan Hanya Di-encode Base64Url

Salah satu kesalahpahaman paling umum dalam autentikasi web adalah menganggap isi _JSON Web Token_ (JWT) aman dari intipan karena tampil dalam format karakter acak yang dipisahkan dua titik (`header.payload.signature`). Faktanya, bagian **_payload_** pada standar JWT (JWS) **tidak dienkripsi sama sekali**, melainkan hanya di-_encode_ menggunakan format **Base64Url** agar aman dikirim melalui _header_ HTTP maupun URL.

Siapa pun yang mendapatkan token tersebut dapat langsung menyalin bagian tengahnya dan menerjemahkannya kembali menjadi teks JSON utuh dalam hitungan detik tanpa memerlukan kunci rahasia (_secret key_). Fungsi _signature_ pada JWT hanyalah menjamin **integritas data** (memastikan token tidak dimodifikasi di tengah jalan), bukan kerahasiaannya. Karena itu, jangan pernah menyimpan _password_, nomor identitas, atau data rahasia pengguna di dalam _payload_ JWT—cukup sertakan informasi identifikasi publik seperti `user_id` atau _role_.

---

### 2026-12-13: Dilema Soft Delete vs Hard Delete dalam Perancangan Database

Saat menghapus baris data dari tabel, developer dihadapkan pada dua pendekatan utama: **_Hard Delete_** (menghapus baris secara permanen menggunakan `DELETE FROM ...`) dan **_Soft Delete_** (menandai baris sebagai terhapus lewat kolom seperti `deleted_at` tanpa benar-benar menghapusnya dari disk). Meskipun _Soft Delete_ memudahkan pemulihan data yang tidak sengaja terhapus serta menjaga jejak audit (_audit trail_), penerapannya secara menyeluruh ke semua tabel sering menimbulkan efek samping tersembunyi.

Pertama, _Soft Delete_ merusak aturan **_Unique Constraint_** standar di SQL—misalnya, jika pengguna dengan email `budi@mail.com` dihapus secara _soft delete_, ia tidak bisa mendaftar ulang dengan email yang sama kecuali indeks uniknya dimodifikasi untuk menyertakan kolom `deleted_at` (yang perilaku nilai `NULL`-nya berbeda antar-DBMS). Kedua, ukuran tabel terus membengkak dan setiap query wajib menambahkan filter `WHERE deleted_at IS NULL`. Gunakan _Soft Delete_ secara selektif hanya untuk entitas bernilai tinggi (seperti transaksi atau artikel utama), dan terapkan _Hard Delete_ atau tabel arsip terpisah untuk data sementara maupun kepatuhan hak penghapusan data pribadi (GDPR).

---

### 2026-12-14: Bagaimana JavaScript Closure Bisa Memicu Memory Leak Jika Tidak Hati-hati

Dalam JavaScript, **_Closure_** memungkinkan sebuah fungsi bagian dalam (_inner function_) tetap mengakses variabel dari lingkup fungsi luarnya (_outer scope_) meskipun fungsi luar tersebut sudah selesai dieksekusi. Fitur ini sangat berguna untuk membuat _state_ privat, tetapi memiliki konsekuensi pada **_Garbage Collector_** (GC): selama referensi ke fungsi bagian dalam masih hidup (misalnya terpasang pada `addEventListener` atau `setInterval`), seluruh variabel yang direferensikan di lingkup luarnya **tidak akan pernah dibersihkan dari RAM**.

Masalah semakin rumit karena mesin JavaScript seperti V8 berbagi satu objek lingkungan leksikal (_Lexical Environment_) untuk semua _closure_ yang lahir di dalam fungsi induk yang sama. Akibatnya, jika satu _closure_ kecil saja bertahan lama di memori sementara _closure_ lain di lingkup yang sama sempat menyentuh variabel array berukuran raksasa, seluruh array tersebut ikut tertahan di memori. Karena itu, selalu bersihkan _event listener_ dengan `removeEventListener`, hentikan timer dengan `clearInterval`, dan hindari menangkap objek DOM atau data besar di dalam _closure_ berumur panjang.

---

### 2026-12-15: Mengapa Perubahan Record DNS Tidak Langsung Aktif dan Peran TTL

Saat mengganti alamat IP pada _A Record_ atau memindahkan _nameserver_ domain, perubahan tersebut sering kali belum terlihat oleh sebagian pengguna selama beberapa menit hingga berjam-jam. Fenomena yang dikenal sebagai **_DNS Propagation_** ini bukanlah proses penyebaran data dari pusat ke seluruh dunia, melainkan masa tunggu habisnya _cache_ DNS yang tersimpan di berbagai _DNS Resolver_ (seperti ISP, Google `8.8.8.8`, atau Cloudflare `1.1.1.1`) serta sistem operasi klien.

Durasi penyimpanan _cache_ ini dikendalikan oleh nilai **_TTL (Time To Live)_** dalam satuan detik yang melekat pada setiap _record_ DNS. Jika nilai TTL diatur sebesar `3600` (1 jam), _resolver_ tidak akan bertanya ulang ke _authoritative nameserver_ selama 1 jam penuh sejak kueri terakhir. Karena itu, praktik terbaik sebelum melakukan migrasi _server_ adalah menurunkan nilai TTL menjadi `300` (5 menit) sehari sebelumnya, sehingga masa transisi berjalan cepat dan dapat segera dikembalikan jika terjadi gangguan.

---

### 2026-12-16: Mengapa ID Angka Raksasa di JSON Bisa Berubah Nilai di JavaScript (`MAX_SAFE_INTEGER`)

Spesifikasi JSON tidak membatasi panjang digit tipe data angka, sehingga _backend_ (seperti PHP atau database `BIGINT` 64-bit) dapat dengan mudah mengirim ID seperti `9007199254740993` di dalam respons API. Namun, saat respons JSON tersebut diurai oleh _browser_ melalui `JSON.parse()`, JavaScript menyimpan seluruh angka ke dalam tipe `Number` standar IEEE 754 64-bit yang hanya akurat hingga batas **`Number.MAX_SAFE_INTEGER`** ($2^{53} - 1$, yaitu `9007199254740991`).

Angka bulat mana pun yang melampaui batas 16 digit tersebut akan otomatis dibulatkan ke angka genap terdekat—misalnya `9007199254740993` diam-diam berubah menjadi `9007199254740992` tanpa melempar _error_, sehingga memicu _bug_ fatal seperti mengedit atau menghapus data yang salah. Untuk mencegah hilangnya presisi lintas sistem, selalu serialisasikan ID berkapasitas besar (seperti _Snowflake ID_ atau _BIGINT_) menjadi **`string`** (`"id": "9007199254740993"`) pada respons JSON atau gunakan format UUID/ULID.

---

### 2026-12-17: Perbedaan `stdout` dan `stderr` saat Mengarahkan Output di Terminal

Di sistem operasi berbasis Unix/Linux (termasuk Git Bash), setiap program memiliki dua jalur keluaran teks yang terpisah secara bawaan: **`stdout` (_Standard Output_, _file descriptor_ `1`)** untuk hasil normal program, dan **`stderr` (_Standard Error_, _file descriptor_ `2`)** khusus untuk pesan kesalahan atau peringatan. Keduanya sama-sama tampil di layar terminal sehingga sering terlihat seolah satu aliran.

Perbedaannya baru terasa saat menggunakan operator pengalihan (_redirection_) seperti `php script.php > log.txt`. Operator `>` hanya menangkap `stdout`, sehingga pesan _error_ tetap bocor ke layar dan tidak masuk ke dalam file `log.txt`. Untuk memisahkan catatan _error_ ke file tersendiri, gunakan `2> error.log`. Jika ingin menggabungkan keduanya ke dalam satu file _log_ yang sama, tambahkan `2>&1` di akhir perintah (`php script.php > log.txt 2>&1`)—yang memerintahkan shell agar mengalihkan jalur `2` (`stderr`) ke tujuan jalur `1` (`stdout`) yang sedang aktif.

---

### 2026-12-18: Mengapa `box-sizing: border-box` Menjadi Standar Wajib di CSS Modern

Secara bawaan, _CSS Box Model_ menggunakan mode **`box-sizing: content-box`**. Dalam mode ini, jika sebuah kotak diberi aturan `width: 300px`, `padding: 20px`, dan `border: 5px`, ukuran akhir yang dirender _browser_ bukanlah `300px`, melainkan **`350px`** (`300 + 20×2 + 5×2`). Perhitungan tambahan inilah yang sering merusak tata letak _grid_ dan membuat elemen tiba-tiba turun ke baris baru atau memicu _horizontal scrollbar_.

Dengan menerapkan **`box-sizing: border-box`** secara global (`*, *::before, *::after { box-sizing: border-box; }`), seluruh nilai _padding_ dan _border_ otomatis dihitung **di dalam** lebar dan tinggi yang ditetapkan. Kotak berukuran `300px` akan tetap tepat `300px` berapa pun tebal _border_ atau _padding_-nya—inilah alasan _framework_ seperti Bootstrap 5 dan Tailwind CSS langsung mengaktifkannya sejak baris pertama _stylesheet_ mereka.

---

### 2026-12-19: Mengapa Operasi Multi-Tabel Wajib Dibungkus Database Transaction (ACID)

Dalam aplikasi web, satu aksi pengguna sering kali melibatkan beberapa query perubahan sekaligus—misalnya saat mentransfer saldo (mengurangi saldo pengirim lalu menambah saldo penerima) atau membuat artikel beserta relasi _tag_-nya. Jika query pertama berhasil tetapi server mati atau query kedua gagal, _database_ akan berada dalam kondisi rusak (_inconsistent state_).

Untuk mencegah hal ini, bungkus rangkaian query tersebut di dalam **_Database Transaction_** (`BEGIN` / `START TRANSACTION`, lalu akhiri dengan `COMMIT` jika semuanya sukses atau `ROLLBACK` jika ada yang gagal). Mekanisme ini menjamin prinsip **Atomicity** dalam standar **ACID** (_Atomicity, Consistency, Isolation, Durability_)—yaitu prinsip _"all-or-nothing"_, di mana seluruh perubahan dianggap satu kesatuan yang harus berhasil semuanya atau dibatalkan seluruhnya tanpa meninggalkan data setengah jadi. Di Laravel, hal ini dapat dilakukan dengan aman menggunakan `DB::transaction(function () { ... })`.

---

### 2026-12-20: Mengapa Rate Limiting Penting dan Cara Kerja Kode Status HTTP `429`

Tanpa pembatasan jumlah permintaan, satu pengguna atau bot dapat membanjiri _endpoint_ sensitif—seperti halaman _login_, formulir komentar, atau API publik—dengan ribuan _request_ per detik. Kondisi ini bisa memicu serangan _brute-force_ kata sandi hingga melumpuhkan server akibat kehabisan CPU dan memori (_Denial of Service_).

Untuk mencegahnya, terapkan **_Rate Limiting_** (misalnya maksimal 60 permintaan per menit per alamat IP atau token pengguna) menggunakan algoritma seperti _Token Bucket_ atau _Sliding Window_. Saat batas terlampaui, server menolak permintaan tambahan dengan kode status **`429 Too Many Requests`** dan menyertakan header **`Retry-After`** agar klien tahu berapa detik lagi permintaan boleh dicoba kembali.

---

### 2026-12-21: Menyelamatkan Perubahan Belum Selesai dengan `git stash` Tanpa Mengotori Riwayat Commit

Saat sedang mengerjakan fitur baru lalu tiba-tiba harus berpindah _branch_ untuk memperbaiki _bug_ mendesak (_hotfix_), melakukan `git commit -m "wip"` sering kali mengotori riwayat proyek. Sebagai gantinya, gunakan **`git stash`** untuk menyimpan seluruh perubahan lokal sementara ke dalam tumpukan (_stack_) khusus dan mengembalikan _working directory_ ke kondisi bersih.

Secara bawaan, `git stash` hanya menyimpan file yang sudah dilacak (_tracked_). Tambahkan opsi **`-u`** (`git stash push -u -m "fitur komentar"`) agar file baru yang belum di-_stage_ (_untracked_) ikut diamankan beserta pesan penanda. Setelah tugas darurat selesai dan Anda kembali ke _branch_ awal, gunakan **`git stash pop`** untuk mengembalikan perubahan sekaligus menghapusnya dari tumpukan, atau **`git stash apply`** jika ingin menyimpannya tetap berada di dalam daftar _stash_.

---

### 2026-12-22: Perbedaan `localStorage` dan `sessionStorage` serta Batasannya

_Web Storage API_ memungkinkan aplikasi web menyimpan pasangan _key-value_ berbentuk teks langsung di _browser_ tanpa ikut dikirim ke server pada setiap _request_ HTTP seperti halnya _cookie_. Keduanya memiliki kapasitas penyimpanan sekitar 5 MB per _origin_, tetapi masa hidupnya berbeda:

- **`localStorage`**: Data **bertahan secara permanen** meskipun tab atau _browser_ ditutup dan dibuka kembali, hingga dihapus secara manual oleh pengguna atau lewat kode (`localStorage.clear()`). Cocok untuk menyimpan preferensi tampilan seperti tema _dark mode_ atau filter terakhir.
- **`sessionStorage`**: Data hanya hidup **selama tab browser tersebut terbuka**. Jika tab ditutup atau pengguna membuka halaman yang sama di tab baru, penyimpanan dimulai dari kosong kembali (meskipun data tetap bertahan saat halaman di-_refresh_). Cocok untuk menyimpan draf sementara _form_ multi-langkah.

Karena keduanya dapat diakses bebas oleh kode JavaScript di halaman yang sama, **jangan pernah menyimpan token autentikasi sensitif** di _Web Storage_ karena rentan dicuri lewat serangan _Cross-Site Scripting_ (XSS).

---

### 2026-12-23: Mengapa Pola Post-Redirect-Get (PRG) Mencegah Duplikasi Data Form Saat Refresh

Ketika pengguna mengirim formulir melalui metode `POST` dan server langsung merender halaman HTML sebagai balasan (`200 OK`), _browser_ tetap mengingat bahwa permintaan terakhir adalah `POST`. Jika pengguna menekan tombol _refresh_ (`F5`), _browser_ akan memunculkan peringatan _"Confirm Form Resubmission"_ dan berisiko mengirim ulang data yang sama hingga tercipta duplikat transaksi atau komentar.

Solusi standarnya adalah menerapkan pola arsitektur **_Post-Redirect-Get_ (PRG)**: setelah server selesai memproses data `POST` dan menyimpannya ke _database_, jangan langsung mengembalikan tampilan HTML. Alih-alih, balas dengan kode pengalihan **`302 Found`** atau **`303 See Other`** menuju halaman tujuan (misalnya menggunakan `return redirect()->route(...)->with('success', 'Data tersimpan');` di Laravel). _Browser_ pun otomatis melakukan permintaan `GET` baru sehingga tombol _refresh_ menjadi sepenuhnya aman.

---

### 2026-12-24: Perbedaan `COUNT(*)` dan `COUNT(kolom)` Saat Ada Nilai `NULL` di SQL

Banyak developer mengira `COUNT(*)` dan `COUNT(nama_kolom)` selalu menghasilkan angka yang sama, atau menganggap `COUNT(*)` lebih lambat karena mengambil seluruh kolom. Faktanya, keduanya memiliki perilaku yang berbeda terhadap nilai **`NULL`**:

- **`COUNT(*)`**: Menghitung **seluruh baris** dalam tabel hasil kueri, termasuk baris yang seluruh kolomnya bernilai `NULL`. Database modern juga sudah mengoptimalkannya sehingga tidak benar-benar membaca isi semua kolom.
- **`COUNT(nama_kolom)`**: Hanya menghitung baris di mana kolom tersebut **tidak bernilai `NULL`**.

Jika tabel `users` memiliki 100 baris namun 20 pengguna belum mengisi kolom `phone`, maka `COUNT(*)` mengembalikan `100`, sedangkan `COUNT(phone)` hanya mengembalikan `80`. Gunakan `COUNT(*)` saat ingin mengetahui total baris data, dan `COUNT(kolom)` hanya ketika Anda memang sengaja ingin mengecualikan data kosong (`NULL`).

---

### 2026-12-25: Perbedaan `display: none`, `visibility: hidden`, dan `opacity: 0` di CSS

Meski ketiganya membuat elemen tidak terlihat di layar, cara _browser_ memperlakukan tata letak (_layout_), interaksi, dan _screen reader_ sangat berbeda:

- **`display: none`**: Elemen dihapus sepenuhnya dari alur dokumen (_document flow_) sehingga **tidak memakan ruang** dan memicu _reflow_. Elemen juga tidak bisa diklik, tidak dapat dianimasikan dengan `transition`, dan disembunyikan dari _screen reader_.
- **`visibility: hidden`**: Elemen menjadi tidak terlihat, tetapi **ruang kosongnya tetap dipertahankan** di tata letak. Elemen tidak merespons klik (`pointer-events` nonaktif), namun anak elemennya tetap bisa ditampilkan kembali dengan `visibility: visible`.
- **`opacity: 0`**: Elemen hanya dibuat transparan penuh. Ruang **tetap ada**, elemen **masih bisa diklik**, tetap terbaca _screen reader_, dan sangat mulus untuk animasi `transition`.

---

### 2026-12-26: Perbedaan `event.preventDefault()` dan `event.stopPropagation()` di JavaScript

Saat menangani _event_ di DOM, banyak developer menganggap kedua metode ini memiliki fungsi serupa. Faktanya, keduanya mengendalikan dua mekanisme yang sepenuhnya berbeda:

- **`event.preventDefault()`**: Menghentikan **perilaku bawaan (_default action_)** dari elemen HTML. Contohnya, mencegah `<a href="...">` berpindah halaman, atau mencegah `<form>` melakukan _reload_ saat tombol _submit_ ditekan agar dapat diproses lewat AJAX. Metode ini **tidak menghentikan** perambatan _event_ ke elemen induk.
- **`event.stopPropagation()`**: Menghentikan **perambatan _event_ (_event bubbling_)** naik ke elemen induknya. Contohnya, saat tombol "Hapus" berada di dalam kartu artikel yang juga memiliki _click listener_ untuk membuka halaman detail—memanggil `stopPropagation()` mencegah kartu ikut terbuka ketika tombol hapus diklik, tanpa membatalkan aksi bawaan elemen tersebut.

---

### 2026-12-27: Perbedaan Metode HTTP `PUT` dan `PATCH` untuk Memperbarui Data

Baik `PUT` maupun `PATCH` digunakan untuk memperbarui sumber daya (_resource_) di REST API, tetapi keduanya memiliki kontrak pengiriman data yang berbeda:

- **`PUT` (Penggantian Penuh)**: Klien wajib mengirim **seluruh representasi objek** untuk mengganti data lama secara utuh. Jika objek `user` memiliki kolom `name`, `email`, dan `bio`, lalu klien hanya mengirim `{ "name": "Budi" }`, maka secara spesifikasi nilai `email` dan `bio` akan ditimpa menjadi kosong (`null`).
- **`PATCH` (Pembaruan Parsial)**: Klien cukup mengirim **atribut yang ingin diubah saja**, misalnya `{ "name": "Budi" }`, sementara kolom lainnya tetap dipertahankan seperti semula di _database_.

Gunakan `PUT` ketika Anda ingin memastikan seluruh dokumen terganti secara konsisten (dan selalu bersifat _idempotent_), sedangkan gunakan `PATCH` untuk menghemat ukuran _payload_ pada pembaruan sebagian kolom.

---

### 2026-12-28: Mengambil Satu Commit Spesifik dari Branch Lain dengan `git cherry-pick`

Ketika Anda hanya membutuhkan satu _commit_ perbaikan _bug_ (_hotfix_) dari _branch_ fitur yang belum selesai, melakukan `git merge` bukanlah pilihan tepat karena akan ikut menarik seluruh kode yang belum siap rilis. Sebagai gantinya, gunakan perintah **`git cherry-pick <commit-hash>`** untuk menyalin perubahan dari _commit_ spesifik tersebut dan menerapkannya ke _branch_ yang sedang aktif.

Perintah ini akan membuat **salinan _commit_ baru** dengan _hash_ yang berbeda tetapi isi perubahan dan pesan yang sama. Jika ingin meninjau atau menggabungkan perubahan tersebut terlebih dahulu tanpa langsung membuat _commit_ otomatis, tambahkan opsi **`--no-commit`** (`git cherry-pick -n <commit-hash>`). Hindari menggunakannya secara berlebihan untuk menggabungkan banyak _commit_ berurutan agar tidak memicu duplikasi riwayat saat kedua _branch_ di-_merge_ di kemudian hari.

---

### 2026-12-29: Perbedaan `UNION` dan `UNION ALL` dalam Menggabungkan Hasil Query SQL

Saat menggabungkan hasil dari dua atau lebih pernyataan `SELECT` dengan jumlah serta tipe kolom yang sama, developer memiliki dua pilihan operator:

- **`UNION`**: Menggabungkan seluruh baris sekaligus **menghapus data duplikat** secara otomatis. Untuk melakukannya, mesin _database_ harus mengurutkan (_sort_) atau melakukan _hashing_ terhadap seluruh kumpulan data gabungan di memori—operasi yang memakan waktu dan CPU tinggi pada tabel besar.
- **`UNION ALL`**: Menggabungkan seluruh baris apa adanya **tanpa memeriksa maupun menghapus duplikat**. Karena melewati tahap deduplikasi, eksekusinya jauh lebih cepat dan hemat memori.

Apabila kedua kueri secara logis memang tidak mungkin menghasilkan baris yang sama (atau duplikat justru perlu dipertahankan untuk laporan log), selalu utamakan **`UNION ALL`** demi performa yang optimal.

---

### 2026-12-30: Perbedaan Operator `??` (Nullish Coalescing) dan `||` (Logical OR) di JavaScript

Sebelumnya, developer sering menggunakan operator **`||` (Logical OR)** untuk memberi nilai _default_—misalnya `const count = data.count || 10;`. Jebakannya, `||` memicu nilai cadangan untuk **semua nilai _falsy_**, termasuk angka `0`, string kosong `""`, dan `false`. Jadi, jika `data.count` bernilai `0` (angka yang sah), variabel `count` justru keliru berubah menjadi `10`.

Operator modern **`??` (_Nullish Coalescing_)** menyelesaikan masalah ini dengan hanya mengembalikan nilai di sebelah kanan apabila sisi kirinya benar-benar **`null`** atau **`undefined`**. Dengan `const count = data.count ?? 10;`, nilai `0`, `""`, maupun `false` tetap dipertahankan apa adanya. Operator ini sangat ideal saat dipasangkan dengan _Optional Chaining_ (`user?.profile?.bio ?? "Belum ada bio"`) untuk mencegah _error_ `Cannot read properties of undefined`.

---

### 2026-12-31: Jebakan Format Tanggal `YYYY` vs `yyyy` yang Sering Memicu Bug di Akhir Tahun

Setiap penghujung Desember, banyak aplikasi tiba-tiba menampilkan tanggal yang melompat ke tahun depan (misalnya `31-12-2027` padahal masih `2026`). Bug klasik akhir tahun ini disebabkan oleh kesalahan membedakan format **`yyyy`** dan **`YYYY`** pada _library_ tanggal di berbagai bahasa pemrograman (seperti Java `DateTimeFormatter`, PHP `IntlDateFormatter`, hingga _library_ JS tertentu).

- **`yyyy`** (huruf kecil) merepresentasikan **_calendar year_** standar sesuai penanggalan Masehi—tanggal 31 Desember 2026 akan tetap tertulis `2026`.
- **`YYYY`** (huruf besar) merepresentasikan **_ISO week-based year_**, yaitu tahun milik minggu ISO tersebut. Apabila hari-hari terakhir bulan Desember sudah masuk ke minggu pertama (_Week 1_) tahun berikutnya (yang ditentukan oleh posisi hari Kamis), maka `YYYY` akan langsung mencetak angka tahun depan.

Karena itu, selalu periksa dokumentasi _library_ tanggal yang digunakan dan pastikan memakai **`yyyy`** (atau `Y` di fungsi `date()` standar PHP, bukan `o`) untuk menampilkan tanggal kalender biasa.

---

### 2027-01-01: Mencari Commit Penyebab Bug Secara Cepat dengan `git bisect`

Ketika sebuah fitur tiba-tiba rusak dan ada ratusan _commit_ di antara versi yang masih normal hingga versi sekarang, mengeceknya satu per satu jelas membuang waktu. Git menyediakan **`git bisect`**, yaitu alat pelacak yang menggunakan algoritma **_binary search_** untuk membelah riwayat _commit_ menjadi dua secara berulang hingga tepat menemukan _commit_ pertama yang memicu _bug_.

Cukup jalankan `git bisect start`, tandai kondisi rusak saat ini dengan `git bisect bad`, lalu tandai satu _commit_ lama yang dipastikan masih aman dengan `git bisect good <hash>`. Git akan otomatis memindahkan Anda ke _commit_ tepat di tengah rentang tersebut; Anda cukup menguji aplikasinya lalu mengetik `git bisect good` atau `git bisect bad`. Dari 1.000 _commit_, `git bisect` hanya membutuhkan sekitar 10 langkah saja. Setelah selesai, kembalikan posisi _branch_ dengan `git bisect reset`.

---

### 2027-01-02: Mengapa Prepared Statements Kebal Terhadap SQL Injection

Menyambung input pengguna langsung ke dalam string query (misalnya `"SELECT * FROM users WHERE email = '" . $email . "'"`) membuka celah **_SQL Injection_** karena mesin _database_ tidak bisa membedakan mana instruksi SQL asli dan mana data dari pengguna. Penyerang cukup memasukkan `' OR '1'='1` untuk memanipulasi logika query dan melewati proses _login_ atau mencuri seluruh isi tabel.

**_Prepared Statements_** (_Parameterized Queries_) menutup celah ini di tingkat protokol _database_ dengan memisahkan **struktur query** dan **data parameter** ke dalam dua tahap pengiriman:

1. **Prepare**: Aplikasi mengirim kerangka query dengan _placeholder_ (`SELECT * FROM users WHERE email = ?`). Database mengompilasi dan mengunci struktur logikanya terlebih dahulu.
2. **Execute**: Nilai input pengguna dikirim secara terpisah hanya sebagai data murni.

Karena struktur SQL sudah dikunci sebelum data tiba, karakter berbahaya seperti `'` atau `--` tidak akan pernah dieksekusi sebagai perintah SQL baru—itulah mengapa ORM modern seperti Eloquent di Laravel selalu memakainya secara otomatis di balik layar.

---
